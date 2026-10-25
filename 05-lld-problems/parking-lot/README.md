# Parking Lot — LLD Walkthrough

This folder records the Parking Lot design exactly in the order we worked through it: requirements first, then domain concepts, responsibilities, APIs, UML relationships, flows and edge cases. It is a design reference, not an implementation.

> **Learning rule:** Do not start by writing classes immediately. Clarify requirements, identify responsibilities, model relationships, and validate the design through real use cases before implementing it.

## Walkthrough

1. [Requirements and domain model](requirements-and-domain-model.md) — scope, assumptions, domain concepts and why each concept exists.
2. [Responsibilities and candidate APIs](responsibilities-and-apis.md) — ownership of state, coordination, ticket issuance, policy boundaries and conceptual operations.
3. [UML class diagram and relationships](class-diagram.md) — multiplicity, composition, association, dependency and interface realization.
4. [Entry/exit flows and edge cases](flows-and-edge-cases.md) — step-by-step flows, invariants, failures and concurrency considerations.

## Design at a glance

- `ParkingLot` coordinates the entry and exit workflow.
- `ParkingFloor` organizes spots and helps expose candidates.
- `ParkingSpot` owns its occupancy state and enforces compatibility.
- `Vehicle` represents vehicle identity and type.
- `ParkingTicket` records the parking session.
- `SpotAllocationStrategy` chooses among compatible, available candidates.
- `FeeStrategy` applies the pricing policy.

## Important decisions

- A spot owns its own availability state; the lot does not directly own every spot's occupancy flag.
- The lot coordinates ticket issuance. A ticket represents the session; it does not decide whether entry succeeded.
- Allocation and fee calculation are replaceable policies.
- Candidate discovery, candidate selection and safely claiming a spot are separate concerns.
- No reservation system, payment gateway, camera integration or distributed infrastructure is included in this first version.

## Practice approach

Read the requirements and model first. Try explaining each responsibility and relationship without looking at the later files. Then trace entry and exit, including failure paths, and only then implement the design independently.
