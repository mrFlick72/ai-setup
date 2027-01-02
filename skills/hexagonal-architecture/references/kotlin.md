# Kotlin with Spring

```
account/
  AccountConfig.kt                          # wiring for this domain
  domain/Account.kt
  domain/AccountRepository.kt               # port: interface
  domain/SaveAccount.kt                     # use case
  domain/signup/                            # subpackage for a larger flow
  adapter/jdbc/JdbcAccountRepository.kt
  adapter/CachedAccountRepository.kt        # decorator
  api/AccountEndPoint.kt                    # REST
  web/SignUpController.kt                   # server-rendered pages
keys/
  KeyConfig.kt
  domain/KeyGenerator.kt
  adapter/kms/KmsKeyGenerator.kt
  adapter/java/JavaSecurityKeyGenerator.kt
```

- `api` holds `@RestController` classes and GraphQL endpoints, named `<Name>EndPoint`. `web` holds MVC `@Controller` classes that serve pages, named `<Name>Controller`.
- Each domain has its own `@Configuration(proxyBeanMethods = false)` class in the root of its package, with `@Bean` functions for its use cases and adapters. The shared `config` package is only for cross-cutting setup such as security.
- Use cases are plain classes with constructor parameters and an `execute` function. By default `@Bean` functions create them. The Spring annotations listed as an accepted exception in [SKILL.md](../SKILL.md) are allowed on domain classes; a class found by component scanning is not declared as a `@Bean` too.
- The endpoint takes `Authentication` or the JWT, extracts the user name, and passes that value to the use case.
- Write a decorator with delegation, overriding only what it changes:

```kotlin
class CachedAccountRepository(
    private val cache: AccountCache,
    private val delegate: AccountRepository
) : AccountRepository by delegate {
    override fun accountFor(username: String): Account? =
        cache.get(username) ?: delegate.accountFor(username)?.also { cache.put(username, it) }

    override fun save(account: Account) {
        delegate.save(account)
        cache.evict(account.email)
    }
}
```

- The cache interface a decorator uses is an adapter detail: keep it in `adapter`, with its implementation in `adapter/redis`. It is not a domain port.
- Choose between adapters of one port in the wiring, with a profile or a property.
- Throw specific domain exceptions, and map them to HTTP with `@ExceptionHandler` in the endpoint.
