# Liskov Substitution Principle (LSP)

> A subtype must be usable wherever its base type is expected without breaking the guarantees callers rely on.

Matching method signatures is not enough. The subtype must preserve the base contract's behavioral expectations.

## Classic design smell

A `Bird` base class exposes `fly()`, and `Penguin extends Bird` but cannot fly. Callers that expect every Bird to fly now fail or need special-case checks.

## Refactor direction

Model the capabilities that are genuinely shared. For example, use a general `Bird` type for bird behavior and a separate `FlyingBird` capability for birds that can fly. Exact type names depend on the domain.

## Contract reasoning

A subtype should not:
- Strengthen preconditions so callers must satisfy more than before.
- Weaken postconditions or guarantees callers depend on.
- Break invariants promised by the base type.
- Introduce surprising behavior that violates the contract.

Example from backend systems: a replacement repository implementation should preserve promised ordering, uniqueness, null-handling and error behavior. If callers rely on ordering, an implementation that returns arbitrary order is not substitutable.

## Trade-off

Do not create deep hierarchies based only on shared names or fields. Prefer small capability contracts when behaviors genuinely differ.

## Interview prompts

1. Why is “Penguin is a Bird” not enough to justify the hierarchy?
2. How can an implementation violate LSP without changing its method signatures?
3. What behavioral guarantees should a repository interface document?

**Strong answer:** define the contract from the caller's perspective and ensure every implementation honors it.
