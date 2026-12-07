# The suite as it stands on your first day

The project's test task, run once, unchanged:

```text
$ ./gradlew test

> Task :test FAILED

ContentTypeTest > answers with a JSON media type FAILED
    java.lang.AssertionError: expected:<application/json> but was:<text/plain>
        at ContentTypeTest.kt:12

1 test completed, 1 failed


FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':test'.
> There were failing tests. See the report at: build/reports/tests/test/index.html
```

The report at the path above breaks the same result down test by test, with the
full response the client side received.
