# 01 — OOP Fundamentals

Object-Oriented Programming organizes software around objects that combine state and behavior. In Low-Level Design, OOP is a modeling toolkit for defining responsibilities, protecting invariants and controlling dependencies.

## Topic index

- [OOP pillars — detailed notes](oop-pillars.md) — encapsulation, abstraction, inheritance and polymorphism.
- [Object relationships](object-relationships.md) — association, aggregation, composition, UML notation and lifecycle semantics.

## At a glance

| Pillar | Core question | Benefit |
|---|---|---|
| Encapsulation | Who can change this state, and how? | Protects invariants |
| Abstraction | What contract should a caller depend on? | Hides implementation details |
| Inheritance | Is this genuinely a subtype? | Models a valid is-a relationship |
| Polymorphism | Can implementations vary behind a common type? | Supports extensibility |

## Has-a, is-a and uses-a

| Relationship | Meaning | Example | Typical modeling choice |
|---|---|---|---|
| Is-a | A subtype of another type | Car is a Vehicle | Inheritance, if substitutability holds |
| Has-a | One object contains or references another | Order has OrderLines | Association, aggregation or composition depending on semantics |
| Uses-a | One component collaborates with another | OrderService uses Logger | Dependency or association |

A class should not extend another class simply to access one of its methods. Model the domain relationship first.

## Connection to Spring Boot

Constructor-injecting a service interface is a common way to apply abstraction and reduce coupling. Dependency injection supplies a concrete implementation; polymorphism allows that implementation to provide the behavior. Dependency injection is a mechanism, not one of the four OOP pillars.

## Common interview pitfalls

- Treating encapsulation as merely adding `private` modifiers.
- Confusing abstraction with encapsulation.
- Using inheritance solely for code reuse.
- Designing interfaces without a clear contract or reason for variation.
- Assuming every relationship between objects is composition.

## Self-check

1. Why can private fields with unrestricted setters still permit invalid states?
2. What makes an interface useful instead of ceremonial?
3. How can inheritance violate substitutability?
4. When can polymorphism simplify code?
5. Why is a service that uses a logger not a subtype of the logger?
