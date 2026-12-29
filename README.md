# SharedRides

SharedRides is a small web system for students and staff commuting to the university. Drivers publish upcoming car rides with a route, pickup areas, departure time, and available seats. Passengers browse matching rides and submit a ride request for a seat, while the system checks the pickup point through Maps Service. Today, this is coordinated in messy group chats: rides fill up without warning, two passengers think they got the last seat, and requests go unanswered until departure. The system keeps seat availability accurate and gives both roles a clear way to track request statuses.

| | |
|---|---|
| **Author** | Popiuk Denys, IPZ-33 |
| **Roles** | Passenger, Driver |
| **Main use case** | Request Ride |
| **Entity with a life cycle** | RideRequest: Requested → Accepted, Declined, Cancelled or Expired |
| **External system** | Maps Service (simulated in Lab 5) |

## Labs

| Lab | What is in it | Page |
|---|---|---|
| 1 — Requirements | use case diagram; the specification of one use case | [docs/1-requirements](docs/1-requirements/README.md) |
| 2 — Structure and data | class diagram; ERD; how one maps to the other | [docs/2-structure](docs/2-structure/README.md) |
| 3 — Behavior | one sequence diagram; one state machine with its state-event table | [docs/3-behavior](docs/3-behavior/README.md) |
| 4 — Architecture | C4 model: system context and container views; one decision record | [docs/4-architecture](docs/4-architecture/README.md) |
| 5 — Build and check | the code of the main use case, and the code compared with the models | [docs/5-build](docs/5-build/README.md) |

How AI was used: [docs/ai-log.md](docs/ai-log.md).

## Business rules

The rules of your subject area that the system must keep, whoever uses it. Write two in Lab 1; add a row whenever
you find another one (a guard or a time event of your state machine in Lab 3 is a business rule too).

| # | Rule |
|---|---|
| BR-1 | A ride has a fixed number of passenger seats, at least one. Its free seats are its seats minus its accepted ride requests. |
| BR-2 | A passenger has at most one active ride request (Requested or Accepted) for the same ride. |
| BR-3 | A driver can accept a ride request only while the ride has at least one free seat. |
| BR-4 | A passenger can cancel their own ride request only while its status is Requested or Accepted. |
| BR-5 | A ride request that gets no answer before the ride departs expires, so that it does not stay pending after departure. |
