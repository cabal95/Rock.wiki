# Introduction

[Vue](https://vuejs.org/) is, in general concept, similar to WebForms on the grounds that a single control can wrap a lot of logic. Meaning, we can define a "Rock Text Box" WebForms control that wraps all the logic of title, text box, required marker, help tooltip, etc. into a single line of HTML. In Vue, we can do the same thing by way of `components`, which are used just like HTML controls.

The primary difference between the two is that Vue is entirely client-side whereas WebForms is obviously a mix of server-side and client-side.


# Examples

## Pure JavaScript

The "legacy" method of defining a Vue component or application would be to use pure JavaScript:

```
new Vue({
    template: '<div><h3>{{ Title }}</h3><div v-html="Description"></div><item v-for="item in Items" v-bind:key="item.Id" v-bind:item="item" v-bind:hide-selected="true"></item></div>',
    el: '#my-checkbox-list',
    data: options,
    components: {
        'item': CheckListItem
    },
});
```

It works, but as you can see if you need to edit or debug the HTML it's rather cumbersome. The newer method that is becoming populate is called a Single File Component.


## Single File Component

A method that is becoming very common is to build things as an SFC. This means everything is in a single file, the HTML and the JavaScript. An example file would be:

```
<template>
    <div>
        <h3>{{ Title }}</h3>
        <div v-html="Description"></div>

        <item v-for="item in Items" v-bind:key="item.Id" v-bind:item="item" v-bind:hide-selected="true"></item>
    </div>
</template>
<script>
    new Vue({
        template: template,
        el: '#my-checkbox-list',
        data: options,
        components: {
            'item': CheckListItem
        },
    });
</script>
```

This is a very simplistic example. A full Vue app would have methods, additional options, etc. As you can see, we have defined a custom component called `item` (which is referenced, but defined elsewhere) and to use it we just use a standard HTML tag with the same name. Pretty simple. The `CheckListItem` wraps all the logic for displaying a check list item. This is a snippet from the Vue built Defined Type Check List block.

In reality, we do things a little differently so that we don't have to hard code things (like the HTML element Id) - but the above should give you a good idea.


## C# Vue block

Above, we mentioned the Defined Type Check List block written in Vue. Below is the C# code required to render said block:

```
public class DefinedTypeCheckList : VueBlock
{
    public DefinedTypeCheckList()
    {
        AppPath = "~/Blocks/Utility/DefinedTypeCheckList.vue";
    }

    public override void PreRender()
    {
        base.PreRender();

        bool hideBlockWhenEmpty = GetAttributeValue( "HideBlockWhenEmpty" ).AsBoolean();
        var items = GetItemList();

        if ( !items.Any() && hideBlockWhenEmpty )
        {
            return;
        }

        AppPath = "~/Blocks/Utility/DefinedTypeCheckList.vue";
        AppOptions = new
        {
            Items = items,
            Title = GetAttributeValue( "ChecklistTitle" ),
            Description = GetAttributeValue( "ChecklistDescription" )
        } );
    }

    protected List<Item> GetItemList() { ... }

    [ActionName( "SetSelected" )]
    public IActionResult SetSelected( int id, bool state ) { ... }
}
```

The `AppPath` declares the path to the `.vue` file which contains the Vue application. The `AppOptions` will be serialized and passed to the Vue application during initialization.

Additionally, it is defining an action method that can be called from the JavaScript. There is no "view state" like in WebForms, but it does execute in the known context of having it's page populated, knowing who the user is, etc. If you really needed to use View State of some kind you could encrypt it and pass it as an option to the JavaScript and then check it in the `SetSelected` method.

Next, the full content of the `DefinedTypeCheckList.vue` file (defined as TypeScript, so it is transpiled on the fly to pure JavaScript):

```
<template>
    <div>
        <h3>{{ Title }}</h3>
        <div v-html="Description"></div>

        <item v-for="item in Items" v-bind:key="item.Id" v-bind:item="item" v-bind:hide-selected="true" v-on:set-state="onSetState"></item>
    </div>
</template>
<script lang="ts">
    import { CheckListItem } from './check-list-item.component';
    import Vue from 'Scripts/vue';
    declare var template: string;

    export default function (elementSelector, options, apiBaseUrl) {
        return new Vue({
            template: template,
            el: elementSelector,
            data: options,
            components: {
                'item': CheckListItem
            },
            methods: {
                onSetState: function (item) {
                    var data = {
                        Parameters: {
                            id: item.Id,
                            state: item.Selected
                        }
                    };

                    var options = {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json'
                        },
                        body: JSON.stringify(data)
                    };

                    fetch(`${apiBaseUrl}/SetSelected', options)
                        .then(function (res) {
                            if (res.ok !== true) {
                                item.Selected = !data.Parameters.state;
                            }
                        });
                }
            }
        });
    }
