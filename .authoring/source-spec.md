# Source spec — The Orders Endpoint That Misreports Its Payload

What the case-project source must be. Companion: `source-plan.md` (ordered steps).
This document stands alone: every name, command and expected outcome the source
work depends on is stated inline.

## Project

A small Kotlin service that answers one request. It exposes an HTTP server on
port `7000` with a single endpoint, `GET /orders`, which writes a JSON array of
orders into the response body. A test suite reads the response the endpoint
produces and asserts on the media type the response declares.

Stack (major lines only — no patch pins):

| Tool | Line | Provided by | Notes |
|---|---|---|---|
| JDK | 21 | **learner** | The learner installs JDK 21 **or newer**; the build must accept any JDK at 21 or above and target bytecode 21. |
| Kotlin | 2 | project | Fetched by the build through the Gradle plugin. |
| Gradle | 9 | project | Via the committed wrapper (`gradlew`, `gradle/wrapper/`); resolved to an actual 9.x release at scaffold time. |

The build must never demand an exact JDK: no fixed `jvmToolchain(21)` that
fails when a newer JDK is installed, and no upper bound on the JDK line. Target
Java 21 bytecode, run on whatever JDK 21+ the machine has.

### The technology is in the tree, not a dependency

Probe 86b3ed73 publishes no artifact coordinate, so the project carries the
technology's HTTP surface itself, in the `probe` package. Its API is fixed by
the case's knowledge components and must be reproduced exactly:

| Shape | Purpose |
|---|---|
| `HttpServer(port: Int)` | Constructs the server. `HttpServer(7000)` in both the app and the test. |
| `server.get(path: String, handler: (Exchange) -> Unit)` | Registers a GET route. Returns the server, so it composes fluently: `HttpServer(7000).get("/orders") { … }`. |
| `exchange.header(name: String, value: String)` | Stages one response header field (name and value as plain strings). |
| `exchange.body(payload: String)` | Stages the response body. |
| `server.start()` | Starts listening on the port. |
| `server.request(path: String): Response` | In-process dispatch for tests: runs the matching handler and returns the produced message without opening a socket. |
| `response.mediaType: String?` | Reads the staged `Content-Type` value back, unparsed. |
| `response.status: Int` | The staged status; `200` when the handler does not set one. |

Two properties of this surface matter to the case and must not be "improved"
away while implementing it: `header` and `body` are **separate, unchecked
writes** (nothing compares them), and `mediaType` is a **convenience accessor
over a header value**, not a parser.

### Layout

```
.
├── build.gradle.kts          Kotlin/JVM build, test task on the JUnit Platform
├── settings.gradle.kts       rootProject.name = "orders-service"
├── gradlew, gradle/wrapper/  Gradle 9 wrapper (committed)
├── .gitignore                build outputs, .gradle, .idea, *.class
├── README.md                 what the service is; how to run the tests
├── src/main/kotlin/probe/
│   ├── HttpServer.kt         the technology surface above
│   └── App.kt                main() + the /orders endpoint
└── src/test/kotlin/probe/
    └── ContentTypeTest.kt    the seeded test
```

### Matching the situation fiction

The tree must read like the deployed ordering service the ticket describes:

- `README.md` says the service is a small ordering service whose `GET /orders`
  answers with the orders as JSON, and that the tests run with `./gradlew test`.
- The orders payload is two fields, `id` and `total`, e.g. a one-element array
  `[{"id":1,"total":42.00}]`.
- Nothing in `README.md`, in comments, or in commit messages names the fault,
  the media type to use, or where the declaration lives.

## Starter state

Branch: `main` (the branch that also carries `.case/`).

The contract, exactly as the case declares it (`known_state.yaml`):

- **Failing test:** `ContentTypeTest.answers with a JSON media type` — one test,
  failing because the media type the response declares does not match the one
  the test expects. Its failure message must read
  `expected:<application/json> but was:<text/plain>`.
- **Build status:** `failing` — `./gradlew test` exits non-zero, and the single
  reported failure is that test. Nothing else fails; compilation is clean.
- **Status and payload:** the endpoint answers `200` with the correct JSON body.
  Only the declaration is wrong.

Must **not** be present in the starter tree:

- the string `application/json` anywhere in `src/main/` (the fix's value)
- a comment, TODO, or README line pointing at the declaration
- a partially-correct attempt, a stray branch, or a diff hunk left in place

## Solution state

Branch: `case/solution-v1.0.0` (local; publishing is a later, separate step).

Gate commands, verbatim from the rubric:

| Gate | Command | Passing condition |
|---|---|---|
| Declared type matches payload | `./gradlew test` | The test task exits 0. |

Deliverables the solution demonstrates:

- **`code_change`** — the response's declared media type agrees with the payload
  the endpoint sends. The change is confined to the single statement that sets
  the declaration; the payload and the status are untouched.
- **`tests_passing`** — `./gradlew test` passing from a clean run.

Solution content: one statement differs from the starter state — the handler
declares `application/json` instead of `text/plain`. Nothing else changes: the
body string, the route, the port, the build files and the test are identical
between the two states.

## Constraints

From the case's `task/constraints.md`, which the source must make true:

- The orders the endpoint returns stay exactly as they are — same fields, same
  values, same element order.
- The status stays as it is (`200`).
- No new dependency and no build change: the fix lives in the service's own
  code. The technology surface is already in the tree.
- The rest of the suite keeps passing — the suite is one test, and it must be
  green on the solution branch.

Source-work constraints implied by the case:

- The two states differ **only** in the declaration (see "Solution content"),
  so the learner's diff is legible and the `ai` criterion can be judged.
- The test asserts on `response.mediaType` through the same accessor the app's
  handler writes through; it must not reach into a header map directly, or the
  case stops testing what it claims to.
