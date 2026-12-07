# Constraints

- The orders the endpoint returns stay exactly as they are — same fields, same
  values, same order of elements.
- The status the endpoint answers with stays as it is.
- No new dependency, and no build change: the fix lives in the service's own
  code.
- The rest of the suite keeps passing.
