# OOP Fundamentals

Object-Oriented Programming (OOP) organizes software around objects that combine state and behavior. In LLD, OOP is a modeling toolkit: it helps represent domain concepts, define responsibilities, and control dependencies.

## 1. Encapsulation

**Idea:** Protect an object's state and control how it changes.

A class should enforce its own invariants rather than allowing arbitrary external mutation. For example, a bank account should reject invalid deposits instead of exposing a publicly mutable balance.

**Why it matters**
- Prevents invalid state.
- Centralizes validation and business rules.
- Reduces coupling to implementation details.

**Common mistake:** Making fields private but then exposing unrestricted setters for every field. Access modifiers help, but meaningful encapsulation comes from controlling valid state transitions.

## 2. Abstraction

**Idea:** Expose a useful contract while hiding implementation details.

A checkout service can depend on a `PaymentProcessor` interface without needing to know whether payment is processed through UPI, a card, or another provider.

**Why it matters**
- Callers depend on what a component promises, not its internal mechanism.
- Implementations can change behind a stable contract.
- Components become easier to test with substitutes or fakes.

**Common mistake:** Creating interfaces for every class without a real need for substitution or a meaningful boundary.

## 3. Inheritance

**Idea:** Model an **is-a** relationship in which a subtype can be used where its parent type is expected.

Inheritance can reuse behavior and enable polymorphism, but it also couples subclasses to the parent contract and implementation.

**Use it when**
- The subtype genuinely satisfies the parent type's behavioral contract.
- The hierarchy represents a stable domain relationship.
- Substitutability remains valid.

**Be careful when**
- A subclass overrides methods in ways that violate parent expectations.
- Inheritance is used only to share a few lines of code.
- Changes to the parent repeatedly break subclasses.

## 4. Polymorphism

**Idea:** Code can work with a common type while different implementations provide different behavior.

For example, a caller can invoke `pay(amount)` on a `PaymentProcessor`; the concrete processor determines how the operation is carried out.

**Why it matters**
- Reduces conditional logic based on concrete types.
- Makes it easier to add implementations.
- Supports extensible designs when behavior varies.

**Common mistake:** Assuming polymorphism automatically makes a design good. The abstraction must represent a real, stable contract.

## Quick comparison

| Pillar | Main question | Design benefit |
|---|---|---|
| Encapsulation | Who can change this state, and how? | Protects invariants |
| Abstraction | What contract should callers depend on? | Hides implementation details |
| Inheritance | Is this type genuinely a subtype? | Reuse and subtype polymorphism |
| Polymorphism | Can different implementations satisfy the same contract? | Extensibility |

## Has-a vs. is-a

- **Is-a:** A Car is a Vehicle — potentially inheritance, if the behavioral contract holds.
- **Has-a:** An Order has OrderLines — typically an object reference or collection; often composition when the order owns the line-item lifecycle.
- **Uses-a:** An OrderService uses a Logger — usually a dependency, not an inheritance relationship.

A class should not extend another class merely because it needs one of its methods. Model the domain relationship first.

## Spring Boot connection

Constructor-injecting a service interface is a common use of abstraction and dependency inversion. The injected implementation provides the concrete behavior, while the consuming service can remain independent of that implementation.

Dependency injection is a way to supply dependencies; it is not itself one of the four OOP pillars.

## Self-check

1. Why is a private field with unrestricted public setters not necessarily well-encapsulated?
2. What makes an interface useful instead of ceremonial?
3. When can inheritance violate substitutability?
4. How does polymorphism reduce conditionals?
5. Why is a service that uses a logger not necessarily a subtype of the logger?

See [Object Relationships](object-relationships.md) for association, aggregation, and composition.
