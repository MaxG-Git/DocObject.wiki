
## What is a bind?

Binds allow for adding custom functionality to HTML elements and is the core for managing DOM updates using DocObject. A Bind's `host tag` will run its designated `bind function` each time it's parent DocObject value is updated and re-render.

* A [Bind Function](https://github.com/MaxG-Git/DocObject/wiki/Binds#bind-function) defined in the `binds` object when instantiating a DocObject.
* A [Host Tag](https://github.com/MaxG-Git/DocObject/wiki/Binds#host-tag) in the desired location of the bind (where to render this bind)

```js
function(values, attributes, children){
     return '<div> HTML Like Value </div>';
}
```


<br>

## Bind Function

 A Bind function is a normal JavaScript function that...
Takes the following three parameters in their respective order:

| Name| Description |
| --- | --- |
| `values` : *object* | The current values of the DocObject |
| `attrs` : *object* | A object containing the attributes of the `host tag` |
| `children` : *Array\<Node\>* | An array of the child nodes within the `host tag` *This can be interpolated into a string and will convert to html automatically* |

Returns **One** the following:

  * An HTML string to be bound to the `host tag`
  * An HTMLElement (DOM) to be bound to the `host tag`
  * A one dimensional array containing HTML strings and/or HTMLElements to be bound **inside** the `host tag` ***Can only be used with the** `d-bind-in` host tag.

In the following snippet we can see the definition of a Bind Function

```js
var docObj = $(rootElement).DocObject({
    binds:{
        helloWorld : (values, attrs, children) => `<div> Hello ${children} World </div>`,
    }
    //...other options
})
```
<br>

## Host Tag

The host tag is an HTML tag that is designated to a bind function. A host tag can be defined in the following three ways:

1. Using the shipped `d-bind` tag and setting a `to` attribute to the respective bind function
2. Using any HTML tag and setting the `d-bind` attribute to the respective bind function
3. Using any HTML tag and setting the `d-bind-in` attribute to the respective bind function

> Unlike `d-bind` host tags which completely replaces the host tag upon render, the `d-bind-in` host tag inserts the bind inside the host tag. 

The following examples shows all three implementations of a host tag:

```html
<!-- 1 (d-bind tag) Binding tag to helloWorld bind function -->
<d-bind to="helloWorld">
</d-bind>

<!-- 2 (d-bind tag) Binding tag to helloWorld bind function -->
<span d-bind="helloWorld">
</span>

<!-- 3 (d-bind-in tag) Binding inside tag to helloWorld bind function -->
<span d-bind-in="helloWorld">
</span>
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

var docObj = $(document.body).DocObject({
    binds:{
        helloWorld
    }
})
</script>
```

Compiles too...

```html
<body>
    <div d-bind="helloWorld">
        Hello <h1>Beautiful</h1> World
    </div>
</body>
```

## Binding DocObject's Root Element

You may bind DocObjects root element by including a bind to the `this` keyword

```js
 var doc = Doc.obj(document.body, {
        binds : {
            this : () => '<h1>Hello World</h1>', 
        },
    });
```