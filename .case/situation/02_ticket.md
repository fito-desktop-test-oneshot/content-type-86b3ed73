# ORD-4312 — clients say /orders is not JSON

**Reporter:** Integration team (Partner Portal)
**Priority:** High
**Status:** Open

---

Our portal reads the orders feed on the half hour. Since the last deploy the
feed has stopped parsing.

The request succeeds. The connection is fine. The data arrives — we can see the
orders in the raw response, ids and totals and all. But our client does not treat
what came back as structured data, so the import step rejects the feed and the
whole batch is skipped.

We are not asking for a schema change and we are not asking for different
fields. The payload is what we expect. What the response says about the payload
is not.

Two requests from this morning, for reference:

    GET /orders  ->  200
    body: [{"id":1,"total":42.00}]

Three teams consume this endpoint and two of them are affected. Please look at
what the service reports about its own response, not at what it puts in it.
