# LLD Interview Workflow

A strong design interview is a sequence of explicit decisions. The interviewer wants to see how requirements lead to a model, how responsibilities are assigned, and how the design handles change and edge cases.

## The workflow

### 1. Clarify requirements

Ask about the core use cases, actors, constraints and non-goals. Avoid designing features the prompt never requires.

### 2. State assumptions

If a requirement is ambiguous, make a reasonable assumption explicit. This is better than silently building a large design around a guess.

### 3. Identify domain concepts

Extract important entities, value objects, enums and policies. Focus on concepts that own state, enforce invariants or participate in use cases.

### 4. Assign responsibilities

For each class, ask:
- What state does it own?
- Which invariants must it protect?
- Which operations belong naturally here?
- Which dependencies does it need?

Avoid both a “god class” and a class explosion.

### 5. Model relationships

Decide whether collaborators are merely associated, whether there is a whole–part relationship, and whether lifecycle ownership justifies composition. Use inheritance only when substitutability is valid.

### 6. Walk through key flows

Trace one or two main use cases through the collaborating objects. A class diagram that cannot explain the actual flow is incomplete.

### 7. Test edge cases

Consider invalid input, missing data, duplicate requests, unavailable resources, failure during an operation and invalid state transitions. Prioritize cases that affect correctness.

### 8. Discuss trade-offs and extension points

Explain why the design is sufficient now, where behavior may vary, and what requirement change would motivate a refactor. Avoid speculative abstractions.

## Example: Parking Lot (initial model)

### Requirements to clarify
- Which vehicle types and spot types exist?
- Is parking assigned automatically or selected by the driver?
- Can a vehicle reserve a spot?
- How are fees calculated?
- What happens when no compatible spot is available?

### Candidate concepts

| Concept | Responsibility |
|---|---|
| `ParkingLot` | Coordinates floors and entry/exit operations |
| `ParkingFloor` | Manages spots on a floor |
| `ParkingSpot` | Represents availability and compatibility |
| `Vehicle` | Holds vehicle identity/type |
| `ParkingTicket` | Records a parking session |
| `FeePolicy` | Calculates the charge |
| `SpotAllocationStrategy` | Chooses among compatible available spots |

These are candidates, not mandatory classes. The final model depends on the requirements.

### Edge cases to walk through
1. No compatible spot is available.
2. A ticket is missing, invalid or already closed.
3. Two entry requests try to claim the same spot.
4. Fee calculation receives an invalid or incomplete session.
5. A vehicle attempts to exit twice.

### Interview rule

Start with the smallest model that supports the required use cases. Add patterns or new types when a concrete design pressure justifies them.
