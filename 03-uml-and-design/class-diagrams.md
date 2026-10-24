# UML Class Diagrams — Quick Reference

A class diagram describes static structure: classes, their responsibilities, and the relationships between them. Use it to communicate a design, not to replace reasoning about requirements.

## Class compartments

A typical class box can contain:

```text
---------------------------
| Order                    |  Class name
---------------------------
| - id: UUID               |  Attributes / state
| - status: OrderStatus    |
---------------------------
| + addLine(item): void    |  Operations / behavior
| + total(): Money         |
---------------------------
```

### Visibility

| Symbol | Meaning |
|---|---|
| `+` | Public |
| `-` | Private |
| `#` | Protected |
| `~` | Package visibility |

Use only the details needed to explain the design. Do not fill the diagram with every getter and setter.

## Common relationships

| Relationship | UML notation | Meaning |
|---|---|---|
| Association | Solid line | Objects are linked or collaborate |
| Dependency | Dashed arrow | One element temporarily uses another |
| Generalization / inheritance | Solid line with hollow triangle pointing to parent | “Is-a” subtype relationship |
| Aggregation | Hollow diamond at the whole | Weak whole–part relationship |
| Composition | Filled diamond at the whole | Strong whole–part ownership |

See [Object Relationships](../01-oop-fundamentals/object-relationships.md) for detailed lifecycle guidance.

## Multiplicity

| Label | Meaning |
|---|---|
| `1` | Exactly one |
| `0..1` | Optional, zero or one |
| `*` or `0..*` | Zero or more |
| `1..*` | One or more |

Multiplicity describes how many instances may participate in a relationship. For example, one Order may contain one or more OrderLines.

## Example

```mermaid
classDiagram
    class Customer {
        -id: UUID
        -email: String
    }
    class Order {
        -id: UUID
        -status: OrderStatus
        +total()
    }
    class OrderLine {
        -quantity: int
        -unitPrice: Money
        +subtotal()
    }
    Customer "1" --> "0..*" Order : places
    Order "1" *-- "1..*" OrderLine : contains
```

The filled diamond is on the Order end because Order is the whole that owns its OrderLines in this model.

## Sequence and state diagrams

- **Sequence diagram:** shows the order of messages between collaborators for one use case.
- **State diagram:** shows an object's states, events and permitted transitions; useful for orders, payments and vending machines.

## Diagram hygiene

- Show only classes and relationships that help explain a decision.
- Label multiplicity when cardinality matters.
- Do not confuse a dependency arrow with ownership.
- Do not infer composition just because one class has a field of another type.
- Keep the diagram consistent with the written requirements and invariants.
