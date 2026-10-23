# 03 — UML and Design Workflow

UML helps communicate a model; it does not replace reasoning about requirements, responsibilities or trade-offs.

## Planned topics

- [ ] Clarifying requirements and recording assumptions
- [ ] Identifying entities, value objects and service responsibilities
- [ ] Class diagrams: classes, attributes, operations and visibility
- [ ] Association, multiplicity, inheritance, aggregation and composition
- [ ] Sequence diagrams for object collaboration
- [ ] State diagrams for lifecycle-heavy domains
- [ ] Turning a class diagram into a testable implementation

## Default interview workflow

1. Clarify functional requirements and scope.
2. Identify core use cases and important constraints.
3. Extract domain concepts and invariants.
4. Assign responsibilities and define collaborations.
5. Draw a class diagram and validate relationships.
6. Walk through key flows and edge cases.
7. Implement incrementally and test behavior.
8. Discuss alternatives, extensibility and trade-offs.

## Diagram convention

Use Mermaid where it makes a design easier to understand and can be reviewed as text in Git. Keep diagrams focused; avoid including every class when a smaller view explains the decision.
