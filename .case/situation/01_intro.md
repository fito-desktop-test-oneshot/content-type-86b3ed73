# A service that answers, but not correctly

You have joined the team that looks after the ordering service. It is a small
Kotlin project with one job: when a client asks for the orders, it hands them
over.

The service is not broken in any way that stops it working. It starts, it
answers, the connection is closed cleanly, and the orders it returns are the
right orders. Whoever wrote it knew what they were doing — the endpoint is a
handful of lines, and the payload is exactly what the business asked for.

What is not right is how the service describes what it just sent. The clients
that consume it have started parsing the answers as plain text, and some of them
are refusing to parse them at all. The team lead's summary, delivered the way
these things usually are, was: "everything is there, the wrong thing is being
said about it."

The project carries a test suite, and the suite is red. That is your starting
point — not because the answer is hidden there, but because it is the one piece
of the service that is already complaining in the same terms the clients are.

Your job is to get the endpoint and its contract back into agreement, and to
leave everything else about the response alone. The orders should stay the
orders; the endpoint should keep answering the way it does; the failure should
stop.
