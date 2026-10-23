# Low-Level Design (LLD)

A practical, Java-focused guide to Low-Level Design — from object-oriented fundamentals to common SDE-1 interview problems.

> **Learning philosophy:** Understand the problem before choosing a pattern. Model responsibilities and object lifecycles, explain trade-offs, implement independently, and improve the design through review.

## Learning dashboard

| Stage | Focus | Status |
|---|---|---|
| 01 | OOP fundamentals and object relationships | In progress |
| 02 | SOLID principles | Next |
| 03 | UML and design workflow | Planned |
| 04 | Design patterns | Planned |
| 05 | Complete LLD problems | Planned |
| 06 | Interview revision | Planned |

See [ROADMAP.md](ROADMAP.md) for the five-day intensive plan and expected deliverables.

## Documentation map

| Section | Contents |
|---|---|
| [01 — OOP Fundamentals](01-oop-fundamentals/README.md) | Four pillars, has-a vs. is-a, design intuition |
| [Object Relationships](01-oop-fundamentals/object-relationships.md) | Association, aggregation, composition, UML notation, examples and exercises |
| [02 — SOLID Principles](02-solid-principles/README.md) | SRP, OCP, LSP, ISP, DIP; violations and refactoring |
| [03 — UML and Design](03-uml-and-design/README.md) | Requirements, class diagrams, relationships and design workflow |
| [04 — Design Patterns](04-design-patterns/README.md) | Pattern intent, applicability, alternatives and trade-offs |
| [05 — LLD Problems](05-lld-problems/README.md) | Parking Lot, Vending Machine, Elevator, Splitwise and more |
| [06 — Interview Revision](06-interview-revision/README.md) | Checklists, questions, pitfalls and mock-interview preparation |

## How to use these notes

For each topic:

1. **Understand the intent** — what problem does the concept solve?
2. **Model the domain** — identify responsibilities, invariants, relationships and lifecycle rules.
3. **Compare alternatives** — understand trade-offs and the cost of added abstraction.
4. **Practice independently** — attempt the design before looking at a complete solution.
5. **Review and revise** — test edge cases, extensibility, readability and testability.

## Repository conventions

- Notes use consistent headings, comparison tables and examples.
- Mermaid diagrams are included when they clarify structure or behavior.
- Code examples illustrate a concept; problem implementations are written independently during practice.
- Patterns are introduced to solve a design problem, not to satisfy a checklist.
- UML relationships reflect domain semantics; a Java reference alone does not prove ownership.
- Progress is updated as sections are completed.

## Progress checklist

- [x] Initialize repository and roadmap
- [x] Document OOP pillars
- [x] Document association, aggregation and composition
- [ ] Learn and apply SOLID principles
- [ ] Practice UML and the LLD interview workflow
- [ ] Compare core design patterns
- [ ] Complete and review interview-style designs
