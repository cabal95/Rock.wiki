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



# Other links of interest

DotLiquid replacement: https://github.com/sebastienros/fluid, https://github.com/lunet-io/scriban

Benchmarking: https://github.com/codesenberg/bombardier