---
name: "application-and-repositories"
description: "Use when writing or reviewing Application Services, use case handlers, Repositories, or Ports and Adapters structure around a domain model."
---

# Application Services, Repositories, Ports and Adapters

Keep the domain model free of technology, and keep everything around it thin.

## Dependencies

```text
adapters (HTTP, CLI, messaging, database, vendors)
   -> application (use cases, ports)
        -> domain (Aggregates, Value Objects, events, repository interfaces)
```

Dependencies point inward only. The domain imports no framework, ORM, HTTP or vendor code. Follow the project's own folder names; the direction matters, not the labels.

## Application Services

One method or handler per use case, named after the user's intention: `CapturePayment`.

It does only this:

1. Accept a command made of simple values.
2. Check authorization for the use case.
3. Load **one** Aggregate through its Repository.
4. Call **one** business method on it.
5. Save it with its events, in one transaction.
6. Return little: an identity, a status or nothing.

```text
CapturePaymentHandler.handle(command):
  payment = payments.ofId(command.paymentId) or refuse PaymentNotFound
  payment.capture(Money(command.amount, command.currency), clock.now())
  payments.save(payment)
```

If you see an `if` about business state, a calculation or a status change here, it belongs in the domain. Orchestration conditions, such as "not found", may stay.

Do not return domain objects to the outside. Map to a response.

## Repositories

- One per Aggregate, never one per table and never one for an inner Entity.
- The interface belongs to the domain and speaks its language. The implementation is an adapter.
- It loads and saves the whole Aggregate.
- Keep it small: `ofId`, `save`, sometimes `nextIdentity`, and finders that a use case really needs.
- It does not return ORM entities, query builders or lazy proxies, and it contains no business rule.
- It detects concurrent changes using the Aggregate's version. Decide what the use case does then: retry or tell the user.

**Queries for screens and reports** do not need Aggregates. Read directly into a purpose-built view. This does not require separate databases or a full CQRS setup.

## Ports and Adapters

- A **driving** adapter calls the application: controller, message consumer, scheduled job. It translates and delegates, nothing more.
- A **driven** adapter is called by the application through a port: database, broker, payment provider, clock.
- Name ports by purpose, in domain terms: `FraudChecker`, not `AcmeApiClient`.
- Create a port for something outside the process or not deterministic. Do not put an interface in front of every class.
- Vendor types and errors stop at the adapter. See `context-mapping` for the Anticorruption Layer.

## External calls and transactions

Do not hold a database transaction open during a remote call. Save the intention, call, then record the result as a second step, with an idempotency key so that a retry is safe. Decide what happens when the reply never comes.

## Proportion

For a Supporting or Generic Subdomain with few rules, a simple service over a table can be right. Say so, instead of adding layers.

## Done when

- The domain compiles and its tests run without the framework or a database.
- Each use case reads as load, call, save.
- Each Repository serves one Aggregate, and its implementation has an integration test against the real database type.
- Replacing a vendor would change one adapter.
