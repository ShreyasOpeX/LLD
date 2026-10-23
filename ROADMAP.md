# Five-Day LLD Learning Roadmap

## Goal

Build a strong Low-Level Design foundation and practice common SDE-1 interview problems through focused, hands-on work. Five days is an intensive starting point, not a claim of complete mastery.

**Primary language:** Java  
**Daily commitment:** Approximately 3–4 focused hours  
**Learning style:** Reasoning, diagrams, and trade-offs first; implementation independently; review afterward.

## Day 1 — OOP, relationships and SOLID

**Topics**
- Encapsulation, abstraction, inheritance and polymorphism
- Association, aggregation and composition
- Composition vs. inheritance
- SOLID principles and common design violations
- UML class-diagram fundamentals

**Practice**
- Identify the relationship between objects in short scenarios.
- Diagnose a design that violates a SOLID principle.
- Sketch a Parking Lot model before writing code.

**Deliverable:** Explain core OOP decisions and recognize common design smells.

## Day 2 — Design patterns

**Topics**
- Creational: Factory, Builder
- Structural: Decorator and other relevant structural patterns
- Behavioral: Strategy, Observer, State, Chain of Responsibility
- Pattern intent, alternatives, trade-offs and overuse

**Practice**
- Map backend scenarios to candidate patterns.
- Explain why a simpler design might be better than a pattern.

**Deliverable:** Choose and justify a pattern based on the problem it solves.

## Day 3 — First complete design: Parking Lot

**Workflow**
1. Clarify functional requirements and assumptions.
2. Identify domain entities and value objects.
3. Assign responsibilities and define interfaces where useful.
4. Model object relationships and draw a class diagram.
5. Implement in Java.
6. Test core flows, invalid inputs and edge cases.
7. Review extensibility and trade-offs.

**Deliverable:** A working design with clear responsibilities and explainable decisions.

## Day 4 — Interview problem practice

**Candidate problems**
- Vending Machine
- Elevator System
- Splitwise

**Focus**
- State transitions and invariants
- Collaborating classes and service boundaries
- Edge cases, testability and failure behavior
- Avoiding unnecessary abstractions

**Deliverable:** Independently design one problem with minimal hints.

## Day 5 — Mock interview and revision

**Workflow**
- Solve an unfamiliar problem under a time limit.
- Clarify requirements and state assumptions.
- Model entities, relationships and responsibilities.
- Draw the class diagram before implementation.
- Discuss alternatives, trade-offs and edge cases.
- Review common interview questions and design mistakes.

**Deliverable:** Complete a design with minimal hints and communicate the reasoning clearly.

## Suggested daily schedule

| Activity | Time |
|---|---:|
| Learn the concepts | 45 minutes |
| Analyze worked examples | 45 minutes |
| Design or code independently | 90 minutes |
| Revision and interview questions | 30 minutes |
| **Total** | **3.5 hours** |

## Practice rules

- Attempt a design before reading a solution.
- Ask for hints and design reviews rather than complete code.
- State assumptions when requirements are ambiguous.
- Prefer simple, cohesive designs over speculative extensibility.
- Add tests for important invariants and edge cases.
- Record why a design changed, not just what changed.

## Definition of progress

A topic is not complete merely because its definition is memorized. You should be able to explain its purpose, recognize when it applies, identify its trade-offs, and use it in a small design.
