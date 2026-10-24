# Dependency Inversion Principle (DIP)

> High-level policy should not depend directly on low-level implementation details. Both should depend on abstractions appropriate to the boundary.

DIP helps keep business rules independent from infrastructure details such as email providers, databases or external APIs.

## Design smell

`OrderService` directly constructs `EmailSender`. The business workflow is coupled to a specific delivery mechanism and is harder to test without that implementation.

## Refactor direction

Define an appropriate contract such as `NotificationSender`. The high-level service depends on the contract; concrete email or SMS implementations fulfill it.

```mermaid
classDiagram
    class OrderService
    class NotificationSender {
        <<interface>>
        +send(message)
    }
    class EmailSender
    class SmsSender
    OrderService --> NotificationSender
    EmailSender ..|> NotificationSender
    SmsSender ..|> NotificationSender
```

## Spring Boot connection

Constructor injection is a common way to supply the implementation:

- The service declares the dependency it needs.
- Spring creates and wires a matching implementation.
- Tests can provide a fake or mock implementation.

**Important distinction:** dependency injection is a mechanism for supplying dependencies; DIP is the principle that guides dependency direction. Using constructor injection does not automatically mean the design follows DIP if the service still depends on a concrete infrastructure class.

## Trade-offs

Do not create abstractions for every dependency by default. An abstraction is most useful at a meaningful boundary where independent change, substitution or testing justifies it.

## Interview prompts

1. What makes a dependency “high-level” or “low-level”?
2. How does DIP improve unit testing?
3. How are DIP and dependency injection different?

**Strong answer:** make business policy depend on a stable, meaningful contract and keep infrastructure implementations behind that boundary.
