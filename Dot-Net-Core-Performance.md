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

