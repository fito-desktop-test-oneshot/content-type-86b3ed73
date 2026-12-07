# Setup

Install **JDK 21 or newer** before the first build. Nothing else has to be
installed by hand: the project's Gradle wrapper fetches Gradle, the Kotlin
compiler plugin and the libraries itself on the first build.

Once the JDK is in place:

```bash
./gradlew test
```

That command builds the project and runs its suite. On a machine without the
required JDK line the wrapper fails before compiling anything.
