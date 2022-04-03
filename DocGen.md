## What is DocGen?

DocGen is a HTML generator attached to every DocObject instance. DocGen can create any generic HTML tag. In addition a DocGen instance will have access to it's DocObject Binds.

To create a generic HTML tag we can use the tags name as a function passing its `children` as the first parameter and the tags attributes as the second parameter

```js
g.h1('Hello World', {
    style: { textAlign:'center' }
}) // Compiles to <h1 style="text-align:center;" >Hello World</h1>
```

## DocGen Function Parameters
| Name| Description |
| --- | --- |
| `children` : *DocObjectHTMLLike \| Array\<string\|Node\>* | A Node, NodeList, Jquery Object, HTML String, or array of Nodes that will become the children of this object |
| `attrs` : *object* | A object containing the attributes of for this tag. The style may be supplied as a JavaScript Style Object. Any attribute that represents a HTMLElement event will be bound to this tag (onclick, etc.) |

## Accessing DocGen
Access to a DocOject's DocGen instance can be achieved in the following ways:
- Using the `g` property of an instanciated DocObject
- Using the *curried function* notation for the binds parameter when defining a DocObject
- Using the *curried function* notation for the bind function itself when defining a [Bind Function](https://github.com/MaxG-Git/DocObject/wiki/Binds#bind-function)

Using `g` property
```js
var doc = $(document.body).DocObject({
    binds:{
        this: (values, attrs, children) => doc.g.h1('Hello')
    }
})
```

Using binds parameter as curried function
 ```js
var doc = $(document.body).DocObject({
    binds: (g) => {
        return {
            this: (values, attrs, children) => g.h1('Hello')
        }
    }
})
```

Using binds function as curried function
 ```js
var doc = $(document.body).DocObject({
    binds: {
        this: HelloWorld
    }
})
const HelloWorld = (values, attrs, children) => g => g.h1('Hello')

```
