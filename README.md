# Low-Level Design (LLD)

A structured, hands-on journey from object-oriented programming fundamentals to interview-ready Low-Level Design in Java.

> **Learning approach:** Understand the intuition and trade-offs first, design before coding, implement independently, then review and refine. The goal is not to memorize patterns; it is to make sound design decisions and explain them clearly.

## Learning roadmap

| Stage | Topics | Status |
|---|---|---|
| 01 | OOP fundamentals and object relationships | In progress |
| 02 | SOLID principles | Planned |
| 03 | UML and design workflow | Planned |
| 04 | Creational, structural, and behavioral design patterns | Planned |
| 05 | LLD interview problems | Planned |
| 06 | Interview revision and mock designs | Planned |

## Repository structure

```text
LLD/
├── README.md
├── ROADMAP.md
├── 01-oop-fundamentals/
│   ├── README.md
│   └── object-relationships.md
├── 02-solid-principles/
├── 03-uml-and-design/
├── 04-design-patterns/
├── 05-lld-problems/
└── 06-interview-revision/
```

Folders will receive focused notes as each topic is learned and reviewed. Empty future sections may be added when their content is ready.

## How to study each topic

1. **Intuition:** Explain the idea in your own words.
2. **Model:** Identify responsibilities, relationships, and invariants.
3. **Trade-offs:** Know when the technique helps and when it adds unnecessary complexity.
4. **Practice:** Solve a small scenario before looking at a complete implementation.
5. **Review:** Check edge cases, extensibility, testability, and interview communication.

## Design principles for this repository

- Prefer composition over inheritance when it better models the relationship.
- Depend on stable abstractions when implementations may vary.
- Keep classes focused on clear responsibilities.
- Introduce patterns to solve real design problems, not just to use a named pattern.
- Treat UML relationships as domain-modeling choices; Java references alone do not prove ownership.
- Write code independently during exercises, then use review feedback to improve it.

## Progress

- [x] Initialize repository and learning structure
- [x] Document OOP pillars and object relationships
- [ ] Study SOLID principles with design violations and refactoring
- [ ] Document UML notation and the LLD interview workflow
- [ ] Add design pattern notes and comparisons
- [ ] Complete and document interview-style LLD problems
