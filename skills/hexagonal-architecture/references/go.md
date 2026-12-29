# Go

Use top-level `domain/`, `adapter/`, `api/` and `config/` packages (plus `web/` if the service serves pages), with `main.go` at the module root. Do not use `internal/` or `cmd/api/` for them. `cmd/<name>/` is for extra executables, such as a purge job.

```
domain/loan/
  model.go            # Loan, LoanId, errors
  repository.go       # LoanRepository port
  actions.go          # CreateLoan, ReturnLoan: one struct per use case
  action_facade.go    # LoanActions interface + LoanActionsFacade
  events.go           # LoanCreated, LoanEventPublisher port
domain/book/          # model.go, repository.go: BookRepository port
adapter/loan/dynamodb/dynamo_db_loan_repository.go
adapter/loan/kafka/kafka_loan_event_publisher.go
adapter/book/rest/rest_book_repository.go
adapter/book/rest/cached_rest_book_repository.go
api/loan/             # endpoint.go, representation.go, converter.go
config/configurations.go
main.go
```

With a single feature, drop the feature folder: `domain/`, `adapter/dynamodb/`, `api/`.

A use case is a struct whose ports are fields, with an `Execute` method taking `context.Context` first:

```go
type CreateLoan struct {
	Repository     LoanRepository
	EventPublisher LoanEventPublisher
}

func (action *CreateLoan) Execute(ctx context.Context, userName UserName, bookId BookId) (*Loan, error) {
	// rules, then ports
}
```

When a feature has several use cases, the endpoints depend on one `<Feature>Actions` interface. `<Feature>ActionsFacade` implements it and only delegates to the use case structs. This keeps one test double per feature in the endpoint tests. With a single use case, skip the facade: the endpoints depend on a one-method interface. Pass a port as a separate argument when an endpoint calls it directly.

`config` has one constructor function per wired object: `NewLoanRepository()`, `NewLoanActionsFacade()`. Shared clients, such as the AWS configuration or a Kafka client, are created there too. `main.go` calls them, registers endpoints with `Register<Feature>Endpoints(engine, facade)` and starts the server.

When the api and domain packages share a name, alias the import: `domainloan ".../domain/loan"`.
