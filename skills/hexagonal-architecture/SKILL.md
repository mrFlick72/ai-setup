---
name: hexagonal-architecture
description: Use when creating, extending or reviewing a backend service that follows hexagonal architecture (ports and adapters), or when deciding where a use case, port, repository, endpoint, cache, event publisher or wiring code belongs, in Go, Kotlin, Python or another backend language.
---

# Hexagonal architecture

This is one specific house style. Where it differs from the usual ports-and-adapters layout, follow this one.

If the project already has a consistent layout, keep that layout and apply the rules below inside it.

## 1. Choose the layout by scope

Count the domains: areas with their own model and language that could be understood separately (accounts, keys, invoices). Several features of one area, such as expenses and revenues in a budget service, are still one domain.

**One domain: split by layer.**

```
domain/                  # with several features: domain/<feature>/
adapter/<technology>/    # with several features: adapter/<feature>/<technology>/
api/                     # endpoints called by programs
web/                     # endpoints that serve web pages
config/                  # wiring
```

**Several domains: split by domain, each with its own inner hexagon.**

```
account/
  domain/
  adapter/<technology>/
  api/
  web/
  <wiring for account>
keys/
  domain/
  adapter/<technology>/
  api/
  <wiring for keys>
```

A domain may import another domain's `domain` package, never its `adapter`, `api` or `web`.

Create `api` and `web` only when the application has endpoints of that kind.

Then read the reference for the language, for names and wiring:
[Go](references/go.md), [Kotlin](references/kotlin.md), [Python](references/python.md). For any other language, apply this file with that language's naming conventions.

## 2. Put each thing in its place

| Thing | Place |
|---|---|
| Model, value objects, domain errors, domain events | `domain` |
| Use case | `domain`, one type per use case, named with a verb: `CreateLoan`, `CancelInvoice` |
| Port (repository, publisher, id provider, external service) | `domain`, next to the model it serves, named for its role: `LoanRepository` |
| Implementation of a port | `adapter/<technology>`, named technology first: `DynamoDbLoanRepository` in `adapter/dynamodb` |
| Cache | A decorator that implements the same port and wraps the real adapter |
| Adapter combining several technologies | Directly in `adapter`, delegating to one adapter per technology |
| Endpoint called by programs, including a single-page app: REST, GraphQL | `api`, beside `domain` and `adapter`, not inside `adapter` |
| Endpoint that serves web pages to a browser, such as a Spring MVC `@Controller` returning a view | `web`, beside `domain` and `adapter`, not inside `adapter` |
| Request and response types | With the endpoint, called representations, with converters to and from the domain model |
| Scheduled job or message listener | The trigger is in `adapter/<technology>`; the work it starts is a use case |
| Object creation, configuration values, choice of adapter | Wiring |

## 3. Keep the rules

- **Dependencies point inward.** `adapter`, `api` and `web` import `domain`. `domain` imports none of them. Only wiring knows every side.
- **The domain has no web, database, messaging or vendor types.** The standard library and the project's own logging library are allowed.
  - **Accepted exception for Spring Boot applications, in Java or Kotlin:** classes in `domain` may use `@Transactional`, `@Service`, `@Repository`, `@Component` and `@ConfigurationProperties`. They are metadata: the class still works, and is still unit tested, without Spring. The list is closed: every other Spring type stays out of the domain. The annotations do not move anything either: the implementation of a port still belongs in `adapter/<technology>`, also when it is a `@Repository`.
- **The current user enters the domain as a parameter or through a port** such as `UserNameResolver`. The domain never reads it from a request, a session, a token or a security framework.
- **Business rules live in the domain**, so every entry point gets them. An ownership check belongs in the use case; a database condition can back it up against races but does not replace it.
- **Endpoints translate.** They parse input, call the domain, and map results and domain errors to HTTP.
- **A use case exists when there is something to decide.** With a rule, an ownership check, an event or several ports to coordinate, the endpoint calls a use case. For plain reads or CRUD with none of these, the endpoint calls the port directly. Listing the current user's own records is a plain read; checking who owns a record before changing it is an ownership check.
- **A failed event publish does not fail the use case.** Save first, then publish. If publishing fails, the use case logs the error with the id of the saved record and returns success. It does not roll back the save or return the error to the endpoint.

## 4. Test by layer

- `domain`: unit tests with test doubles for the ports, no framework.
- `adapter`: tests against the real technology, for example in a container.
- `api` and `web`: request and response tests with the domain replaced by test doubles.

## Existing code that breaks a rule

Write new code by the rules, even next to code that breaks them. If the usual file already imports a framework into the domain, beyond the exception above, put the new use case in its own module. Report the violation you found and leave that code unchanged unless asked to fix it.
