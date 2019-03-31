# What is dependency injection?

Basically, it's a method of [IoC](https://en.wikipedia.org/wiki/Inversion_of_control). In practical terms, it means we don't need to know exactly what a class needs to initialize itself, we simply use a provider to initialize the class and it will automatically create any dependencies (or use existing ones) that the new class needs.

# What do we gain?

I think we would gain in two ways.

1. A more easily unit tested framework, without depending on database access.
2. A more easily maintained framework.

## Easier to Maintain

Why does the framework become easier to maintain? Well, it actually doesn't get a _ton_ better, mostly because we are already doing a lot of IoC via our components. But let's take a real world example of how this might work. I've always thought that Rock should allow plugins to provide their custom styles in LESS format. For one reason, this would allow us to use variables (such as `@branding-color` and `@primary-color`) in our custom styles without having to hard code them to a single, specific theme's values (which may be different on a different installation).

We currently use dotLess for compiling the main theme LESS files. I don't know the specifics about this library, but let's assume three things about it (even if they are wrong, just go with me on this):

1. The library is not multi-thread safe, a single instance cannot by used by multiple threads.
2. The class that compiles the LESS files is very cheap to instantiate (<1ms).
3. The method in that class that does the compiling is somewhat expensive (>200ms).

With those assumptions, it makes sense that we would treat it as a transient class (create a new instance each time we need to compile something) rather than a singleton. If we do a singleton we have to do all kinds of thread locking to ensure we only compile one file at a time, which also reduces our performance. Because plugins may want to do their own custom LESS compilation, we want to make it available to them so we build a simple wrapper around it so that the plugins do not become dependent on dotLess itself.

Now, comes along fastLess, a new C# library that inverts all of the above:

1. The library IS thread-safe.
2. Instantiating the instance is expensive (>800ms).
3. The compilation is extremely cheap (<20ms).

It makes sense to switch as we are going to see some pretty heafty performance improvements. However, it also requires us to move to a singleton approach. But all our existing core code and plugins assume transient usage. We can of course modify our wrapper to now wrap the singleton, but that is potentially adding some more complexity to the code.

An easier way to do this would be with dependency injection. So instead let's say we originally created this interface and class for using the dotLess library:

```
public interface ILessCompiler
{
    string Compile(string source);
}

public class DotLessCompiler : ILessCompiler { }
```

During program initialization, we would register it like this:

```
services.AddTransient<ILessCompiler, DotLessCompiler>();
```

And anything that needed to compile LESS files would simply have this in their constructor:

```
public ThemeCompiler( ILessCompiler compiler )
{
}
```

Now our ThemeCompiler class would automatically get a new instance of DotLessCompiler each time we instantiated ThemeCompiler.

Moving on to our new fast less compiler definition:

```
public class FastLessCompiler : ILessCompiler { }
```

We then change our registration code to look like this:

```
services.AddSingleton<ILessCompiler, FastLessCompiler>();
```

And that is the **only** change we need to make. Anything that asks for an ILessCompiler instance will now get the new FastLessCompiler instance, **and** only one will ever be instantiated.

## Easier Unit Testing

Okay so it would make things a little cleaner, but that is something new we have to get everybody accustomed to using. Why not just keep doing it the way we are now? Well, it really comes down to unit testing. Right now, we initialize a PBX component like this:

```
public List<CdrRecord> LoadCallRecords( DateTime start, DateTime end )
{
    var pbx = PbxContainer.GetActiveComponent();
    ...
}
```

That is certainly easy, and easy to understand when reading it later. The problem is, what if we want to unit-test the `LocalCallRecords` method? Suddenly, we need a fully functional database because we can't override a static class method (`GetActiveComponent`). The DI version of the above would be something like:

```
public List<CdrRecord> LoadCallRecords( RockRequestContext rockRequestContext, DateTime start, DateTime end )
{
    var pbx = rockRequestContext.GetService<PbxComponent>();
    ...
}
```

