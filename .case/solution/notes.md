# Solution notes (evaluator only)

## The fault

The endpoint's handler writes the response itself, and the media type it
declares for the payload is `text/plain` while the payload it writes is a JSON
array. Nothing in the service is malformed: the body is valid JSON, the status is
`200`, and the only disagreement is between the declaration and the bytes.

## The intended approach

The learner is expected to run the suite, read the failing expectation, find the
statement that declares the media type in the endpoint's response, recognise that
the declaration describes the payload's format rather than being part of it, and
change that one declaration to the media type of the payload the endpoint
actually sends (`application/json`). No other statement should change.

A learner who reaches the same outcome by a different route — for example by
setting the declaration from a constant defined elsewhere — is still solving the
case, provided the payload and status are untouched and the suite passes. Judging
that is the `ai` criterion's job; the automated one only reads the test run.

## What each criterion should see

- **`declared-type-matches-payload`** (`automated`, `./gradlew test`): a clean
  run with no failing tests. A run that fails on the media-type test is score 0;
  a run that fails on a payload test instead is score 1; a run that fails
  elsewhere in the suite while both of those pass is score 2.
- **`repair-confined-to-declaration`** (`ai`): a diff in which the response's
  body, its status, and the surrounding structure are unchanged, and only the
  declaration differs. Anything that rewrites the payload to match the wrong
  declaration — the inverse repair — must not be credited at any level.

## Seeded test

`ContentTypeTest.answers with a JSON media type` fails at the start and passes
once the declaration is correct. The post-source re-generate should confirm the
test's name and that the rest of the suite is green on the solution branch.
