# Introduction

This page aims to provide a concept for how to structure the new generation of blocks in Rock. This is not canon, it is simply one concept that depicts a method that might work well in designing new blocks.

## Simplicity

This design follows the KISS principle in terms of base functionality. That is, each interface should define only the bare minimum required to achieve the needed functionality.

## Assumptions

There are a few assumptions that will be made in this specification.

1. _Dependency Injection_: It is assumed that Dependency Injection would be used in the implementation. This would allow for blocks, pages, etc. to gain access to additional things that are not defined in the interface. For example, a block does not define a reference to the RockPage in it's interface. This is intentional because it can gain access to that by way of dependency injection to request the "current rock page".


# Interfaces

Below are the interfaces that would be defined to mark the required functionality of each level of block type.

## IRockBlockBase

```
public interface IRockBlockBase
{
    Task PreRenderAsync();
    void Render( TextWriter writer );
}
```

Note that we do not define a `RockPage`, `BlockCache` or `PageCache` properties. As mentioned in the assumptions above, the reason for this is that it isn't strictly required for the most basic block to function. For example, it might be perfectly valid to define a _super simple HTML block_ that simply has a CodeEditor attribute to define the content and then the content is just rendered as is. The block doesn't care about the RockPage it is on, or even if it is on a web page or a mobile app page.

Also of note is that there is no `BlockCache` or `PageCache` properties. They would be considered required as they tell the block the information it will need to get it's own configuration and know what page it is on for things like API access. However, if the block wants those they would request them in their constructor and dependency injection would provide them.

Only two methods are defined, however a third is implied. Let's examine all three of these methods in order they would be called.

1. _Constructor_: This is the implied method. Each block will have it's constructor called. The constructor would be called with two pre-determined arguments, the `BlockCache` and `PageCache`. The constructor does not _need_ to accept these arguments, but it is probably expected that all blocks will. Additionally, the constructor can accept other properties via dependency injection, for example the current `IRockPage` that the block will be rendered on. At this point, the block knows that the user has View security and it will _most likely be rendered_ so it can begin any background initialization tasks if it so wishes. An example of this might be loading data from the database to be displayed.
2. *PreRenderAsync()*: This method is called asynchronously and simultaneously on all blocks before rendering starts. At this point everything has been instantiated and prepared, so this would be the place that `<script>` tags could be registered on the page and final initialization should be performed. For example, at this point the block should `await` the _load data from database_ task it started in the constructor. Because these methods can be run simultaneously, any methods they are expected to be called on the IRockPage should be thread-safe. An example here would be a method to add a reference to a JavaScript file. Two blocks might try to add the same script at the same time on two different threads, so the method would need to account for that.
3. *Render()*: This method is called during actual page rendering. For a "web page" block this would be any HTML required to display the block. For a "mobile app block" this might be a JSON object that provides the data to be used by the mobile app. Note that this method is not called asynchronously. It is expected that this block would be almost instantaneous as all processing should have been completed in the *PreRenderAsync()* method.

### IAsyncActionBlock

```
public interface IAsyncActionBlock
{
    Task<IActionResult> ProcessActionAsync( string actionName, ActionData actionData );
}
```

This interface defines a block that allows API requests to be sent directly to it. This means a block can be instantiated and respond to an AJAX request without having to construct the entire page. The only method that must be implemented is the `ProcessActionAsync()` method. It will be passed the name of the action being called and the `ActionData` object that provides the data for the action (such as query string parameters, POST data, etc.).

## Classes

### RockBlockBase

```
public abstract class RockBlockBase : IBlockType, IAsyncActionBlock
{
    public BlockCache Block { get; private set; }
    public PageCache PageCache { get; private set; }
    public IRockPage RockPage { get; private set; }
    public int BlockId => Block.Id;
    public Person CurrentPerson => RockPage.CurrentPerson;

    public RockBlockBase( IRockPage rockPage, BlockCache block, PageCache pageCache )
    {
        this.Block = block;
        this.RockPage = rockPage;
        this.PageCache = pageCache;
    }

    public virtual Task PreRenderAsync()
    {
        return Task.CompletedTask;
    }
    public virtual void Render( TextWriter writer )
    {
    }

    public static async Task<IActionResult> ProcessActionAsync( IAsyncActionBlock block, string actionName, ActionData actionData )
    {
        /* Do actual processing of using reflection to find the named action and call it */
    }
    public async Task<IActionResult> ProcessActionAsync( string actionName, ActionData actionData )
    {
        return await ProcessActionAsync( this, actionName, actionData );
    }
}
```

This class would implement the `IRockBlockBase` interface and essentially be the class all blocks inherit from. However, since the `IRockBlockBase` interface is the "gold standard" for what makes a block, a block _could_ implement `IRockBlockBase` itself directly and still be a valid block in Rock.

Notice that the constructor is going to be passed the bits of information it needs. These 3 parameters would be automatically supplied via dependency injection, so we don't need to know the specific order even.

The implementation of this class would include all the common helper methods and properties like `CurrentPerson` and `IsAuthorized()`, etc. The above is not a complete implementation example as it does not include all the support methods

Because the base block doesn't actually do any pre-rendering work, it's `PreRenderAsync()` method just returns a static completed task.

Finally, we also will implement the `IAsyncActionBlock` interface by providing the `ProcessActionAsync()` method. Notice that all the implementation does is call the class method. The reason for this is that it allows a block that does _not_ inherit from `RockBlockBase` to also implement `IAsyncActionBlock` without having to re-invent the same wheel. I did not include it, but the logic for the static `ProcessActionAsync()` method is nearly 100 lines of code, so no sense making them re-write that when they can just use the standard one.

### VueBlock

