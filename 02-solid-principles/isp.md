# Interface Segregation Principle (ISP)

> No client should be forced to depend on methods it does not use.

ISP is about designing contracts around client needs instead of making every implementation support a broad, unrelated API.

## Design smell

A `Machine` interface requires `print()`, `scan()` and `fax()`. A basic printer can print but cannot scan or fax, so it must provide unsupported implementations or throw exceptions.

## Refactor direction

Split the broad interface into focused capabilities such as `Printer`, `Scanner` and `FaxMachine`. A multifunction device can implement all the capabilities it actually supports; a basic printer implements only `Printer`.

## Benefits

- Clients depend on smaller, relevant contracts.
- Implementations do not need meaningless methods.
- Changes to unrelated operations affect fewer consumers.

## Trade-offs

Do not split interfaces just to minimize method count. Group methods that belong to one coherent client-facing capability. Too many tiny interfaces can fragment a domain model.

## Backend example

A read-only reporting client may need `findById` and `search`, but should not be forced to depend on destructive administrative operations. A narrower read contract can make the intended capabilities clearer.

## Interview prompts

1. What is wrong with throwing `UnsupportedOperationException` for a required interface method?
2. How does ISP differ from SRP?
3. When is a larger interface still appropriate?

**Strong answer:** identify which clients need which operations, then define cohesive contracts that match those needs.
