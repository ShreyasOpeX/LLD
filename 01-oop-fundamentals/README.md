# 01 — OOP Fundamentals

Object-Oriented Programming organizes software around objects that combine state and behavior. In Low-Level Design, OOP is a modeling toolkit for defining responsibilities, protecting invariants and controlling dependencies.

## At a glance

| Pillar | Core question | Benefit |
|---|---|---|
| Encapsulation | Who can change this state, and how? | Protects invariants |
| Abstraction | What contract should a caller depend on? | Hides implementation details |
| Inheritance | Is this genuinely a subtype? | Models a valid is-a relationship |
| Polymorphism | Can implementations vary behind a common type? | Supports extensibility |

## 1. Encapsulation

**Intent:** Protect internal state and control valid state transitions.

A bank account should not expose its balance for arbitrary mutation. Instead, it should provide operations that validate changes and preserve business rules.

**Benefits**
- Prevents invalid state.
- Keeps validation close to the data it protects.
- Reduces coupling to implementation details.

**Design smell:** Private fields paired with unrestricted setters for every field may still allow invalid states. Access modifiers help, but meaningful encapsulation means enforcing invariants.

## 2. Abstraction

**Intent:** Expose a useful contract while hiding implementation details.

A checkout service can depend on a `PaymentProcessor` contract without knowing whether a payment is handled by UPI, a card, or another provider.

**Benefits**
- Callers depend on behavior rather than implementation.
- Implementations can change behind a stable contract.
- Tests can use substitutes or fakes.

**Design smell:** Creating an interface for every class without a meaningful boundary or realistic need for variation adds indirection without much value.

## 3. Inheritance

**Intent:** Model an **is-a** relationship where a subtype can safely stand in for its parent.

Inheritance can share behavior and enable polymorphism, but it couples subclasses to the parent's contract and implementation.

**Consider it when**
- The subtype satisfies the parent's behavioral expectations.
- The hierarchy reflects a stable domain relationship.
- Substitutability remains valid.

**Be cautious when**
- A subclass weakens or changes parent guarantees.
- Inheritance is used only to reuse a few lines of code.
- Parent changes repeatedly break subclasses.

## 4. Polymorphism

**Intent:** Allow callers to work with a common type while concrete implementations provide different behavior.

For example, code can invoke `pay(amount)` through a `PaymentProcessor` reference. The concrete implementation determines how the payment is processed.

**Benefits**
- Reduces conditionals based on concrete types.
- Makes adding implementations easier.
- Supports extensibility when behavior genuinely varies.

**Design smell:** Polymorphism is not automatically better than a conditional. Use it when the varying behavior and abstraction are meaningful.

## Has-a, is-a and uses-a

| Relationship | Meaning | Example | Typical modeling choice |
|---|---|---|---|
| Is-a | A subtype of another type | Car is a Vehicle | Inheritance, if substitutability holds |
| Has-a | One object contains or references another | Order has OrderLines | Association, aggregation or composition depending on semantics |
| Uses-a | One component collaborates with another | OrderService uses Logger | Dependency or association |

A class should not extend another class simply to access one of its methods. Model the domain relationship first.

See [Object Relationships](object-relationships.md) for association, aggregation, composition and their UML notation.

## Connection to Spring Boot

Constructor-injecting a service interface is a common way to apply abstraction and reduce coupling. Dependency injection supplies a concrete implementation; polymorphism allows that implementation to provide the behavior.

Dependency injection is a mechanism for supplying dependencies, not one of the four OOP pillars.

## Common interview pitfalls

- Treating encapsulation as merely adding `private` modifiers.
- Confusing abstraction with encapsulation.
- Using inheritance solely for code reuse.
- Designing an interface without a clear contract or reason for variation.
- Assuming every relationship between objects is composition.

## Self-check

1. Why can private fields with unrestricted setters still permit invalid states?
2. What makes an interface useful instead of ceremonial?
3. How can inheritance violate substitutability?
4. When can polymorphism simplify code?
5. Why is a service that uses a logger not a subtype of the logger?

Try answering these aloud before moving on to SOLID.
