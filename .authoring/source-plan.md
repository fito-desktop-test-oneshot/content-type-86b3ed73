# Source plan — The Orders Endpoint That Misreports Its Payload

Ordered, verifiable steps. Each step names its intent, the files it touches, and
a check with an observable outcome. Execute in order; a step is done when its
check passes.

Scenario: **greenfield**. The working solution is built first, the solution
branch is cut from it, and the defect is introduced afterwards on `main` — so
the solution is real rather than aspirational.

Conventions used below:

- Working directory is the case repo root (it contains `.case/` and `.git`).
- `$GRADLE9` is an actual Gradle 9.x release you resolve when scaffolding
  (for example the newest 9.* on gradle.org). Do not write a fabricated patch
  version into any file; the wrapper records the release you actually used.
- `$KOTLIN2` is an actual Kotlin 2.x release you resolve when scaffolding
  (for example the newest 2.* on plugins.gradle.org).

---

## 1. Scaffold the build

**Intent:** a buildable Kotlin/JVM project on the declared toolchain, accepting
any JDK at 21 or newer.

**Files:**

- `settings.gradle.kts` — `rootProject.name = "orders-service"`.
- `gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.jar`,
  `gradle/wrapper/gradle-wrapper.properties` — produced by
  `gradle wrapper --gradle-version $GRADLE9`, then committed.
- `build.gradle.kts`:

  ```kotlin
  plugins {
      kotlin("jvm") version "$KOTLIN2"
      application
  }
  repositories { mavenCentral() }
  dependencies {
      testImplementation(kotlin("test"))
      testRuntimeOnly("org.junit.platform:junit-platform-launcher")
  }
  kotlin { compilerOptions { jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_21) } }
  java {
      sourceCompatibility = JavaVersion.VERSION_21
      targetCompatibility = JavaVersion.VERSION_21
  }
  tasks.test { useJUnitPlatform() }
  application { mainClass.set("probe.AppKt") }
  ```

  No `jvmToolchain(21)` and no JDK upper bound: the build targets bytecode 21
  and runs on whatever JDK it finds, which is what "JDK 21 or newer" means.
  `junit-platform-launcher` is load-bearing — Gradle 9 refuses to run tests
  without it.

- `.gitignore` — `.gradle/`, `build/`, `.idea/`, `*.class`, `out/`.

**Verification:** `./gradlew help` exits 0, and
`./gradlew --version` reports a 9.x Gradle running on a JDK at 21 or newer.
If the local JDK is newer than 21, this step's whole point is that it still
passes.

## 2. Implement the technology surface

**Intent:** the `probe` HTTP surface the app and the test are written against —
in the tree, since the technology has no published artifact.

**Files:** `src/main/kotlin/probe/HttpServer.kt` (one file is enough; split only
if it grows) providing:

- `class HttpServer(private val port: Int)` with a private route map.
- `fun get(path: String, handler: (Exchange) -> Unit): HttpServer` — registers
  the route and returns `this`, so `HttpServer(7000).get("/orders") { … }`
  composes.
- `fun start()` — binds the port and serves, dispatching each request to the
  registered handler and writing the staged headers and body onto the wire.
- `fun request(path: String): Response` — in-process dispatch used by tests:
  runs the handler for `path` and returns the resulting `Response` without
  opening a socket.
- `class Exchange` with `fun header(name: String, value: String)` and
  `fun body(payload: String)`, each staging exactly one value. Keep them
  **independent and unchecked**: no comparison, no default media type, no
  warning when the two disagree.
- `class Response` with `val status: Int` (`200` unless a handler sets it) and
  `val mediaType: String?` — reads the staged `Content-Type` value back
  verbatim, no parsing.

**Verification:** `./gradlew compileKotlin` exits 0.

## 3. Write the endpoint

**Intent:** the working version of the service — the state the solution branch
is cut from.

**Files:** `src/main/kotlin/probe/App.kt`

```kotlin
package probe

fun main() {
    val server = HttpServer(7000)
    server.get("/orders") { exchange ->
        exchange.header("Content-Type", "application/json")
        exchange.body("""[{"id":1,"total":42.00}]""")
    }
    server.start()
}
```

No comment explains or draws attention to the declaration.

**Verification:** `./gradlew build` exits 0; `./gradlew run` (in the background)
then `curl -i http://localhost:7000/orders` returns `200` with
`Content-Type: application/json` and the orders array. Stop the server after.

## 4. Write the seeded test

**Intent:** the one test the case's starter contract names, reading the response
through the same accessor the handler writes through.

**Files:** `src/test/kotlin/probe/ContentTypeTest.kt`

```kotlin
package probe

import kotlin.test.Test
import kotlin.test.assertEquals

class ContentTypeTest {
    private val app = HttpServer(7000).get("/orders") { exchange ->
        exchange.header("Content-Type", "application/json")
        exchange.body("""[{"id":1,"total":42.00}]""")
    }

    @Test
    fun `answers with a JSON media type`() {
        val response = app.request("/orders")
        assertEquals("application/json", response.mediaType)
    }
}
```

