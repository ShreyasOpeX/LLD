# Parking Lot — Entry, Exit and Edge Cases

## 1. Vehicle entry flow

1. `ParkingLot` receives a vehicle.
2. The lot gathers candidate spots across its floors, directly or through a helper.
3. `SpotAllocationStrategy` selects a candidate that is compatible with the vehicle and currently available.
4. If no suitable candidate exists, the lot returns a clear domain result such as `NO_COMPATIBLE_SPOT_AVAILABLE`.
5. `ParkingSpot.tryOccupy(vehicle)` validates and claims the spot. The claim must succeed atomically with respect to competing entry requests.
6. Only after the claim succeeds, the lot coordinates creation/issuance of a `ParkingTicket` containing the vehicle, assigned spot and entry time.
7. The ticket is returned to the caller.

### Why the order matters

Finding a spot and claiming it are separate operations. A spot may be selected as a candidate and then claimed by another request before this request reaches it. The claim operation must therefore re-check availability and compatibility.

If the claim fails, do not issue a ticket. The workflow can try another candidate or return a clear failure, depending on the allocation policy and requirements.

## 2. Vehicle exit flow

1. `ParkingLot` receives a ticket ID.
2. The lot looks up the corresponding ticket and checks that it exists and is active.
3. The configured `FeeStrategy` calculates the charge from the parking session and applicable pricing policy.
4. The exit operation follows a defined completion policy. Once the operation is accepted and can safely complete, the ticket is marked completed with an exit time and the assigned spot is released.
5. The final fee and exit result are returned.

### Failure-ordering consideration

Do not complete the ticket or release the spot prematurely if an earlier required step can still fail. If fee calculation fails, the session should not be left half-completed. If payment is introduced, payment authorization/confirmation and session completion need an explicit policy; a fee calculation alone is not payment.

The exact transaction boundary depends on whether the implementation is in-memory or persistent. This exercise focuses on the domain contract and makes the failure policy explicit rather than pretending all operations are automatically atomic.

## 3. Edge cases

| Scenario | Expected design behavior |
|---|---|
| No compatible spot exists | Return a clear no-capacity/no-compatible-spot result; do not issue a ticket |
| Spot is available but too small | Reject it as incompatible |
| Candidate becomes occupied before claim | Claim fails safely; retry another candidate or return failure |
| Ticket ID is unknown | Reject exit without changing spot or ticket state |
| Ticket is already completed | Reject duplicate exit without charging/completing twice |
| Ticket has incomplete session data | Fee calculation must reject or handle the invalid session according to an explicit policy |
| Vehicle tries to exit twice | The second exit is rejected because the ticket is no longer active |
| Fee calculation fails | Do not leave ticket and spot in a misleading partially completed state |
| Two entry requests choose the same spot | At most one claim succeeds |
| Spot release is requested while already available | Reject or treat idempotently according to an explicit domain rule; do not silently corrupt state |

## 4. Core invariants

- A spot cannot be occupied by two vehicles simultaneously.
- An incompatible vehicle cannot occupy a spot.
- A ticket is issued only after a spot has been successfully claimed.
- An active ticket refers to the vehicle and spot for that parking session.
- A completed ticket cannot be used to complete the same session again.
- A spot is not released for a ticket that does not own its active parking session.
- Allocation policy changes do not require rewriting spot state management.
- Fee policy changes do not require rewriting allocation or ticket lifecycle logic.

## 5. Concurrency lesson

A sequence like “check availability, then mark occupied” is unsafe if those are two independent operations with no protection. Two requests can both observe the spot as available.

The domain operation `tryOccupy(vehicle)` should enforce the check and state transition as one indivisible claim. A real implementation may use synchronization, a database conditional update, a lock, or another mechanism appropriate to its runtime and persistence model. The diagram intentionally does not prescribe a specific mechanism.

## 6. Interview walkthrough

When explaining this design, walk through at least these scenarios:

1. A car arrives and a compatible spot is available.
2. A truck arrives but no compatible spot exists.
3. Two vehicles try to claim the same spot at nearly the same time.
4. A valid ticket exits and the fee is calculated.
5. The same ticket is presented for exit a second time.
6. The pricing policy changes from hourly to weekend pricing.

For each scenario, identify the coordinating object, the state owner, the policy collaborator and the expected failure or success result.
