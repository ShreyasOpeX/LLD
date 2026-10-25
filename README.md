# Low-Level Design (LLD)

A practical, Java-focused guide to Low-Level Design — from object-oriented fundamentals to common SDE-1 interview problems, with enough depth to discuss trade-offs at SDE-2 level.

> **Learning philosophy:** Understand the problem before choosing a pattern. Model responsibilities and object lifecycles, explain trade-offs, implement independently, and improve the design through review.

## Learning dashboard

| Stage | Focus | Status |
|---|---|---|
| 01 | OOP fundamentals and object relationships | Documented |
| 02 | SOLID principles | Documented |
| 03 | UML and design workflow | Documented |
| 04 | Design patterns | Planned |
| 05 | Complete LLD problems | Parking Lot design documented; implementation pending |
| 06 | Interview revision | Day 1 guide available |

See [ROADMAP.md](ROADMAP.md) for the five-day intensive plan and expected deliverables.

## Documentation map

| Section | Contents |
|---|---|
| [01 — OOP Fundamentals](01-oop-fundamentals/README.md) | Pillars, has-a vs. is-a and design intuition |
| [OOP pillars — detailed notes](01-oop-fundamentals/oop-pillars.md) | Encapsulation, abstraction, inheritance and polymorphism |
| [Object Relationships](01-oop-fundamentals/object-relationships.md) | Association, aggregation, composition, UML notation and lifecycle examples |
| [02 — SOLID Principles](02-solid-principles/README.md) | Index and comparison of SRP, OCP, LSP, ISP and DIP |
| [03 — UML and Design](03-uml-and-design/README.md) | UML notation and LLD interview workflow |
| [Class diagrams](03-uml-and-design/class-diagrams.md) | Class boxes, visibility, relationships, multiplicity and diagrams |
| [Design workflow](03-uml-and-design/design-workflow.md) | Requirements, responsibilities, flows, edge cases and Parking Lot example |
| [04 — Design Patterns](04-design-patterns/README.md) | Pattern intent, applicability, alternatives and trade-offs |
| [05 — LLD Problems](05-lld-problems/README.md) | Problem backlog and practice workflow |
| [Parking Lot — complete design walkthrough](05-lld-problems/parking-lot/README.md) | Requirements, domain model, responsibilities, candidate APIs, UML, flows and edge cases |
| [06 — Interview Revision](06-interview-revision/README.md) | Revision guides, checklists and interview preparation |

## How to use these notes

1. **Understand the intent:** what problem does the concept solve?
2. **Model the domain:** identify responsibilities, invariants, relationships and lifecycle rules.
3. **Compare alternatives:** understand trade-offs and the cost of added abstraction.
4. **Practice independently:** attempt the design before looking at a complete solution.
5. **Review and revise:** test edge cases, extensibility, readability and testability.

## Repository conventions

- Notes use consistent headings, comparison tables and examples.
- Mermaid diagrams are included when they clarify structure.
- Code examples illustrate concepts; problem implementations are written independently during practice.
- Patterns solve design problems; they are not checklist items.
- UML relationships reflect domain semantics; a Java reference alone does not prove ownership.
- Progress is updated as sections are completed.

## Progress checklist

- [x] Document OOP pillars and object relationships
- [x] Document all five SOLID principles with examples and trade-offs
- [x] Document UML notation and the LLD interview workflow
- [x] Document the Parking Lot requirements, domain model, responsibilities, APIs, UML and core flows
- [ ] Implement and test the Parking Lot design independently
- [ ] Study and compare core design patterns
- [ ] Complete and review additional interview-style designs
- [ ] Finish mock interview and final revision
