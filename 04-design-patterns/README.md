# 04 — Design Patterns

A design pattern is a reusable approach to a recurring design problem. Learn the intent and trade-offs first; do not force a pattern into a design that does not need it.

## Planned catalog

| Pattern | Main intent | Typical scenario |
|---|---|---|
| Strategy | Encapsulate interchangeable behavior | Multiple pricing or payment rules |
| Factory | Centralize object creation decisions | Selecting a compatible implementation |
| Builder | Construct complex objects step by step | Objects with many optional parameters |
| Observer | Notify subscribers about an event | Domain events and listeners |
| Decorator | Add behavior by wrapping an object | Composable behavior around a contract |
| State | Vary behavior with an object's state | Vending machine or order lifecycle |
| Chain of Responsibility | Pass a request through handlers | Validation or processing pipelines |

## Planned format for each pattern

- Problem and intent
- Structure and collaborators
- Mermaid diagram where useful
- Small Java example
- When to use it and when not to
- Alternatives and trade-offs
- Common interview questions

## Selection rule

Start with the changing behavior or design pressure. Then decide whether a pattern reduces coupling or complexity enough to justify its extra types and indirection.
