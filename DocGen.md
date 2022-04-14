

DocGen is a HTML generator attached to every DocObject instance. DocGen can create any generic HTML tag. In addition a DocGen instance will have access to it's DocObject Binds.

```js
g.h1('Hello World', {
    title: 'A Title',
    style: { textAlign:'center' }
}) // returns: <h1 style="text-align:center;" title="A Title">Hello World</h1> as a DOM HTMLElement
```

To create a generic HTML tag we can use the tags name as a function passing its `children` as the first parameter and the tags attributes as the second parameter

<br>

## DocGen Function Parameters
- children
- attrs

<br>

### children : *DocObjectHTMLLike \| Array\<string\|Node\>*
A Node, NodeList, Jquery Object, HTML String, or array of Nodes that will become the children of this object
```js
g.ul([
    g.li('First'),
    g.li('Second')
]) 
```
Returns the DOM HTMLElement...
```html
 <ul>
    <li>First</li>
    <li>Second</li>
</ul>
```

<br>

### attrs
An object containing the attributes of for this tag. 
- The style may be supplied as a JavaScript Style Object. 
- Any attribute that represents a HTMLElement DOM property/event will be bound to this tag (onclick, etc.)
- Any attribute that does **not** represents a HTMLElement DOM property/event will be added to the tag's html attributes  

<br>

##### HTML Attributes
```js
g.input([], {type:'text', name:'username'})
```
Returns the DOM HTMLElement...
```html
<input type="text" name="username">
```

<br>

##### DOM Event
```js
function someFunction(){
  //...
}
g.button('Go!', {onclick:someFunction})
```
Returns the DOM HTMLElement with `someFunction` bound to the onclick event...
```html
<button>Go!</button>
```

<br>

##### Style Object
```js
g.h1('Hello World', {
    style:{
        textAlign:'center',
        color:'goldenrod'
    }
});
```
Returns the DOM HTMLElement...
```html
<h1 style="text-align: center; color: goldenrod;">Hello World</h1>
```

<br>

##### Using Non-Primitive attrs with DocObject's Bind Function
```js
let itemsArray = ['One', 'Two', 'Three'];

var obj = $(document.body).DocObject({
    binds: {
        this: (values, attrs, children) => g => g.myList([], {items:itemsArray}) //Set array attribute

        myList: (values, {items}, children) => g => {
            return g.ul(items.map(i => g.li(i))) //Retrieve array attribute
         }
    }
})
```
Returns the DOM HTMLElement...
```html
<body>
    <ul>
        <li>One</li>
        <li>Two</li>
        <li>Three</li>
    </ul>
</body>
```
> This example uses the "this" bind to bind into the DocObject's root element. Read more about this [here](https://).

<br>

## Accessing DocGen
Access to a DocOject's DocGen instance can be achieved in the following ways:
- Using the `g` property of an instanciated DocObject
- Using the *curried function* notation for the binds parameter when defining a DocObject
- Using the *curried function* notation for the bind function itself when defining a [Bind Function](https://github.com/MaxG-Git/DocObject/wiki/Binds#bind-function)

##### Using `g` property
```js
var doc = $(document.body).DocObject({
    binds:{
        this: (values, attrs, children) => doc.g.h1('Hello')
    }
})
```
```js
$(document.body).DocObject({
    binds:{
        this: function(values, attrs, children) {
            // Can use "this" keyword to access current DocObject (not with arrow function) in bind function
            return this.g.h1('Hello')
        } 
    }
})
```

##### Using binds parameter as curried function

 ```js
var doc = $(document.body).DocObject({
    binds: (g) => {
        return {
            this: (values, attrs, children) => g.h1('Hello')
        }
    }
})
```

##### Using binds function as curried function

 ```js
var doc = $(document.body).DocObject({
    binds: {
        this: HelloWorld
    }
})
const HelloWorld = (values, attrs, children) => g => g.h1('Hello')
```
