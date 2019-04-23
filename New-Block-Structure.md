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

### IMobileBlock

```
public interface IMobileBlock
{
    object GetMobileData();
}
```

This is abstract as we don't know what a mobile app block will look like yet. The idea isn't so much to say "hey this is what a mobile block would look like" but to say "hey here is a conceptual example of how a block could provide mobile app data". So in this instance we are just defining a method called `GetMobileData()` that returns any object. The object would be used by the "mobile app system" to provide information to the mobile application.

In reality, this interface would probably look very different. Until we know exactly what methods and data would need to be provided, this will suffice to give an example.

A mobile block would also be a "web block" in that it inherits from `IRockBlockBase` as well. That doesn't mean it needs to actually generate any web content, but that does mean it exists as a placeholder in the web space so that users can still configure the blocks and such with the standard UI.

Because a mobile block _could_ render web content, it could be designed in a way that actually shows a preview of what it would be displaying. For example, suppose it was a mobile block that generated a side-scrolling card list that the user could click on to go to other screens(/pages). The mobile block could render thumbnail previews of those cards allowing the admin to see if the changes they made in block settings are "probably correct" before having to load it up on the mobile device to see the final rendering.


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

### RockVueBlock

```
public abstract class RockVueBlock : RockBlockBase
{
    public string AppPath { get; protected set; }
    public object AppOptions { get; protected set; }
    public virtual string AppId => $"VueApp-{BlockId}";

    public RockVueBlock( IRockPage rockPage, BlockCache block, PageCache pageCache )
        : base( rockPage, block, pageCache ) { }

    public override async Task PreRenderAsync()
    {
        await base.PreRenderAsync();
        if ( AppPath.IsNotNullOrWhiteSpace() )
        {
            RegisterCommonVueScripts();
        }
    }

    public override void Render( TextWriter writer )
    {
        writer.WriteLine( $"<div id='{AppId}'></div>" );
        if ( AppPath.IsNotNullOrWhiteSpace() )
        {
            RegisterAppScripts( writer );
        }
        base.Render( writer );
    }

    private void RegisterCommonVueScripts()
    {
        /* Register all the "run-once" JavaScript scripts required to use Vue. */
    }

    protected virtual void RegisterAppScripts( TextWriter writer )
    {
        object options = AppOptions ?? new Dictionary<string, object>(); /* Ensure we have non-null object */

        string script = $@"
require(['VueLoader!{ResolveRockUrl( AppPath )}'], function (block ) {{
    block.default('#{AppId}', {options.ToJson()}, '/api/blockaction/{PageCache.Id},{BlockId}');
}});";

        writer.Write( script );
    }
}
```

So lets talk properties first. This subclass defines 3 properties, two of which must be provided by concrete subclasses. The `AppPath` property defines the path to the file on disk that contains the HTML and JavaScript for the Vue application. For example, `~/Blocks/Utility/WhoAmiI.vue`. Secondly, the `AppOptions` is a generic object that is then serialized to JSON and passed to the Vue application initializor. This would, for example, include certain block settings that might be needed by the JavaScript to properly display the app. Finally, the `AppId` will almost always be fine left as-is, it defines the `id` parameter for the div that will contain the Vue application.

Next we'll cover the overridden methods. We provide a constructor that takes the same three injected parameters and pass them onto the base constructor. Since we don't need to do any other initialization, we are done in our constructor.

The `PreRenderAsync()` method is overridden so that we can ensure all "global level" scripts have been included since that must be done before we start rendering. Basically, this method checks to see if we have actually been configured and then calls a helper method that will do the heavy lifting.

After that, the `Render()`. This method writes out the `<div>` tag that will be used as a placeholder for the Vue application. Then, if we have a valid `AppPath` value, it calls a helper method to render the startup scripts for the Vue application.

Finally, lets talk about those two additional methods. The first is the `RegisterCommonVueScripts()` method. This registers all the "run-once" scripts. For example, this ensures the `require.js` script is registered and also ensures the initial configuration for RequireJS has been set. This must be done as that is how we are loading all the Vue javascript dependencies. Since we are including script files this must be done before rendering as started. The actual content of this method has not been provided above as it's a lot of information and isn't really relevant. The important part is that this method "does everything it needs to" and does it in a way that won't be an issue if it is called more than once.

