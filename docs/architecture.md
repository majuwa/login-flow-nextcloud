# Architecture

## Overview

`nextcloud-login` is a **pure Kotlin JVM library** — it has no dependency on the Android SDK. This means it can run and be tested on any standard JVM (including CI runners without Android toolchains), and can be consumed by any JVM-based project, not only Android apps.

## Package Structure

```
lib/src/main/java/de/majuwa/android/nextcloudlogin/
├── LoginFlowState.kt          # Sealed class — public API
├── NextcloudLoginFlow.kt      # Main class — public API
└── internal/
    └── OriginValidator.kt     # Origin checks — internal only
```

## Public API

### `NextcloudLoginFlow`

The single entry point. Constructed with:

| Parameter | Type | Default |
|---|---|---|
| `userAgent` | `String` | `"login-flow-nextcloud/1.0"` |
| `pollIntervalMs` | `Long` | `2000` |
| `maxPollDurationMs` | `Long` | `120000` |

**Method:**
```kotlin
fun loginFlow(serverUrl: String): Flow<LoginFlowState>
```

Creates and manages an OkHttp client internally. The flow runs on `Dispatchers.IO`.

### `LoginFlowState`

A sealed class with three subtypes:

| Subtype | Fields | Meaning |
|---|---|---|
| `WaitingForBrowser` | `loginUrl: String` | Open URL in browser |
| `Authenticated` | `server`, `loginName`, `appPassword` | Credentials ready |
| `Failed` | `message: String` | Unrecoverable error |

## Internal

### `OriginValidator` (`internal`)

`buildOrigin(url: String): String`
: Parses a URL and returns `scheme://host[:port]`. Returns `""` on parse failure.

`validateSameOrigin(serverBaseUrl, pollEndpoint, loginUrl): String?`
: Compares origins. Returns an error message if any mismatch is found, `null` if all match.

`validateCredentialServer(serverBaseUrl, credentialServer): String?`
: Checks the `server` URL returned with the credentials. Returns an error message on mismatch, `null` on match.

## Flow of States

```
loginFlow(serverUrl)
       │
       ▼
  [HTTP POST /index.php/login/v2]
       │
       ├─ non-2xx ──────────────────► Failed("Server responded N")
       │
       ▼
  Parse JSON: pollToken, pollEndpoint, loginUrl
       │
       ├─ origin mismatch ──────────► Failed("Poll/Login URL origin does not match server")
       │
       ▼
  emit WaitingForBrowser(loginUrl)
       │
       ▼
  Poll loop (every pollIntervalMs)
       │
       ├─ 2xx, server origin mismatch ► Failed("Credential server origin does not match server")
       │
       ├─ 2xx ─────────────────────► Authenticated(server, loginName, appPassword)
       │
       ├─ non-2xx, incl. redirects ► (continue polling)
       │
       └─ timeout ─────────────────► Failed("Login timed out. Please try again.")
```

## Security Decisions

### Same-Origin Check

After the init response is parsed, `validateSameOrigin()` is called before emitting any state. If the `poll.endpoint` or `login` URL in the server's JSON response differs in scheme, host, or port from the original `serverUrl`, the flow terminates with `Failed`.

**Why**: A compromised or malicious server could return a `poll.endpoint` on an attacker-controlled host. Without this check, the poll token (which is effectively a one-time session credential) would be sent to the attacker.

The `server` URL returned with the credentials is checked the same way by `validateCredentialServer()` before `Authenticated` is emitted.

**Why**: Consumers store this URL and send the app password to it. A different host or an `http://` downgrade would expose the password.

### No Redirects

The OkHttp client never follows redirects. A redirect on init is a non-2xx response and ends in `Failed`; a redirect while polling counts as "not ready".

**Why**: The origin check only covers URLs in the JSON response. OkHttp would replay the poll token to the target of a 307/308 redirect, and accept a login URL or credentials from it, even on another host or over cleartext HTTP.

### Timeout

The poll loop is bounded by `maxPollDurationMs`. Without a timeout, a non-responsive server would block the flow indefinitely.

### `.use {}` for Response Bodies

All OkHttp responses are consumed with `.use {}` to guarantee that the response body is closed promptly, preventing connection pool exhaustion.

## Why Kotlin JVM Over Android Library?

| Concern | Kotlin JVM library | Android library (AAR) |
|---|---|---|
| Testability | Plain JVM — runs in any CI | Requires Android instrumentation or Robolectric |
| Portability | Any JVM consumer | Android-only |
| Build toolchain | Standard `kotlin.jvm` plugin | Requires Android Gradle Plugin |
| Size | Minimal | Adds Android SDK overhead |

The Nextcloud Login Flow v2 uses only standard HTTP and JSON — no Android-specific APIs are needed.
