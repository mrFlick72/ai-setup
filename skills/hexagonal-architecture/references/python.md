# Python with FastAPI

Several domains:

```
src/app/
  main.py
  container.py                              # ApplicationContainer, composes the domain containers
  revenue/
    container.py                            # wiring for this domain
    domain/revenue.py                       # dataclasses, id provider port
    domain/repository.py                    # port
    domain/service.py                       # SaveRevenue, FindRevenue: one class per use case
    adapter/dynamodb/dynamo_db_repository.py
    api/end_point.py
    api/representation.py                   # pydantic models
    api/converter.py
  user/
    domain/user_name_resolver.py            # UserNameResolver port
    adapter/thread/local_thread_user_name_resolver.py
tests/revenue/{domain,adapter,api}/         # mirrors src
```

One domain: the same files without the domain folder, so `src/app/domain/`, `src/app/adapter/dynamodb/`, `src/app/api/` and a single `src/app/container.py`.

- Domain models are dataclasses, with their errors in the same module. Pydantic stays in `api`.
- A port is a base class that its adapters extend. A use case is a class that receives its ports in `__init__`.
- A use case that needs the current user receives a `UserNameResolver` if the project has one. Otherwise it takes the user name as a parameter. Middleware in the application's infrastructure sets the resolver's value for each request.
- Wiring uses `dependency_injector` containers, with `Singleton` providers. Environment variables are read there and nowhere else.
- Endpoints receive use cases through `Depends(Provide[...])`.
