> ⚠ This page is currently in development


### Docobject.values  : *object<string, any>*

<br/>

The values option will determine the initial value of the `values` object associated with the given DocObject. When a DocObject's value is updated the following process will take place:

1. The DocObject will run all render functions that include dependencies in common with the value change.
2. The DocObject will re-render all binds traversing from the root object down the DOM tree.

```js
values: {
    someValue:1
    anotherValue: {a:1, b:'Two'}
},
```

#### Updating Values

To Update a DocObject's values you must **set the value property itself!**

Will Trigger Binds and Render:

```js
docObj.values.someValue = 2
//or
docObj.values.anotherValue = {...docObj.values.anotherValue, a:3}
```

Will **NOT** Trigger Binds and Render:

```js
docObj.values.anotherValue.a = 3
```