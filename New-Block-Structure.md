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
    BlockCache BlockCache { get; set; }
    PageCache PageCache { get; set; }

    Task PreRenderAsync();
    void Render( TextWriter writer );
}
```

The `BlockCache` and `PageCache` properties are required as they tell the block the information it will need to get it's own configuration and know what page it is on for things like API access. Even though `PageCache` is available through the `BlockCache` object, it is not guaranteed as the block may be defined to be layout-global or site-global and thus would not have that reference. However, when _rendering_ a block we always will have a page of some sort that we are displaying so we must provide a reference to the page being displayed.

Note that we do not define a `RockPage` property. As mentioned in the assumptions above, the reason for this is that it isn't strictly required for the most basic block to function. For example, it might be perfectly valid to define a _super simple HTML block_ that simply has a CodeEditor attribute to define the content and then the content is just rendered as is. The block doesn't care about the RockPage it is on, or even if it is on a web page or a mobile app page.

Only two methods are defined, however a third is implied. Let's examine all three of these methods in order they would be called.

1. _Constructor_: This is the implied method. Each block will have it's constructor called. The constructor would be called with two pre-determined arguments, the `BlockCache` and `PageCache`. The constructor does not _need_ to accept these arguments as the properties will also be set after initialization if they are null. Additionally, the constructor can accept other properties via dependency injection, for example the current `IRockPage` that the block will be rendered on. At this point, the block knows that the user has View security and it will _most likely be rendered_ so it can begin any background initialization tasks if it so wishes. An example of this might be loading data from the database to be displayed.
2. *PreRenderAsync()*: This method is called asynchronously and simultaneously on all blocks before rendering starts. At this point everything has been instantiated and prepared, so this would be the place that `<script>` tags could be registered on the page and final initialization should be performed. For example, at this point the block should `await` the _load data from database_ task it started in the constructor. Because these methods can be run simultaneously, any methods they are expected to be called on the IRockPage should be thread-safe. An example here would be a method to add a reference to a JavaScript file. Two blocks might try to add the same script at the same time on two different threads, so the method would need to account for that.
3. *Render()*: This method is called during actual page rendering. For a "web page" block this would be any HTML required to display the block. For a "mobile app block" this might be a JSON object that provides the data to be used by the mobile app. Note that this method is not called asynchronously. It is expected that this block would be almost instantaneous as all processing should have been completed in the *PreRenderAsync()* method.