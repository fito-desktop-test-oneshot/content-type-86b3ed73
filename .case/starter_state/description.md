# Starter state

The project is a small Kotlin service built on Probe 86b3ed73. It builds, it
starts, and its one endpoint answers `GET /orders` with the orders as a JSON
array.

The service's own test suite is red: one test reads the response the endpoint
produces and fails, because the media type the response declares for its payload
is not the one the test expects. Nothing else in the project is in a broken
state — the payload is intact, the status is `200`, and the suite runs to
completion before reporting the failure.

There is no partial work in the tree. The starting point is the service as it
was deployed, plus its red suite.
