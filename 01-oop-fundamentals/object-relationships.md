# Object Relationships: Association, Aggregation, and Composition

These relationships help describe how objects connect and, especially for whole-part models, whether one object's lifecycle depends on another's.

> **Important:** A Java field or reference alone does not determine the UML relationship. The intended domain semantics, ownership, identity, and lifecycle matter.

## 1. Association — knows about / interacts with

Association is the general relationship between objects. One object may know about, reference, communicate with, or collaborate with another.

**Example:** Doctor and Patient.

- A doctor can exist without a particular patient.
- A patient can exist without a particular doctor.
- Neither object necessarily owns the other.

Other examples include a controller calling a service or an order referencing a customer.

**Use association when:** The model needs to show a relationship or collaboration, without asserting whole-part ownership.

## 2. Aggregation — weak whole-part relationship

Aggregation models a whole that groups parts whose lifecycles remain independent.

**Example:** University and Professor.

- A university has professors.
- A professor can exist independently of a particular university.
- A professor may leave one university and join another.

Aggregation is a weak ownership concept. In practical UML, its exact semantics are often used inconsistently, so don't infer it merely from a collection field.

**Use aggregation when:** The whole-part relationship is meaningful, but the part is independently managed and can outlive or move away from the whole.

## 3. Composition — strong whole-part relationship

Composition models a whole that owns its parts, with a strong lifecycle dependency. A part belongs to one composite at a time in the model.

**Example:** Order and OrderLine.

- An order owns its line items.
- An order line is meaningful as a line item of its order.
- Deleting an order commonly means deleting its line items as well.

The key idea is not simply that two objects are created together. It is the domain's ownership and lifecycle rule.

**Use composition when:** The part is owned by a specific whole and should not have an independent lifecycle in the domain model.

## Comparison table

| Property | Association | Aggregation | Composition |
|---|---|---|---|
| Meaning | General relationship | Weak whole-part | Strong whole-part |
| Ownership implied | No | Weak / shared grouping | Strong ownership |
| Part's lifecycle independent? | Usually yes; no lifecycle claim | Yes | Generally dependent on the whole |
| UML notation | Solid line | Hollow diamond at whole | Filled diamond at whole |
| Example | Doctor–Patient | University–Professor | Order–OrderLine |

The diamond is placed at the **whole/owner** end.

## Mermaid relationship sketch

The following is a conceptual sketch. It is not intended to prescribe a specific Java implementation.

```mermaid
classDiagram
    Doctor -- Patient : association
    University o-- Professor : aggregation
    Order *-- OrderLine : composition
```

- `--` shows association.
- `o--` shows aggregation (hollow diamond at the University end).
- `*--` shows composition (filled diamond at the Order end).

## Worked examples

### Playlist and Song

A playlist contains references to songs in a music library. Deleting a playlist should not delete the songs from the library.

Aggregation can express this weak whole-part model. Association is also valid when the diagram only needs to show that the playlist references songs.

### Invoice and InvoiceLine

An invoice line belongs to a particular invoice and normally has no independent business lifecycle. Composition is a natural model.

### PaymentService and NotificationService

A payment service calls a notification service after a successful payment. That establishes a dependency or collaboration; it does **not** automatically establish composition. One service does not necessarily own the other's lifecycle.

## Trade-offs and common mistakes

1. **Do not infer composition from a field.** A reference proves a link, not ownership.
2. **Do not treat aggregation as mandatory Java syntax.** Both association and aggregation can be represented by references; the distinction is semantic.
3. **Do not confuse object lifecycle with database cascade behavior.** ORM cascade settings and foreign-key rules implement persistence behavior, but they do not alone define the domain model.
4. **Do not over-model every link.** Use the simplest relationship that communicates the design accurately.
5. **State assumptions in interviews.** If deletion, sharing, or transfer behavior is unclear, ask the interviewer.

## Interview decision checklist

For two concepts A and B, ask:

1. Does A merely know about or collaborate with B? Start with association.
2. Is B a meaningful part of A, while remaining independently managed? Consider aggregation.
3. Does A own B, with B's lifecycle tied to A? Consider composition.
4. Can B be shared, transferred, or survive deletion of A? Use those domain rules to validate the choice.
5. Are the requirements ambiguous? State your assumption and explain the alternative.

## Practice questions

1. A playlist contains songs that remain in the library after the playlist is deleted. What relationship best expresses the intended whole-part model?
2. An invoice owns line items that should be removed with the invoice. Which relationship fits?
3. A payment service invokes a notification service. Why is that not automatically composition?
4. Can two classes be associated in Java without representing aggregation?
5. How might ORM cascade rules differ from the domain's intended lifecycle semantics?

## Short answers

1. Aggregation is a reasonable whole-part model; association is sufficient if only the reference matters.
2. Composition.
3. Calling another service indicates collaboration or dependency, not lifecycle ownership.
4. Yes. A reference or method call can represent association without whole-part ownership.
5. Persistence cascade rules govern database operations; composition describes domain ownership and lifecycle semantics.
