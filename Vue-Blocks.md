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

1. Vue is designed from the ground up to be run on Node. That doesn't mean it _only_ works on Node, but it does present some complications when looking for existing components that we can re-use. To summarize the problem here, normally you run a "webpack" which compiles all your JavaScript into a single `app.js` file, with all dependencies included. We don't really have that option.

2. On the fly changes. Meaning, currently if a user wants to make a small tweak to an existing block, they can just edit the `.ascx` or `.ascx.cs` file, make their change and it automatically recompiles and shows up. If we use pure JavaScript, this won't be a problem. They can just edit the JS and make their changes. If we go the route of TypeScript, we would need a way to transpile on the fly if there are changes.


# Potential Solutions

1. Vue does provide a "browser version" that is intended to be used without Node. The trick is getting everything wrapped together, which means using something like [RequireJS](https://requirejs.org/) to dynamically load all dependencies. This works, but because it is asynchronous to load the scripts now, the page "loads" without content and things start "popping in" one at a time. This might present a less than desirable UX so we might need to find a way to delay the rendering of the page until all the Vue pieces are ready. This isn't a big issue, it just means we have to make sure we are using 3rd party JS modules compatible with AMD (asynchronous module definition) or UMD (universal module definition).

2. This is a more troublesome thing to fix. So far, everything I have found that transpiles TypeScript is built with JavaScript. Which means there are no native C# libraries to do it - thus it means they are very slow to run as we have to run them inside a JavaScript engine. So if we want to use TypeScript, I believe the solution would be to include a TypeScript transpiler that is run from inside a JavaScript engine on the server and cache the results to disk as their `.js` counterpart. Then we only need the slow transpile when the user actually changes something. Developers would be expected to pre-transpile their code ahead of time. One caveat of this, is that it would be difficult (not impossible) to find a way to pre-transpile the `.vue` files since they contain both HTML and JavaScript/TypeScript in a single file.


# .NET Framework or .NET Core

I actually have working examples for both. The "behind the scenes" Vue Block, which is pure logic, is the same in both cases. In the .NET Core format, that is pretty much all we need. In the .NET Framework format, there is a UserControl wrapper around it that is essentially empty except for the reference to the behind-the-scenes Vue Block class.