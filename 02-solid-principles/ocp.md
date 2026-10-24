# Open/Closed Principle (OCP)

> Software entities should be open for extension but closed for modification with respect to likely changes.

The intent is to avoid repeatedly editing stable, well-tested code whenever a new variation appears. It does **not** mean existing code can never be changed.

## Design smell

A shipping service contains a growing `if/else` chain for standard, express, international and future shipping methods. Every new method requires changing the same decision logic.

## Refactor direction: Strategy

Define a contract such as `ShippingCostStrategy`, then provide implementations for each shipping policy. The application uses the selected strategy through the contract.

```mermaid
classDiagram
    class ShippingCostStrategy {
        <<interface>>
        +calculate(order)
    }
    class StandardShipping
    class ExpressShipping
    class InternationalShipping
    class ShippingService
    ShippingService --> ShippingCostStrategy
    StandardShipping ..|> ShippingCostStrategy
    ExpressShipping ..|> ShippingCostStrategy
    InternationalShipping ..|> ShippingCostStrategy
```

A factory or configuration may select the appropriate strategy. Do not hide a large conditional inside a factory and claim the whole design is automatically open for extension.

## When it helps

- The variation is expected and has a clear contract.
- New variants should be independently testable.
- The existing decision logic is becoming fragile.

## Trade-offs

Each abstraction adds types and indirection. If there are only two stable cases and no realistic expectation of growth, a straightforward conditional may be clearer.

## Interview prompts

1. What is the extension point in your design?
2. What changes when a new strategy is added?
3. Which parts still need modification, such as registration or configuration?

**Strong answer:** identify the axis of change, isolate it behind a stable contract, and acknowledge that some wiring or selection code may still need updating.