</script>
```


# TypeScript

Vue itself is just JavaScript. This means everything is basically anonymous. Meaning if we define a set of methods that must be implemented in Vue apps/components, the developer has no way to know they didn't implement one until it doesn't work and then they just have to figure out why.

TypeScript provides the ability to have strong-typed objects so that you can see when you didn't implement an interface fully. TypeScript is then transpiled into pure JavaScript. An example class defined in TypeScript:

```
export class ControlGroup implements IHasValidators {
    controls: Array<IControl>;

    constructor() {
        this.controls = new Array<IControl>();
    }

    getValidators(): Array<IValidator> {
        let validators: Array<IValidator> = new Array<IValidator>();

        for (let c of this.controls) {
            let cany: any = c;
            if (typeof cany.getValidators === 'function') {
                validators = validators.concat(cany.getValidators());
            }
        }

        return validators;
    }
}
```

This class defines one property, `controls` which is an array of the `IControl` interface. It defines a constructor method which initializes that property. It also implements the `IHasValidators` interface, which is the `getValidators()` method. The implementation of the `getValidators()` method simply loops through all the controls and if they also have the same method, call their method and then return the combined collection of validators.

What is nice, is if we don't define `getValidators()` or if we misspelled it, then TypeScript will complain at compile time saying that we have not implemented the `IHasValidators` interface correctly.

The syntax is also, I think, a bit friendlier when working with pure logic classes. Especially since it supports subclassing so we can more easily separate logic layers.


# Potential Issues with Vue

These are not show stoppers, but they are things that should be considered.

1. Vue is designed from the ground up to be run on Node. That doesn't mean it _only_ works on Node, but it does present some complications when looking for existing components that we can re-use.

One reason for this design is that Vue is not designed around the idea of plugins in production. By this I mean each component is essentially a plugin, but this is all at development time. Vue is meant to be compiled into a single massive JS file before being deployed to production. Part of the reason for this is that the JavaScript syntax used by Vue and it's components is not supported in all browsers. Therefore the "compile" step is also a "transpile" where it takes the more advanced language (which is far easier to code in) and transpiles it to the older JS language supported by more browsers.

2. On the fly changes. Meaning, currently if a user wants to make a small tweak to an existing block, they can just edit the `.ascx` or `.ascx.cs` file, make their change and it automatically recompiles and shows up.

Because of the above issue we either need to require that Node also be installed alongside Rock so that we can use it to "compile" the site on the fly; not allow the end-user to ever make any changes; or find a way to compile on the fly without Node.


# Potential Solutions

1. Vue does provide a "browser version" that is intended to be used without Node. The trick is getting everything wrapped together, which means using something like [RequireJS](https://requirejs.org/) to dynamically load all dependencies. This works, but because it is asynchronous to load the scripts now, the page "loads" without content and things start "popping in" one at a time. This might present a less than desirable UX so we might need to find a way to delay the rendering of the page until all the Vue pieces are ready.

2. This is a more troublesome thing to fix. So far, everything I have found that transpiles is built with JavaScript. Which means there are no native C# libraries to do it - thus it means they are very slow to run as we have to run them inside a JavaScript engine.

One solution is to use pure ES6 modules/support. This would mean dropping support for IE entirely. Recent versions of other browsers have support. This solution would of course mean we can't use TypeScript.

The second solution would be to use a local Node installation to transpile the modules as needed. But this requires us to figure out how to install Node, which could be impossible with nearly all hosting solutions.

A third solution would be to use a JavaScript engine to transpile the modules as needed (probably much slower, but doesn't require figuring out how to install Node). This is probably the best way to go, and to keep compiled (and expect developers to pre-compile) versions on disk. This would mean in normal circumstances, we would never need to re-compile anything unless the admin made changes to files themselves.


# .NET Framework or .NET Core

I actually have working examples for both. The "behind the scenes" Vue Block, which is pure logic, is the same in both cases. In the .NET Core format, that is pretty much all we need. In the .NET Framework format, there is a UserControl wrapper around it that is essentially empty except for the reference to the behind-the-scenes Vue Block class.