The last method is the `RegisterAppScripts()` method. Essentially, this method just writes out the JavaScript needed to initialize the Vue application. It does that by using RequireJS to create a dependency on the `AppPath` file so that it is loaded asynchronously. Once it is loaded, we call it's standard initialization method, which takes three parameters:

1. The selector used to identify the `<div>` placeholder.
2. Any options (or an empty JSON object) that are to be provided to the Vue application.
3. The base URL to use for `IAsyncBlockAction` callbacks.


## Sample Blocks

Below are a few sample blocks to demonstrate both a Vue block and a "generic" block.

### Who Am I?

This is a very simplistic Vue application that simply displays a button on screen that when clicked will perform an AJAX call back to the server to get the name of the logged in person and then display that to the user.

**WhoAmI.cs**
```
public class WhoAmIVueBlock : RockVueBlock
{
    public WhoAmIVueBlock( IRockPage rockPage, BlockCache block, PageCache pageCache )
        : base( rockPage, block, pageCache )
    {
        AppPath = "~/Blocks/Utility/WhoAmI.vue";
    }

    public override async Task PreRenderAsync()
    {
        await base.PreRender();

        AppOptions = new
        {
            WelcomeMessage = "Hello, click the button!"
        };
    }

    [ActionName( "GetName" )
    public IActionResult GetName()
    {
        return Ok( new
        {
            Name = CurrentPerson?.FullName
        };
    }
}
```

Alright, so this is a fully functional implementation of a Vue block. Obviously it really doesn't do much. Our constructor takes the expected parameters and then sets the `AppPath` so that the base class knows the path to the Vue application file.

Next, the `PreRenderAsync()` override calls the base method to the Vue system is initialized. Then it sets the `AppOptions` that will be used by the JavaScript. Note that this could be put in the constructor and this whole method left out, but I included it to give an idea of the normal flow of a Vue block.

Finally, we define an action that can be called by the JavaScript. The `Ok()` method is a helper that would be defined in `RockVueBlock`. It takes an object as the parameter and constructs a valid OK-200 response, which is returned and eventually used to send the response back to the AJAX request.

**WhoAmI.vue**
```
<template>
    <div>
        <div>{{ Options.WelcomeMessage }}</div>
        <a href="#" class="btn btn-default" @click.prevent="whoAmI">Who Am I?</a>
        <div v-if="Name != ''">Just checked in with the server and it says you are {{ Name }}</div>
    </div>
</template>
<script>
    define(["require", "exports", "vue", "axios"], function (require, exports, Vue, axios) {
        "use strict";
        Object.defineProperty(exports, "__esModule", { value: true });
        exports.default = function(elementSelector, options, apiBaseUrl) {
            new Vue.default({
                el: elementSelector,
                template: template,
                data: {
                    Name: '',
                    Options: options
                },
                methods: {
                    whoAmI: function() {
                        var _this = this;
                        axios.post(`${apiBaseUrl}/GetName`, {})
                            .then(function (response) {
                                _this.Name = response.data.Name;
                            });
                    }
                }
            });
        }
    });
</script>
```

Okay from the top, we are defining the HTML template that will be used for the Vue application. This is called a SFC (Single File Component) in that the HTML template and the JavaScript are included in a single file. What is happening here is fairly straight forward. Vue applications must have a single root HTML node, so we wrap all the real content in a single `<div>`. That leaves us with only 3 nodes of any consequence.

1. The first `<div>` displays a message that was provided to us from the C# logic.
2. The `<a>` tag defines a clickable button. The `@click.prevent` attribute defines a click handler to call the method `whoAmI()` defined in the `<script>` section. Finally the `.prevent` part means to call the normal `e.preventDefault();` on the event so it does not run the standard browser handlers.
3. The last `<div>` tag will display the name of the person, but only if `Name != ''`. That is what the `v-if` attribute does. If the condition is not true, the tag is removed from the DOM.

Now, moving down to the `<script>` section. The first few lines are just boilerplate and setup the dependencies of this JavaScript "module". The real work starts with the `new Vue.default({` line. This initializes a new Vue application with the given parameters.

The `el` and `template` parameters specify how to find the HTML placeholder element and the HTML template to use, that is the contents of the `<template>` tag. There is some magic behind the scenes that defines a variable called `template` which you would then just pass to the same named parameter as we are doing.

Next we define the Vue application data. You cannot reference a property that has not been defined so we define the `Name` property to default to an empty string and we also store the options that were passed to our initializer function from the C# code.

