# Object Relationships: Association, Aggregation and Composition

These relationships describe how objects connect. The key distinction is not syntax; it is the meaning of the relationship in the domain, especially ownership and lifecycle.

> **Important:** A Java field, constructor parameter or collection does not by itself determine the UML relationship. Model the domain semantics first.

## Quick comparison

| Relationship | Meaning | Ownership | Can the part exist independently? | UML notation |
|---|---|---|---|---|
| Association | General link or collaboration | Not implied | Usually yes; lifecycle is unspecified | Solid line |
| Aggregation | Weak whole–part relationship | Weak grouping | Yes | Hollow diamond at the whole |
| Composition | Strong whole–part relationship | Strong ownership | Generally not independently in the model | Filled diamond at the whole |

## 1. Association — knows about or interacts with

Association is the general relationship between objects. One object may reference, communicate with or collaborate with another.

**Example: Doctor and Patient**
- A doctor can exist without a particular patient.
- A patient can exist without a particular doctor.
- Neither necessarily owns the other.

Other examples include a controller calling a service or an order referencing a customer.

**Use association when:** You need to show a relationship or collaboration without making a whole–part ownership claim.

## 2. Aggregation — weak whole–part relationship

Aggregation models a whole that groups parts whose lifecycles remain independent.

**Example: University and Professor**
- A university has professors.
- A professor can exist independently of a particular university.
- A professor may leave one university and join another.

Aggregation is a weak ownership concept. In practice, UML authors do not always use it consistently, so do not infer it just because a class contains a collection.

**Use aggregation when:** The whole–part grouping is meaningful, but the part is independently managed and can outlive or move away from the whole.

## 3. Composition — strong whole–part relationship

Composition models a whole that owns its parts, with a strong lifecycle dependency. In the model, a part belongs to one composite at a time.

**Example: Order and OrderLine**
- An order owns its line items.
- A line item is meaningful as a line belonging to its order.
- Deleting the order commonly means deleting its line items as well.

The defining idea is the domain's ownership and lifecycle rule, not merely that two objects are created together.

**Use composition when:** A part belongs to a specific whole and should not have an independent lifecycle in the domain model.

## UML sketch

```mermaid
classDiagram
    Doctor -- Patient : association
    University o-- Professor : aggregation
    Order *-- OrderLine : composition
```

- `--` shows association.
- `o--` shows aggregation; the hollow diamond is at the University end.
- `*--` shows composition; the filled diamond is at the Order end.

## Worked scenarios

### Playlist and Song

A playlist references songs from a music library. Deleting the playlist should not delete the songs from the library.

Aggregation is a reasonable whole–part model. Association is also sufficient if the diagram only needs to show that the playlist references songs.

### Invoice and InvoiceLine

An invoice line belongs to a particular invoice and normally has no independent business lifecycle. Composition is a natural model.

### PaymentService and NotificationService

A payment service calls a notification service after a successful payment. That indicates collaboration or dependency; it does **not** automatically imply composition. One service does not necessarily own the other's lifecycle.

## Design trade-offs and pitfalls

1. **A reference is not proof of composition.** A field shows a link, not ownership.
2. **Aggregation is semantic, not a special Java construct.** Association and aggregation can both be implemented with references.
3. **Domain lifecycle is not identical to database cascade behavior.** ORM cascade settings and foreign-key rules implement persistence behavior; they do not alone define the domain model.
4. **Avoid over-modeling.** Use the simplest relationship that communicates the design accurately.
5. **State assumptions in interviews.** If deletion, sharing or transfer behavior is unclear, ask or explicitly state an assumption.

## Interview decision checklist

For objects A and B, ask:

1. Does A merely know about or collaborate with B? Start with association.
2. Is B a meaningful part of A, while independently managed? Consider aggregation.
3. Does A own B, with B's lifecycle tied to A? Consider composition.
4. Can B be shared, transferred or survive deletion of A? Use those rules to validate your choice.
5. Are requirements ambiguous? State the assumption and explain the alternative.

## Practice questions

1. A playlist contains songs that remain in the library after the playlist is deleted. What relationship best expresses the whole–part model?
2. An invoice owns line items that should be removed with it. Which relationship fits?
3. A payment service invokes a notification service. Why is that not automatically composition?
4. Can two classes be associated in Java without representing aggregation?
5. How might ORM cascade rules differ from the domain's intended lifecycle semantics?

<details>
<summary>Short answers</summary>

1. Aggregation is a reasonable whole–part model; association is enough if only the reference matters.
2. Composition.
3. A method call indicates collaboration or dependency, not lifecycle ownership.
4. Yes. A reference or method call can represent association without whole–part ownership.
5. Persistence cascade rules govern database operations; composition describes domain ownership and lifecycle semantics.

</details>
