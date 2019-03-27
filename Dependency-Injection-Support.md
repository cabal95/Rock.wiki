# What is dependency injection?

Basically, it's a method of [IoC](https://en.wikipedia.org/wiki/Inversion_of_control). In practical terms, it means we don't need to know exactly what a class needs to initialize itself, we simply use a provider to initialize the class and it will automatically create any dependencies (or use existing ones) that the new class needs.

# What do we gain?

I think we would gain in two ways.

1. A more easily maintained framework.
2. A more easily unit tested framework, without depending on database access.

## Model Services

Currently, when we want to read a person from the database, we do something like this:

```
var personService = new PersonService( rockContext );
var person = personService.Get( personId );
```

This presents a few problems:

1. We need to know ahead of time what parameters the `PersonService` constructor takes.
2. If those parameters change, we have to go through all our existing code and add in those new parameters (assuming they can't be determined automatically by the constructor).
3. When unit testing a method that has the above code, we are locked into using a _real_ PersonService. We can't replace it with one that returns specific data to verify that the test works correctly.

As a more concrete example, suppose we wanted to add the capability to PersonService to know if we were running in a Development environment or not. We would need to add `IHostingEnvironment` to the constructor and then update all references like this:

```
var personService = new PersonService( rockContext, hostingEnvironment );
var person = personService.Get( personId );
```

That is assuming the caller even had access to the hosting environment.

The DI way of doing that would be:

```
var personService = rockContext.GetService<PersonService>();
var person = personService.Get( personId );
```

The `GetService<>()` method would lookup what class is providing the services for `PersonService` and instantiate it, along with any dependencies it has. By default, this would be a real `PersonService`. But for unit testing, we could replace it with a custom subclass that overloads a few specific methods.

## RockContext

The above is all well and good, but we are still tied to the real database because we may be in this situation:

```
var rockContext = new RockContext();
var personService = rockContext.GetService<PersonService>();
var person = personService.Get( personId );
```

Too many methods create their own `RockContext` which bypasses are ability to replace those services we want with mock ones. For a moment, let's assume we have a `RockRequestContext` class that provides all information about the current "request" (whether that is an API request, web page request, or Unit Test request). Let us also assume that `RockRequestContext.Current` will always return the proper "current" request context (in the same way that `HttpContext.Current` will). The above could would then become:

```
var rockContext = RockRequestContext.Current.GetService<RockContext>();
var personService = rockContext.GetService<PersonService>();
var person = personService.Get( personId );
```

We can now overload the `RockContext` service with our mock version that provides a mock version of `PersonService` as well. Our unit test can now proceed without needing access to the database (because our mocks provide dummy data already in memory).


# Performance

Performance test was done between 3 different types of creating an object.

1. Standard Creation: `new DIClass( cc, new TestClass() )`
2. Dynamic Creation: `Activator.CreateInstance( typeof( DIClass ), cc, new TestClass() );`
3. Dependency Injection: `ActivatorUtilities.CreateInstance<DIClass>( provider, cc );`

A tight for-next loop where 1,000,000 instances were created was used to time each of the three creation methods.

1. Standard Creation: 42 ms
2. Dynamic Creation: 1,386 ms
3. Dependency Injection: 2,375 ms

To put things in time per instance:

1. Standard Creation: 0.042 µs
2. Dynamic Creation: 1.386 µs
3. Dependency Injection: 2.375 µs

So, it is true that dependency injection does take longer... But we are talking about less than 2.333 microseconds longer. That is just barely longer than the lifetime of a [muon](https://en.wikipedia.org/wiki/Muon). To that end, I don't think performance is an issue unless somebody decides to instantiate millions of instances in a single web request.