### Scope - what does it give us?

Almost every project uses singletons - for API clients, database helpers, analytics managers etc. But since we don’t care about instantiation (because of Dependency Injection framework), we shouldn’t think about how to get these objects in our code. Instead of it `@Inject` annotation should provide us desirable instances.

In Dagger 2 scopes mechanism cares about keeping single instance of class as long as its scope exists. In practice it means that instances scoped in `@ApplicationScope` lives as long as Application object. `@ActivityScope` keeps references as long as Activity exists (for example we can share single instance of any class between all fragments hosted in this Activity).
In short - scopes give us “local singletons” which live as long as scope itself.

Just to be clear - there are no `@ActivityScope` or/and `@ApplicationScope` annotations provided by default in Dagger 2. It’s just most common usage of custom scopes. Only `@Singleton` scope is available by default (provided by Java itself).