It's still fairly easy to understand when looking at the code. But it adds a very important aspect. We are now calling an instance method and saying "hey, I want whatever instance of some class that handles PBX stuff". In a unit test, we can now tell that `rockRequestContext` object to use our `DummyPbxComponent` instance when returning the `PbxComponent` service. No database access has been required.

Another example is Attribute Values. Currently, the way Attribute Values is handled is essentially hard coded in the `Helper.LoadAttributes()` method. If we want to provide dummy values during unit testing, well, we are kind of stuck. Okay in reality we can generate a bunch of bogus AttributeValueCache objects and pre-populate the `AttributeValues` property, but that is messy and cannot be used to provide attribute values for an object that we didn't initialize ourselves.

If we created an `IAttributeValueProvider` interface with methods `LoadAttributes` and `SaveAttributes` and if the `Helper.LoadAttributes()` method were to use that interface, then we could write a unit test that does something like:

```
rockRequestContext.AddService<IAttributeValueProvider, DummyAttributeValueProvider>();
doSomethingWithAttributes();
```

Now our dummy attribute value provider will be used by _any method_ that tries to load attributes.


# Data Layer Changes Required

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

That is assuming the caller even had access to the hosting environment. Since we don't want to make changes to the constructors, we often find convoluted ways to gain access to those bits of information via static properties or methods, which can prove to be just as difficult to unit test around.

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

Too many methods create their own `RockContext` which bypasses our ability to replace those services we want with mock ones. For a moment, let's assume we have a `RockRequestContext` class that provides all information about the current "request" (whether that is an API request, web page request, or Unit Test request). Let us also assume that `RockRequestContext.Current` will always return the proper "current" request context (in the same way that `HttpContext.Current` will). The above could would then become:

```
var rockContext = RockRequestContext.Current.GetService<RockContext>();
var personService = rockContext.GetService<PersonService>();
var person = personService.Get( personId );
```

We can now overload the `RockContext` service with our mock version that provides a mock version of `PersonService` as well. Our unit test can now proceed without needing access to the database (because our mocks provide dummy data already in memory).

Currently, creating a `RockContext` is a somewhat expensive operation. On my system it takes 0.13ms to create a context (this is just context, no connection to the database has been initialized). This is due to all the `DbSet<>` properties in the `RockContext` that must be pre-initialized even if we never use them - which we almost never do. Without these it takes only 0.01ms to initialize a context.

By moving to this type of model, we are essentially Lazy initializing the 100+ `DbSet<>` instances. If we only ever use `PersonService` on that specific `RockContext` it's only going to initialize that one `DbSet<>`, thus saving us 0.12ms per `RockContext`. While not huge, this easily offsets the expense of adding in Dependency Injection we incur as seen below.

> Note, I have only tested the performance of the above. I have not actually tried working without the `DbSet<>` properties all existing. But I assume it will be fine since that is essentially how all plugin provided model's operate. As far as I know, they only exist in the `xyzService` classes of the plugins.


# Unit Testing

I already covered most of the Unit Testing needs in the previous section, but just to give another quick example related to Cache classes...

Many methods, example cache related classes, create their own `RockContext`. So if I am building a unit test to see if the code that determines the best Person match for an incoming SMS message works, I need a real database. This is because that code will fire up a `DefinedValueCache.Get()` request for various phone number types. Since I have no control over this method, I can't intercept those calls to cache, nor can I intercept the cache's call to the database to load the initial value.

Using a `RockRequestContext` class with dependency injection allows me to mock up and pre-populate any required information for that one specific unit of code I am testing.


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


# When?

The question would be, "when do we change?". I would propose that we could begin making these changes to core in Rock v10. For now, the plethora of `DbSet<>` properties would remain and the `xyzService` classes would still allow direct instantiation, though they would be marked as obsolete so that plugin authors are informed of the new way to do things.

Rock v2.0.0 could finally do away with the old obsolete constructors (or rather, they would still need to exist in code for the Dependency Injection system to use, but the obsolete marker would be changed to be an error).