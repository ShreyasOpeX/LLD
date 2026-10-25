# Parking Lot — UML Class Diagram and Relationships

## 1. Class diagram

The diagram captures the first-pass design developed during the walkthrough.

```mermaid
classDiagram
    class ParkingLot {
        -floors
        -allocationStrategy
        -feeStrategy
        +parkVehicle(vehicle)
        +exitVehicle(ticketId)
    }

    class ParkingFloor {
        -floorNumber
        -spots
        +getCandidateSpots(vehicle)
    }

    class ParkingSpot {
        -spotId
        -size
        -occupied
        +isCompatible(vehicle)
        +isAvailable()
        +tryOccupy(vehicle)
        +release()
    }

    class Vehicle {
        -licensePlate
        -type
    }

    class ParkingTicket {
        -ticketId
        -entryTime
        -exitTime
        -status
        +getStatus()
        +complete(exitTime)
    }

    class SpotAllocationStrategy {
        <<interface>>
        +selectSpot(vehicle, candidates)
    }

    class FeeStrategy {
        <<interface>>
        +calculateFee(ticket)
    }

    class FirstAvailableStrategy {
        +selectSpot(vehicle, candidates)
    }

    class NearestSpotStrategy {
        +selectSpot(vehicle, candidates)
    }

    class HourlyFeeStrategy {
        +calculateFee(ticket)
    }

    class WeekendFeeStrategy {
        +calculateFee(ticket)
    }

    ParkingLot "1" *-- "1..*" ParkingFloor : contains
    ParkingFloor "1" *-- "1..*" ParkingSpot : contains

    ParkingTicket "*" --> "1" Vehicle : records
    ParkingTicket "*" --> "1" ParkingSpot : assigned to

    ParkingLot --> SpotAllocationStrategy : uses
    ParkingLot --> FeeStrategy : uses

    SpotAllocationStrategy <|.. FirstAvailableStrategy
    SpotAllocationStrategy <|.. NearestSpotStrategy
    FeeStrategy <|.. HourlyFeeStrategy
    FeeStrategy <|.. WeekendFeeStrategy
```

## 2. Relationship reasoning

### Composition: `ParkingLot` contains `ParkingFloor`; `ParkingFloor` contains `ParkingSpot`

The model assumes that floors belong to a lot and spots belong to their floor. The filled diamond represents a strong whole-part relationship with assumed lifecycle ownership.

Composition is a domain decision, not a conclusion drawn merely because one object holds a reference to another. If floors or spots were independently managed and could outlive the lot/floor, a different relationship might be more accurate.

### Association: `ParkingTicket` references `Vehicle` and `ParkingSpot`

The ticket records which vehicle used which spot. It does not own the lifecycle of either the vehicle or the physical spot.

The multiplicities express that each ticket records one vehicle and one assigned spot, while a vehicle or spot may be referenced by multiple tickets across different parking sessions over time. The domain invariant still forbids two active tickets from occupying the same spot simultaneously.

### Dependency: `ParkingLot` uses strategy interfaces

The lot depends on the abstractions `SpotAllocationStrategy` and `FeeStrategy`, not on a specific algorithm. This keeps orchestration separate from replaceable policy and supports dependency inversion.

### Realization: concrete strategies implement interfaces

- `FirstAvailableStrategy` and `NearestSpotStrategy` implement `SpotAllocationStrategy`.
- `HourlyFeeStrategy` and `WeekendFeeStrategy` implement `FeeStrategy`.

This is the Strategy pattern because the design has independently replaceable allocation and pricing algorithms. The pattern is justified by those explicit variation points.

## 3. Important boundaries

- `ParkingLot` coordinates; it does not own every spot's occupancy state.
- `ParkingSpot` enforces its own compatibility and occupancy invariants.
- `ParkingFloor` organizes spots and exposes candidates.
- `SpotAllocationStrategy` selects from candidates; it should not need to know the internal storage of floors.
- `ParkingTicket` records a session; it does not decide whether entry succeeded.
- `FeeStrategy` calculates a fee; payment collection is not part of this model.

## 4. Diagram limits

This is a domain class diagram, not a complete implementation blueprint. It intentionally omits constructors, exact Java types, repositories, persistence, payment gateways and concurrency primitives. Add those only when the next design or implementation step needs them.
