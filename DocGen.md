## What is DocGen?

DocGen is a HTML generator attached to every DocObject instance. DocGen can create any generic HTML tag. In addition a DocGen instance will have access to it's DocObject Binds.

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
    binds: (g) => {
        return {
            this: HelloWorld
        }
    }
})
const HelloWorld = (values, attrs, children) => g => g.h1('Hello')

```
