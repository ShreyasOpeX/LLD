# Single Responsibility Principle (SRP)

> A class should have one cohesive responsibility — often phrased as one reason to change.

SRP is about responsibility and cohesion, not counting methods. A class may have many methods if they all support the same responsibility.

## Design smell

An `InvoiceService` calculates totals, persists invoices, renders PDFs and sends email. Changes to tax calculation, database storage, PDF formatting and email delivery all force edits to the same class.

## Refactor direction

Separate responsibilities behind clear boundaries:

- `InvoiceCalculator`: calculates totals and taxes.
- `InvoiceRepository`: persists and retrieves invoices.
- `InvoiceRenderer`: creates a PDF or other representation.
- `InvoiceNotificationService`: coordinates delivery.
- `InvoiceApplicationService`: may orchestrate the use case without owning every implementation detail.

The goal is not to create a class for every line of code. Keep responsibilities cohesive and avoid splitting classes that always change together for the same reason.

## Benefits and trade-offs

**Benefits:** changes are localized, components are easier to test, and domain rules are easier to find.

**Trade-off:** too many tiny classes can make navigation harder. A class may reasonably coordinate a workflow while delegating specialized responsibilities.

## Interview prompts

1. Does “one responsibility” mean one method?
2. What are the independent reasons the invoice example changes?
3. When would extracting another class be unnecessary?

**Strong answer:** identify the different actors or business concerns that drive changes, then separate those concerns where doing so improves cohesion and change isolation.