Finally, we define any methods used by this Vue application. We currently only have one, the `whoAmI` function. This method simply uses axios to call an API endpoint. We call the `GetName` action on the C# block code and then take the response and update our `Name` data property. Vue takes care of the rest and automatically shows that `<div>` tag where we display their name.


### HTML Content Detail

An HTML Content block is just some static content rendered onto the page. That means we don't need to bother with a Vue application. While in reality, the HTML Content Detail block has a lot of internal logic for dealing with Lava merge fields, caching, etc. -- none of that really affects the final output fact of just rendering static HTML. So we will leave out most of that logic and just show the bare minimum.

**HtmlContentDetail.cs**

```
public class HtmlContentDetail : RockBlockBase
{
    public string _content;

    public HtmlContentDetail( IRockPage rockPage, BlockCache block, PageCache pageCache )
        : base( rockPage, block, pageCache ) { }

    public override Task PreRenderAsync()
    {
        using ( var rockContext = new RockContext() )
        {
            var htmlContentService = new HtmlContentService( rockContext );
            var htmlContent = htmlContentService.GetActiveContent( this.BlockId );

            if ( htmlContent != null )
            {
                var mergeFields = Rock.Lava.LavaHelper.GetCommonMergeFields( this.RockPage, this.CurrentPerson );
                mergeFields.Add( "CurrentPage", this.PageCache );

                _content = await htmlContent.Content.ResolveMergeFieldsAsync( mergeFields );
            }
            else
            {
                _content = string.Empty;
            }

            await base.PreRender();
        }
    }

    public override void Render( TextWriter writer )
    {
        writer.Write( _content );
    }
}
```

This is obviously a very simplified version of the block, but the result is the same. We have an empty constructor to pass along the required information to the base class. Then we have a `Render()` method that simply writes out the data we got earlier in the life cycle.

So finally, the real work is done in the `PreRenderAsync()` method. This loads the data from the database, processes any lava merge fields and then stores the result for later use. We could move all this work into the `Render()` method and it wouldn't cause any problems - it would just be slower.

Notice that we use a (fictitious) Async version of the `ResolveMergeFields` call. Since the `PreRenderAsync()` method is asynchronous, this allows multiple blocks to "pre-render" at the same time. So let's say that our lava merge takes 10ms each time. Let's also assume we have 4 HTML Content Detail blocks on the page, not uncommon. If each one takes 10ms to resolve the merge fields and we put that logic in the `Render()` method, that means it's going to take 40ms total to render the page - and we are not making use of the additional CPU cores.

However, since we do our work in the `PreRenderAsync()` method AND do it in an asynchronous manner, all 4 blocks can "pre-render" their content at the same time. So if we have 4 CPU cores, we can process these methods at the same time, which reduces are page load time down to 10ms total. These gains are not guaranteed but it is a general process flow to follow. Do work that could take time inside the `PreRenderAsync()` method, and do it using asynchronous calls when it makes sense to.


# Compatibility with WebForms

In order to allow users to start building these new blocks now, a new UserControl subclass of RockBlock would be created that would act as a placeholder in the page structure. It might look something like the following.

```
public class LegacyRockBlockShim : RockBlock
{
    public IRockBlockBase NewBlock { get; set; }

    protected override void OnPreRender( EventArgs e )
    {
        NewBlock.PreRenderAsync().Wait();
    }

    protected override void RenderChildren( HtmlTextWriter writer )
    {
        NewBlock.Render( writer );
    }
}
```


# Inheritance Tree

```
    /----------------\           /-------------------\        /--------------\
    | IRockBlockBase |           | IAsyncActionBlock |        | IMobileBlock |
    \----------------/           \-------------------/        \--------------/
             |                            |                         |
             \-----------\    /-----------|                         |
                         |    |                                     |
                   -----------------                                \------------------\
                   | RockBlockBase |                                                   |
                   -----------------                                                   |
                           |                                                           |
              /------------+---------+----------------------+---------------------\    |
              |                      |                      |                     |    |
              |                      |                      |                     |    |
              |                      |                      |                     |    |
    ---------------------       ----------------       -----------------      -------------------
    | HtmlContentDetail |       | RockVueBlock |       | RockLavaBlock |      | SomeMobileBlock |
    ---------------------       ----------------       -----------------      -------------------
```