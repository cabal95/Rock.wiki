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


# Language: JavaScript or TypeScript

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

The discussion of JavaScript vs TypeScript really comes down to a preference and ability to transpile the TypeScript into JavaScript. Usually this is done before the application is deployed. We may not have that ability. Or rather, if we required people pre-compile their plugins into JavaScript from TypeScript, the syntax is a bit unwieldy for the average admin to just go in and tweak if they need to.


# Methods of loading

## Single App File

Vue itself is meant to be used with node and a web packer that generates a single giant JavaScript file with the entire application, all required components and all library dependencies wrapped into a single file. While it might be possible to do that with Rock, it isn't ideal. Even if we could pull it off it would mean a single small change to an existing JavaScript file would require the "main app" file to be repackaged and re-downloaded by all clients. So instead of having to send a new 4Kb file we would have to send a new 1.4MB file (or larger).

## Synchronous Loading

This method requires that all dependencies and components by loaded in synchronous `<script src=".."></script>` tags. Once all the dependencies are loaded we can then insert the logic required to start the application for each block.

### Benefits

* Page loads "all at once" rather than partially loading and then having pieces pop in one at a time.

### Deficiencies

* Modularization is not more difficult.
* Initial page load is slower since all scripts must fully load an execute before anything can be displayed.
* C# code must be used to ensure all dependencies are registered before the script itself is registered.
* All dependencies are locked in at a single version. Two blocks on the same page cannot use two different versions of the same library.

### Asynchronous Loading

This method/concept uses the ideas of modules. Each module is loaded in an isolated manner.

Benefits:

* Each module is isolated. Different versions of the same module can be loaded by different blocks. For example, if Rock ships with Axios-0.18 and a block needs Axios-0.19, it can ship it's own axios-0.19 version and use that as a dependency without conflicting with the one that ships with Rock. One block can use Axios-0.18 and another block on the same page can use Axios-0.19 without problems.
* The module/application JS code is in charge of defining it's own dependencies, this means no C# code is required to make sure the `<script>` has already been loaded.
* Sub-dependencies are taken care of for the block. If a block requires Axios-0.18 then it only needs to import Axios-0.18. If Axios-0.18 requires additional dependencies, those will automatically be loaded without the block needing to know about it.
* Initial page loads faster.
* Blocks can be written in a more modular fashion.

Deficiencies:

* Each block loads asynchronously, so they may "pop up" on screen at different times.
* Pure-JavaScript syntax for developing a module is a little complex.
* Potentially bigger learning curve for developers to build proper modules.


# .NET Framework or .NET Core

I actually have working code for both. The "behind the scenes" Vue Block, which is pure logic, is the same in both cases. In the .NET Core format, that is pretty much all we need. In the .NET Framework format, there is a UserControl wrapper around it that is essentially empty except for the reference to the behind-the-scenes Vue Block class.