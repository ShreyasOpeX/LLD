# 03 — UML and Design Workflow

UML helps communicate a model. It does not replace requirement analysis, responsibility assignment or trade-off reasoning.

## Topic index

- [Class diagrams and notation](class-diagrams.md) — class boxes, visibility, relationships, multiplicity, sequence and state diagrams.
- [LLD interview workflow](design-workflow.md) — requirements, assumptions, domain model, responsibilities, use cases and edge cases.
- [Object relationships](../01-oop-fundamentals/object-relationships.md) — association, aggregation, composition and lifecycle ownership.

## Default interview workflow

1. Clarify functional requirements, constraints and non-goals.
2. Identify core use cases and important invariants.
3. Extract domain concepts and assign responsibilities.
4. Model relationships and multiplicity.
5. Walk through the main flows and edge cases.
6. Implement and test incrementally.
7. Explain alternatives, extension points and trade-offs.

## Diagram conventions

Use Mermaid where it makes a design easier to understand and can be reviewed as text in Git. Keep diagrams focused: show the classes and interactions that explain the decision rather than every possible detail.
