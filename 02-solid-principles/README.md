# 02 — SOLID Principles

SOLID is a set of design principles that help object-oriented systems remain understandable, testable and adaptable to change. They are guidelines, not laws: the goal is to reduce change risk without adding unnecessary abstractions.

## Principle index

| Principle | Core idea | Detailed notes |
|---|---|---|
| **S — Single Responsibility (SRP)** | One cohesive reason to change | [srp.md](srp.md) |
| **O — Open/Closed (OCP)** | Extend behavior without repeatedly modifying stable code | [ocp.md](ocp.md) |
| **L — Liskov Substitution (LSP)** | Subtypes preserve the expectations of their base contract | [lsp.md](lsp.md) |
| **I — Interface Segregation (ISP)** | Clients should not depend on methods they do not use | [isp.md](isp.md) |
| **D — Dependency Inversion (DIP)** | High-level policy depends on abstractions, not concrete details | [dip.md](dip.md) |

## At a glance

| Smell | Likely principle | First response |
|---|---|---|
| One class handles unrelated reasons for change | SRP | Split cohesive responsibilities |
| A new variant requires editing a central conditional repeatedly | OCP | Isolate genuine variation behind a stable contract |
| A subtype breaks promises callers rely on | LSP | Fix the contract or the hierarchy |
| A client must implement irrelevant operations | ISP | Split the broad interface into focused contracts |
| Business policy constructs concrete infrastructure directly | DIP | Make policy depend on an appropriate abstraction |

## Common over-application mistakes

- SRP does not mean one method per class.
- OCP does not mean code must never change.
- LSP is about behavior, not just matching method signatures.
- ISP does not mean every interface must have one method.
- DIP does not mean every class needs an interface.
- Dependency injection is a mechanism; DIP is a design principle. They are related but not interchangeable.

## How to study each principle

Read the detailed note, identify the design smell, explain the refactor, and state the trade-off. Interviewers care more about reasoning than reciting an acronym.

For fast revision, use [the Day 1 checklist](../06-interview-revision/day-1-checklist.md).
