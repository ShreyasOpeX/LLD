# Parking Lot — Requirements and Domain Model

## 1. Start with requirements, not classes

Before choosing classes or design patterns, clarify what the system must do. This first version uses the following scope.

### Functional requirements

- Support cars, motorcycles and trucks.
- Support multiple parking floors.
- Support different parking spot sizes and vehicle/spot compatibility.
- Automatically allocate a compatible, available spot when a vehicle enters.
- Issue a parking ticket after successful allocation.
- Calculate the fee when the vehicle exits, based on parking duration and the active fee policy.
- Handle the case where no compatible spot is available.
- Look up a parking session by ticket ID and reject invalid or already-completed exits.

### Assumptions

- A vehicle occupies one spot at a time.
- A spot cannot be assigned to two vehicles simultaneously.
- Reservations are out of scope for this version.
- The first version focuses on core domain logic rather than payment gateways, cameras or distributed-system infrastructure.
- The lot uses an allocation policy to choose a spot; drivers do not choose a specific spot.
- Pricing is a replaceable policy rather than logic embedded in the lot or ticket.

### Questions worth clarifying in an interview

- Which vehicle types and spot sizes exist?
- Can a large vehicle use a smaller spot, or must spot size meet a defined compatibility rule?
- How is the “best” spot chosen: first available, nearest entrance or another policy?
- Are reservations supported?
- Is the fee hourly, flat-rate, weekend-based or something else?
- What should happen if no compatible spot is available?
- What should happen if exit processing fails?

State assumptions explicitly instead of silently expanding the design.

## 2. Identify the domain concepts

These are candidate concepts justified by the requirements, not classes to create automatically.

| Concept | Why it exists | Responsibility |
|---|---|---|
| `ParkingLot` | The system needs a coordinator for entry and exit | Coordinates the workflow across floors and policies |
| `ParkingFloor` | The lot has multiple floors | Groups spots and helps expose candidate spots |
| `ParkingSpot` | Each physical spot has size and occupancy | Owns availability state and checks vehicle compatibility |
| `Vehicle` | Allocation depends on vehicle identity and type | Represents the vehicle being parked |
| `ParkingTicket` | The parking session needs an identifier and timestamps | Records vehicle, assigned spot, entry/exit times and session status |
| `SpotAllocationStrategy` | The selection rule may vary | Chooses a suitable spot from candidates |
| `FeeStrategy` | Pricing rules may vary | Calculates the fee for a parking session |

## 3. Keep state ownership distinct from coordination

- **State ownership:** `ParkingSpot` knows whether that specific spot is occupied and protects valid occupancy transitions.
- **Organization:** `ParkingFloor` groups its spots and can help expose candidates.
- **Coordination:** `ParkingLot` coordinates the overall entry and exit use cases.
- **Policy:** `SpotAllocationStrategy` chooses which candidate to use; `FeeStrategy` calculates the charge.
- **Session record:** `ParkingTicket` captures the parking session, but does not independently decide whether the vehicle was successfully admitted.

These distinctions prevent one class from becoming responsible for everything.

## 4. Candidate discovery versus selection

The lot can gather candidate spots across its floors. The allocation strategy then chooses from those candidates.

A candidate must be both:

1. **Available** — no vehicle currently occupies it.
2. **Compatible** — the spot can accommodate the vehicle type under the domain's size rules.

The strategy should not need to know the internal structure used to store floors. Likewise, finding a candidate does not guarantee it will still be available when claimed; the spot must validate the claim.

## 5. Patterns are justified by change

A strategy interface is useful when the selection or pricing policy needs to vary independently:

- `FirstAvailableStrategy` versus `NearestSpotStrategy`
- `HourlyFeeStrategy` versus `WeekendFeeStrategy`

Do not add a pattern merely to follow a checklist. It is justified here because allocation and pricing are explicit, independently replaceable rules.
