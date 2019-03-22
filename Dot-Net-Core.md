# .NET Core requirements for Rock

## Unsupported features

### Many to Many relationships

These are not currently supported in EF Core 2.2. There is talk that 3.0 might support them, but since it's in pre-release and still doesn't support it I don't think it will support them.  To be clear, it doesn't support the automatic nagivation properties. Meaning you can't do `this.WithMany(abc).WithMany(xyz)` and have it automatically create the linkage table. You would need to create your own linkage table and accompanying CLR type.

### Interception

Query interception does not appear to be supported. Currently this only impacts the `QueryHintScope` class.

### Composite keys with `Key` attribute

Currently, you cannot configure composite keys with the `[Key]` attribute. We might be able to create a work around for this.

### DDay.iCal

This library is not supported in .NET Core. Functionality has been migrated to `iCal.Net` package.

### EntityFramework.Utilities

This is used for some of the Bulk Insert operations and is not supported. Replaced with EFCore.BulkExtensions package.

### ImageResizer

This library is not supported in .NET Core. Functionality has been replaced with ImageSharp - needs testing.

### IndexAttribute

EF Core does not support the `Index` attribute. They said it was because it had lots of issues and you should now create indexes during model config. I think those issues are unrelated to how we use it, so we can probably implement our own index creation code.

### Duplicate API Routes

It looks like duplicate API routes are not supported. An example of this is the `api/{controller}/LaunchWorkflow/{id}` routes. There are two identical routes, the only difference is in the query string. This doesn't seem possible anymore.

### AsNoTracking does not support lazy loading

If `AsNoTracking()` is used, then any properties of the returned entities will not be lazy loaded and an error will be thrown if they are accessed. This is not a bug or deficiency, it seems to be by design.

See https://github.com/aspnet/EntityFrameworkCore/issues/10042

### Active Directory

Active Directory authentication is not supported on non-Windows platforms. I'm not sure if this is a huge issue as any AD server can do basic LDAP authentication instead. It would just mean something that people need to be aware of during the migration process.

## Changed features

### Entity Configuration

The `EntityTypeConfiguration<T>` class no longer exists. Additionally, the syntax of the methods to perform the configuration has changed as well. For example, you no longer say `HasRequired()`, you would say `HasOne().WithMany().IsRequired()`.

This new syntax provides more exact specification about what it is we want the relationship to be, so it would be good to eventually migrate to the new syntax. In the mean time, I have implemented a shim class to simulate the old style. We should migrate to the new style before making this final.

EF6 example:
```
public partial class MetricValueConfiguration : EntityTypeConfiguration<MetricValue>
{
    public MetricValueConfiguration()
    {
        this.HasRequired( p => p.Metric )
            .WithMany( p => p.MetricValues )
            .HasForeignKey( p => p.MetricId )
            .WillCascadeOnDelete( true );
    }
}
```

EF Core example:
```
public partial class MetricValueConfiguration : IEntityTypeConfiguration<MetricValue>
{
    public void Configure( EntityTypeBuilder<MetricValue> builder )
    {
        builder.HasOne( p => p.Metric )
            .WithMany( p => p.MetricValues )
            .IsRequired()
            .HasForeignKey( p => p.MetricId )
            .OnDelete( DeleteBehavior.Cascade );
    }
}
```

### `Include()` changes

The `IQueryable<T>.Include()` method now returns an `IIncludedQueryable<T>`. This may cause issues for your queries in cases like:

```
var qry = new PersonAliasService( rockContext ).Queryable().Include( a => a.Person );

qry = qry.Where( a => a.PersonId == 1 );
```

As you will get an error. Since `.Where()` still returns an `IQueryable<T>` it can't be assigned to the `IIncludedQueryble<T>` variable. However, since `IIncludedQueryable<T>` is a subclass of `IQueryable<T>` you can do:

```
IQueryable<PersonAlias> qry = new PersonAliasService( rockContext ).Queryable().Include( a => a.Person );

qry = qry.Where( a => a.PersonId == 1 );
```

### HttpContext

HttpContext is in a new namespace and does not provide a `Current` accessor. A shim has been installed to provide `HttpContext.Current` but ASP.Net Core is moving people away from accessing the "current" context unless it has been explicitly passed in the call chain.

### Quartz

The quartz library that is compatible with NET Core has had some pretty heavy changes. Primarily it is all async
driven now, which means we need to re-write the jobs a little bit. This work has not been done yet.

### Date Column

The date column is now generated as a `datetime2(7)` instead of `datetime`. This is better as `datetime` was basically deprecated. A migration might be needed to convert existing `datetime` columns to `datetime2(7)`. The problem is, as I'm looking at this, is that you cannot alter columns if they are part of an index, and a few of these columns are part of an index.



## Namespace and Class name changes

* `System.Data.Entity.Infrastructure.DBEntityEntry` => `Microsoft.EntityFrameworkCore.ChangeTracking.EntityEntry`
* `System.Data.Entity.EntityState` => `Microsoft.EntityFrameworkCore.EntityState`
* Extensions methods that used to be in `System.Data.Entity` are now in `Microsoft.EntityFrameworkCore`, such as `.AsNoTracking()`.
* `rockContext.Database.CommandTimeout` => `rockContext.Database.SetCommandTimeout()`



# New Possible Features

## Isolated Plugins

While not 100% truly isolated (meaning, a plugin can still fully lockup processing), .NET Core has support for semi-isolated assembly contexts. Specifically, we can have two plugin DLLs that each reference a different version of the same DLL and they will work fine together. The only caveat would be, as long as they do not accept an object from that common DLL.

