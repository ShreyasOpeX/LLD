# Day 1 — OOP, SOLID and UML Revision

Use this page for fast revision after studying the detailed notes.

## OOP pillars

- **Encapsulation:** protect state and valid transitions.
- **Abstraction:** expose a useful contract and hide implementation detail.
- **Inheritance:** model a valid subtype relationship.
- **Polymorphism:** use different implementations through a common contract.

Ask yourself: what invariant is protected, what contract is exposed, and can a subtype safely replace its parent?

## Object relationships

| Relationship | Quick meaning | Example |
|---|---|---|
| Association | Knows about / collaborates with | Doctor and Patient |
| Aggregation | Weak whole–part; part remains independent | University and Professor |
| Composition | Strong ownership; lifecycle tied to whole | Order and OrderLine |

- UML aggregation: hollow diamond at the whole.
- UML composition: filled diamond at the whole.
- A Java reference does not by itself imply ownership.
- State lifecycle assumptions explicitly when a scenario is ambiguous.

## SOLID in one line

- **SRP:** one cohesive reason to change.
- **OCP:** extend likely variations without repeatedly modifying stable code.
- **LSP:** subtypes preserve base-contract guarantees.
- **ISP:** clients should not depend on irrelevant methods.
- **DIP:** high-level policy depends on meaningful abstractions rather than concrete infrastructure.

## UML essentials

- `+` public, `-` private, `#` protected, `~` package.
- Solid line: association.
- Dashed arrow: dependency.
- Solid line with hollow triangle: inheritance/generalization.
- Hollow diamond: aggregation.
- Filled diamond: composition.
- Multiplicity: `1`, `0..1`, `0..*`, `1..*`.
- Sequence diagram: message flow over time.
- State diagram: states and transitions.

## LLD design workflow

1. Clarify requirements and non-goals.
2. Record assumptions.
3. Identify domain concepts and invariants.
4. Assign cohesive responsibilities.
5. Model relationships and multiplicity.
6. Walk through use cases.
7. Test edge cases and failure paths.
8. Explain trade-offs and justified extension points.

## Common interview mistakes

- Equating encapsulation with private fields only.
- Using inheritance merely for code reuse.
- Treating composition as any object reference.
- Adding interfaces without a real contract or likely variation.
- Applying patterns before understanding the problem.
- Drawing a class diagram without walking through behavior.
- Ignoring invalid states, duplicate operations or failure paths.

## SDE-1 vs SDE-2 expectation

**SDE-1:** define concepts, identify violations, draw a reasonable model and explain the basic fix.

**SDE-2:** defend trade-offs, reason about behavioral contracts and lifecycles, identify the axis of change, explain abstraction costs, and adapt the design when requirements change.

## Self-check

1. Explain abstraction vs. encapsulation using a backend example.
2. Why is a Java reference not proof of composition?
3. Refactor an invoice service that calculates, persists, renders and emails.
4. Explain why a subtype can violate LSP even when methods compile.
5. How are DIP and dependency injection different?
6. Design a Parking Lot at a high level and name three edge cases.
