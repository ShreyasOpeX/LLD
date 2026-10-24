# OOP Pillars — Interview Notes

Object-oriented programming models a system as objects with state, behavior and defined responsibilities. In LLD, the pillars help decide what an object exposes, how behavior varies and when inheritance is valid.

## 1. Encapsulation

**Intent:** Keep state and the rules that protect it together. Expose meaningful operations rather than allowing arbitrary mutation.

Example: a `BankAccount` should not let callers set its balance to any value. Operations such as `deposit(amount)` and `withdraw(amount)` can validate amounts and preserve the balance invariant.

```text
Caller -> withdraw(amount) -> validate rules -> update balance
                         \\-> reject invalid operation
```

**Benefits**
- Protects invariants and prevents invalid states.
- Localizes validation and state transitions.
- Reduces coupling to internal representation.

**Pitfall:** `private` fields plus unrestricted setters are not necessarily good encapsulation. The class must control valid transitions.

## 2. Abstraction

**Intent:** Expose the contract callers need while hiding implementation details.

Example: `CheckoutService` depends on a `PaymentProcessor` contract. It does not need to know whether the implementation processes UPI, a card or another provider.

```mermaid
classDiagram
    class CheckoutService
    class PaymentProcessor {
        <<interface>>
        +pay(amount)
    }
    class UpiProcessor
    class CardProcessor
    CheckoutService --> PaymentProcessor
    UpiProcessor ..|> PaymentProcessor
    CardProcessor ..|> PaymentProcessor
```

**Benefits:** implementation can change behind a stable contract; callers and tests need less concrete knowledge.

**Pitfall:** an interface for every class, without a useful boundary or real variation, adds indirection without value.

## 3. Inheritance

**Intent:** Model a genuine **is-a** relationship. A subtype should be usable wherever the parent type is expected without breaking the parent's behavioral promises.

Example: `Car extends Vehicle` can be valid if every Car preserves the expected Vehicle contract.

Prefer composition when the goal is only to reuse behavior. Inheritance tightly couples a child to its parent's contract and implementation.

**Warning signs**
- A subclass throws “unsupported operation” for a normal parent operation.
- Parent changes repeatedly break subclasses.
- The hierarchy reflects code reuse rather than the domain.

## 4. Polymorphism

**Intent:** Let callers use a common contract while concrete implementations supply different behavior.

For example, `processor.pay(amount)` can invoke UPI or card behavior depending on the runtime implementation.

**Benefits**
- Reduces conditionals that branch on concrete types.
- Allows new implementations where the contract remains stable.
- Makes behavior easier to substitute in tests.

**Pitfall:** polymorphism is not automatically better than a small conditional. Use it when the variation and abstraction are meaningful.

## Compare the four pillars

| Pillar | Main question | Example |
|---|---|---|
| Encapsulation | Who can change state, and under what rules? | Account validates withdrawals |
| Abstraction | What contract does the caller need? | PaymentProcessor |
| Inheritance | Is this a valid subtype? | Car is a Vehicle |
| Polymorphism | Can implementations vary behind a contract? | UPI/Card processor |

## Related relationship vocabulary

- **Is-a:** a valid subtype relationship; inheritance may represent it.
- **Has-a:** an object contains or references another; the lifecycle semantics determine association, aggregation or composition.
- **Uses-a:** one component collaborates with another; often represented as a dependency.

## SDE-1 vs SDE-2 lens

- **SDE-1:** define each pillar, recognize a violation and propose a simple fix.
- **SDE-2:** discuss invariants, behavioral contracts, dependency boundaries, the cost of extra abstractions and when a simpler design is preferable.

## Quick self-check

1. Why are private fields alone insufficient to guarantee encapsulation?
2. What makes an interface useful rather than ceremonial?
3. What is the behavioral requirement for a valid subtype?
4. How does polymorphism reduce coupling?
5. Why should inheritance not be used merely to reuse a few methods?
