# Parking Lot — Class Responsibilities and Candidate APIs

This document records the responsibility decisions from the design discussion. The operations below are conceptual API contracts, not Java implementation code.

## 1. Responsibility map

### `ParkingLot` — workflow coordinator

- Coordinates vehicle entry and exit.
- Gathers candidate spots across floors, directly or through a helper.
- Uses the configured allocation strategy to select a candidate.
- Coordinates the successful claim and ticket issuance.
- Looks up and validates tickets during exit.
- Uses the configured fee strategy to calculate the charge.
- Returns clear domain outcomes, including when no compatible spot is available.

It should not own every spot's occupancy flag or contain all allocation and pricing algorithms.

### `ParkingFloor` — spot organization

- Owns or manages the collection of spots on its floor.
- Provides candidate spots or a search operation for a vehicle.
- Does not decide the entire lot's entry workflow.
- Does not independently implement the global allocation policy across all floors.

### `ParkingSpot` — local state and invariants

- Knows its identifier, floor/location, size and occupancy state.
- Checks whether a vehicle is compatible.
- Reports whether it is available.
- Safely claims a spot only if it remains available and compatible.
- Releases an occupied spot under valid conditions.

A spot should protect its own state transitions. A check followed by a separate unchecked mutation can race with another entry request; the claim operation must validate and change state as one safe operation.

### `Vehicle` — domain identity

- Holds vehicle identity, such as a license plate, and vehicle type.
- Does not search for, choose or reserve its own spot.

### `ParkingTicket` — parking-session record

- Records the ticket identifier, vehicle, assigned spot, entry time, optional exit time and status.
- Represents an active or completed parking session.
- Provides session information required by fee calculation.

The ticket does not independently decide that entry succeeded. The lot or an entry coordinator issues it after a spot is successfully claimed.

### `SpotAllocationStrategy` — selection policy

- Receives the vehicle and candidate spots.
- Selects a compatible, available candidate according to the configured policy.
- Reports that no suitable candidate exists when selection fails.

Possible implementations include first-available and nearest-spot strategies.

### `FeeStrategy` — pricing policy

- Calculates the charge for a parking session according to pricing rules.
- Uses the ticket's session details, including duration and any other required pricing inputs.
- Can be replaced without changing allocation or ticket lifecycle logic.

Possible implementations include hourly and weekend-based pricing.

## 2. Candidate API surface

| Class / interface | Conceptual operations | Purpose |
|---|---|---|
| `ParkingLot` | `parkVehicle(vehicle)`, `exitVehicle(ticketId)` | Coordinate the use cases |
| `ParkingFloor` | `getCandidateSpots(vehicle)` | Expose candidate spots from a floor |
| `ParkingSpot` | `isCompatible(vehicle)`, `isAvailable()`, `tryOccupy(vehicle)`, `release()` | Enforce local rules and state transitions |
| `ParkingTicket` | `getStatus()`, `complete(exitTime)` | Track session lifecycle |
| `SpotAllocationStrategy` | `selectSpot(vehicle, candidates)` | Choose a candidate |
| `FeeStrategy` | `calculateFee(ticket)` | Apply pricing rules |

These names are a first-pass contract. Exact return types, validation errors and whether candidate discovery belongs in a floor or a dedicated search component can be refined when implementing.

## 3. Ticket creation responsibility

Separate two questions:

- **Who represents the ticket?** `ParkingTicket`.
- **Who decides when a ticket should be issued?** `ParkingLot` coordinates this after successful spot allocation and claim.

For this small design, a dedicated ticket factory or entry service is not necessary. Introduce one only if ticket construction or entry orchestration grows enough to justify the extra abstraction.

## 4. Fee-policy change

If hourly pricing changes to weekend pricing, replace or configure the `FeeStrategy` implementation. The following should remain unaffected:

- Spot discovery and allocation
- Spot compatibility and occupancy
- Ticket lookup and session identity
- The overall entry workflow

The ticket supplies session data; the fee strategy applies pricing policy. Calculating a fee and collecting a payment are separate responsibilities. Payment processing is outside the current scope.

## 5. Exit failure handling

Do not complete the ticket or release the spot prematurely if exit processing can still fail. Define the order and recovery policy explicitly. If payment is later introduced, specify how payment failure affects session completion and spot release.

For the learning version, keep the exit workflow in `ParkingLot`; add a separate service or repository only when the requirements justify it.