An example might be two plugins that use Twilio. If Rock calls a method in plugin A and it returns an instantiated Twilio object from Twilio-1.0.0.dll, which in turn is passed to plugin B, which uses Twilio-2.0.0.dll, then things will go bad. However, I don't think that ever happens.

A more concrete helpful example of this would be a plugin that wants to use the latest features of Newtonsoft.Json 12, but Rock is currently only using v11. Since the use of that DLL would be isolated to the plugin's internal use (meaning it's not returning any Type instances from that DLL), both assembly versions could exist in-memory.

## Dynamic compilation

While this is technically something we have now in ASP Websites, .NET Core 3 is adding this as a feature. Or more specifically, we have been able to do this since .NET Core 2.0 with Roslyn. We can compile code into an in-memory assembly and then execute it. So we could allow block types to be defines in `.cs` files that are compiled at run-time, thus allowing admins to easily create their own and/or copy/modify existing ones.

What .NET Core 3 adds is the ability to _unload_ those assemblies so they no longer take up memory. This is a cooperative unload, meaning we have to be careful to not maintain any references to anything inside the assembly otherwise GC can't free up those references and unload the assembly. This shouldn't be too difficult. I would propose that a list of "dynamic block types" is kept in memory and whenever an on-disk file changes, we re-compile everything and then replace the "dynamic block types" list. Any in-progress requests would continue to use the old block type but as soon as the page reloaded it would use the new block type.

As a bonus, the Rock website wouldn't restart so it should only take a couple seconds to "swap out" the code.


# Other links of interest

DotLiquid replacement: https://github.com/sebastienros/fluid, https://github.com/lunet-io/scriban

Benchmarking: https://github.com/codesenberg/bombardier



# Performance

These performance tests were performed with 10,000 iterations and the average run length used. Meaning, the total time to run 10,000 iterations was taken and then divided by 10,000 to get the duration-per-run.

## TestContextCreation

Simply creates a context inside a using statement.

* EF Core 2.2: 0.13ms (0.01ms without the DbSet<>s, do we really need these, or can they be replaced with lazy initialized ones?)
* EF6: 0.13ms

## TestContextConnection

Creates a context inside a using statement and executes a `SELECT 1` statement.

* EF Core 2.2: 0.47ms
* EF6: 1.00ms

## LavaTest

Queries a single person from the database to populate `CurrentPerson` and then runs a small Lava snippet that uses the `Campus` and `Groups` filters with the DotLiquid engine.

* EF Core 2.2: 4.92ms
* EF6: 4.78ms

## TestEFQuery

Creates a context for each iteration and runs the following query:

```
var person = new GroupService( rockContext ).Queryable()
    .Where( g => g.Id == 2 && g.GroupType.Id == 1 )
    .SelectMany( g => g.Members )
    .Select( m => m.Person )
    .First();
```

* EF Core 2.2: 1.46ms
* EF6: 1.81ms

## TestEFQuerySingleContext

Same as TestEFQuery but uses a single RockContext for all iterations.

* EF Core 2.2: 1.09ms
* EF6: 1.32ms


## /api/Auth/Login

Using ApacheBench to test the /api/Auth/Login API endpoint with a valid username/password. Not the best lab setup. Tests were done on a Win10 Host, inside a VirtualBox VM with a Win10 Guest. Guest ran SQL Server + Rock Server + ApacheBench.

* Concurrency 5, 10,000 Requests
  * EF Core 2.2 IIS: 21.11 rps
  * EF Core 2.2 Kestrel: 23.49 rps
  * EF6: 22.53 rps
* Concurrency 10, 10,000 Requests
  * EF Core 2.2 IIS: 22.06 rps
  * EF Core 2.2 Kestrel: 24.05 rps
  * EF6: 19.54 rps
* Concurrency 25, 10,000 Requests
  * EF Core 2.2: 22.97 rps
  * EF Core 2.2 Kestrel: 22.10 rps
  * EF6: 22.52 rps


## /api/DefinedValues/1

Using ApacheBench to test the /api/DefinedValues/1 API endpoint with a valid rock cookie. Not the best lab setup. Tests were done on a Win10 Host, inside a VirtualBox VM with a Win10 Guest. Guest ran SQL Server + Rock Server + ApacheBench.

> To be honest, these numbers were all over the place, with variance of up to 30% between runs. What I take from the numbers I got is performance is "about on par" between the two.

* Concurrency 5, 100,000 Requests
  * EF Core 2.2 Kestrel: 422.32 rps
  * EF6: 519 rps
* Concurrency 10, 100,000 Requests
  * EF Core 2.2 Kestrel: 521.08 rps
  * EF6: 407.20 rps
* Concurrency 25, 10,000 Requests
  * EF Core 2.2 Kestrel: 530.92 rps
  * EF6: 541.76 rps


## Fluid performance

A test was built that uses both Fluid and DotLiquid to parse and render the Rock theme `PageNav.lava` file. This seemed like a good test as it uses only the `ResolveRockUrl` filter which is easily re-built for Fluid. It does use a fair amount of entity property access. To make the test fair, a custom ResolveRockUrl filter was created for the DotLiquid version that exactly matches the one built for Fluid. In both cases the page data, merge fields, etc. are pre-loaded a single time and re-used for each iteration of the test.

Because of the above mentioned things, the times below reflect the parsing of the lava template, the rendering, and access to the various `PageCache` properties to get the results. I did not use the standard `ResolveMergeFields` as that would add extra overhead to the results - and for this particular test those extra bits it provides are not used for this lava file.

* DotLiquid: 11.05ms/run
* Fluid: 1.37ms/run

Additionally, after the test was built I verified that the results were identical by calculating the SHA1 of the resulting text. Once they were verified to be identical the SHA1 calculation was commented out.