The test builds its own `HttpServer` with `get(...)` and never binds a port, so
the suite runs without a socket. It asserts through `response.mediaType`, not
through a header map.

**Verification:** `./gradlew test` exits 0, with 1 test executed and 0 failed.

## 5. Confirm the working state is green

**Intent:** prove the gate passes before the defect exists — the solution must
be real, not hoped for.

**Verification:** `./gradlew test --rerun-tasks` exits 0. The HTML report at
`build/reports/tests/test/index.html` shows `ContentTypeTest`, one test, all
passing. If this fails, stop and fix the working state: everything after this
step depends on it.

## 6. Add the README

**Intent:** the tree the learner opens should read like the service the ticket
describes.

**Files:** `README.md` — the service is a small ordering service; `GET /orders`
answers with the orders as JSON; `./gradlew test` runs the suite. No mention of
media types, headers, or the fault.

**Verification:** `grep -n -i "content-type\|text/plain\|media type" README.md`
returns no matches.

## 7. Commit the working state and cut the solution branch

**Intent:** the solution branch exists and is green, and `main` has a clean
record of the working service.

**Actions:**

```bash
git add -A
git commit -m "Add the ordering service and its test suite"
git checkout -b case/solution-v1.0.0
```

`main` already carries the `.case/` and `.authoring/` commits; this adds the
source on top of them, and the solution branch starts from that state.

**Verification:** `git rev-parse --abbrev-ref HEAD` prints
`case/solution-v1.0.0`; `./gradlew test` still exits 0 on it.

## 8. Introduce the defect on `main`

**Intent:** realize the starter contract — exactly one failing test, for the
stated reason, with the payload and status untouched.

**Actions:**

```bash
git checkout main
```

Then, in `src/main/kotlin/probe/App.kt`, change that one statement:

- before (on the solution branch): `exchange.header("Content-Type", "application/json")`
- after (on `main`): `exchange.header("Content-Type", "text/plain")`

Nothing else changes — not the body, not the route, not the port, not the test.

**Verification:** `./gradlew test` exits non-zero and the console output
contains exactly this failure, and no other:

```
ContentTypeTest > answers with a JSON media type FAILED
    java.lang.AssertionError: expected:<application/json> but was:<text/plain>
```

`1 test completed, 1 failed` — if two or more tests fail, or the failure names
anything else, the starter contract is not realized.

## 9. Check the starter tree carries no spoilers

**Intent:** the defect is discoverable but the fix is not handed over.

**Verification:** all four of these come back empty:

```bash
grep -rn "application/json" src/main/ README.md
grep -rn "TODO\|FIXME\|XXX" src/main/ src/test/
git status --porcelain            # nothing untracked that hints at the fix
git branch --list                 # no extra branches beyond main and the solution branch
```

The first check is the important one: `application/json` must appear in
`src/test/` (where the expectation lives) and **not** in `src/main/`.

## 10. Commit the starter state

**Intent:** the starter state is a commit, so the tree the learner receives is
exactly this one.

**Actions:**

```bash
git add -A
git commit -m "Answer /orders with the deployed content type"
```

The message states what the code does, not what is wrong with it.

**Verification:** `git log --oneline -3` shows the starter commit on `main`;
`git status --porcelain` is empty. `./gradlew test` still fails exactly as in
step 8.

## 11. Final verification pass

**Intent:** both terminal states are proven, not assumed.

**Verification, on `main` (starter):**

- `./gradlew test` exits non-zero, with `ContentTypeTest > answers with a JSON
  media type FAILED` and `expected:<application/json> but was:<text/plain>` as
  the only failure.
- `curl -i http://localhost:7000/orders` (with `./gradlew run`) shows `200`, the
  orders array, and `Content-Type: text/plain`.

**Verification, on the solution branch:**

```bash
git checkout case/solution-v1.0.0
./gradlew test --rerun-tasks
```

- exits 0, with 1 test and 0 failures.
- `git diff main --stat` shows exactly one changed line, in `App.kt`, and
  nothing else.
- `curl -i http://localhost:7000/orders` (with `./gradlew run`) shows
  `Content-Type: application/json`.

Leave the checkout on `main` when finished; the solution branch must remain
local and existing.

---

## Hand-back

After this work, back inside the case tooling:

1. Refine `.case/artifacts.yaml` against the now-real tree — annotate
   `src/main/kotlin/probe/App.kt` as the target, `src/test/kotlin/probe/ContentTypeTest.kt`
   as evidence, and the technology surface as reference.
2. Refine `.case/solution/notes.md` with what the solution actually contains.
3. Re-run the case generation step over this directory (`--dir <path>`) for the
   fresh structural attestation, which also confirms `./gradlew test` from the
   built tree.
4. Then publish.
