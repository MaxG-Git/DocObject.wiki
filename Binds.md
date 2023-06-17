

### Docobject.bind  : *object<string, DocObjectBindFunction>*

<br/>
Binds allow for adding custom functionality to HTML elements and is the core for managing DOM updates using DocObject. A Bind's `host tag` will run its designated `bind function` each time it's parent DocObject value is updated and re-render.

* A [Bind Function](https://github.com/MaxG-Git/DocObject/wiki/Binds#bind-function) defined in the `binds` object when instantiating a DocObject.
* A [Host Tag](https://github.com/MaxG-Git/DocObject/wiki/Binds#host-tag) in the desired location of the bind (where to render this bind)

```js
 const bindFunction = (
     values, // Values Object 
     attrs,  //Attributes Objects
     children //Child Node Array
     ) => function(g) { //Curried function gets DocGen (Optional)
    return g.h1('Hello World'); //Return Node/Node List, HTML String
}
```

<br>

## Bind Function - *DocObjectBindFunction*

Bind functions are functions that output html and update based on a DocObject's value state. Any time a DocObject's values are updated all binds within the DocObject's scope will rebind.


### Arguments
- [values](https://github.com/MaxG-Git/DocObject/wiki/Binds#values---object)
- [attrs](https://github.com/MaxG-Git/DocObject/wiki/Binds#attrs--object)
- [children](https://github.com/MaxG-Git/DocObject/wiki/Binds#children--arraynode--jquerychildnode)


### values  : *object*
The current values of the DocObject

```js
var obj = $(document.body).DocObject({
    values : {
        count: 1
    }
    binds:{
        currentCount: (values , attrs, children) => {
            const { count } = values;
            return `<h1>${count}</h1>`;
        }
    }
})
```

Will render to...

```html
<h1 d-bind="currentCount">1</h1>
```

> The Above example will re-bind anytime that `obj.values.count` is updated.


<br/>

### attrs : *object*
A object containing the attributes of the `host tag`

```html
<body>
    <d-bind to="echoAttr" message="Hello World"></d-bind>
</body>
```

```js
var obj = $(document.body).DocObject({
    binds : {
        echoAttr: (values , { message }, children) => `<h1>${message}</h1>` 
    }
})
```

Will render to...

```html
<h1 d-bind="echoAttr">Hello World</h1>
```

> You may pass "Non-Primitive" types (objects, arrays, etc.) as attrs using the DocObject's DocGen. See DocGen attributes [here](https://github.com/MaxG-Git/DocObject/wiki/DocGen#attrs) for more details

<br/>

### children : *Array\<Node\> | JQuery\<ChildNode[]\>*
An array of the child nodes or jQuery Object within the `host tag` *This can be interpolated into a string and will convert to html automatically*

The type of this argument will depend on the `isQuery` setting set during the construction of the DocObject instance. This can be manually set in the options of the DocObject.

> `isJQuery` is set to `false` when using the `Doc.obj` method for construction and versly set to `true` when using the `$().DocObject()` method for construction.



```html
<body>
    <d-bind to="helloWorld">
        <strong>Beautiful</strong>
    </d-bind>
</body>
```

```js
// With jQuery Mode
var obj = $(document.body).DocObject({
    binds :  {
        helloWorld: (values, attrs, children) => {
            // children is a jQuery Object 
            return `<div> Hello ${children} World </div>`;
        }
    }
});

// Without jQuery Mode
var obj = Doc.obj(document.body, {
    binds :  {
        helloWorld: (values, attrs, children) => {
            // children is a Array of Nodes
            return `<div> Hello ${children} World </div>`;
        }
    }
});

```

Will render to...

```html
<body>
    <div d-bind="helloWorld">
        Hello <strong>Beautiful</strong> World
    </div>
</body>
```

<br>

### return value

Returns **One** the following:

* An HTML string to be bound to the `host tag`
* An HTMLElement (DOM) to be bound to the `host tag`
* A one dimensional array containing HTML strings and/or HTMLElements to be bound **inside** the `host tag` ***Can only be used with the** `d-bind-in` host tag.

<br>

## Host Tag

The host tag is an HTML tag that is designated to a bind function. A host tag can be defined in the following ways:

* [d-bind Tag](https://github.com/MaxG-Git/DocObject/wiki/Binds#d-bind-tag)
* [d-bind Attribute](https://github.com/MaxG-Git/DocObject/wiki/Binds#d-bind-attribute)
* [d-bind-in Attribute](https://github.com/MaxG-Git/DocObject/wiki/Binds#d-bind-in-attribute)
* [DocGen Method *(Allows for non primitive attributes)*](https://github.com/MaxG-Git/DocObject/wiki/Binds#docgen)

<br>

### d-bind Tag
To use the shipped `d-bind` tag, set a `to` attribute with a value of the respective bind function. The bind function must return a single node. The returned node will replace the `host tag`.
```html
 <d-bind to="helloWorld"></d-bind> <!-- Tag Will be replaced by Bind -->
```

<br>

### d-bind Attribute
To use the `d-bind` attribute, add the `d-bind` attribute with a value of the respective bind function. The bind function must return a single node. The returned node will replace the `host tag`.
```html
<span d-bind="helloWorld"></span> <!-- Tag Will be replaced by Bind -->
```

<br>

### d-bind-in Attribute
To use the `d-bind-in` attribute, add the `d-bind-in` attribute with a value of the respective bind function. The bind function can return a single node **or an array of nodes.** The returned node(s) will be placed inside `host tag`.
```html
<div d-bind-in="helloWorld">
    <!-- Node or NodeList Will be placed inside tag  -->
</div>  
```

> Unlike `d-bind` host tags which completely replaces the host tag upon render, the `d-bind-in` host tag inserts the bind inside the host tag.

<br>

### DocGen
Using the DocObject's associated [DocGen](/MaxG-Git/DocObject/wiki/DocGen) instance we can access the bind directly using the binds name. The DocObject's associated [DocGen](/MaxG-Git/DocObject/wiki/DocGen) can be accessed through [curried notation](https://medium.com/javascript-scene/curry-and-function-composition-2c208d774983)

```html
<body>
   <d-bind to="bindFunctionA"><d-bind/>
</body>
```
```js
var obj = $(document.body).DocObject({
    binds : {
        bindFunctionA: (values, attrs, children) => g => {
            return g.bindFunctionB() //Returns: <h1>From B</h1>
        },
        bindFunctionB: (values, attrs, children) => g => {
            return '<h1>From B</h1>';
        },
    }
});
```

Will render to...

```html
<body>
   <h1 d-bind="bindFunctionA">From B</h1>
</body>
```

<br>


## Combining Bind Functions and Host Tags

In the previous example we saw the definition of a host tag and its respective bind function. We can better visualize this by combing the two. In this combined example we will define the bind function outside of the DocObject instantiation and pass it in as a variable.

```html
<body>
    <d-bind to="helloWorld">
        <h1>Beautiful</h1>
    </d-bind>
</body>
<script>
function helloWorld (values, attrs, children) {
    return `<div> Hello ${children} World </div>`;
}

var obj = $(document.body).DocObject({
    binds : {
        helloWorld
    }
})
</script>
```

Will render to...

```html
<body>
    <div d-bind="helloWorld">
        Hello <h1>Beautiful</h1> World
    </div>
</body>
```

<br>

## Binding DocObject's Root Element

You may bind DocObjects root element by including a bind to the `this` keyword. This acts as a `d-bind-in` Tag and inserts the bind within the root element itself.
```html
<body>
</body>
```
```js
 var obj = Doc.obj(document.body, {
        binds: {
            this : () => '<h1>Hello World</h1>', 
        },
    });
```

Will render to...

```html
<body>
   <h1>Hello World</h1>
</body>
```