
> ⚠ This page is currently in development
### Docobject.elents  : *object<string, selector>*

<br/>
DocObject's elements aims to make it easier to reference the DOM Elements that may change depending on state. 

The elements option allows you to assign keys to specific jQuery selectors to be re-used within the page. The elements object will correspond the the created DocObjects's `.elements` property.

#### jQuery Mode
```html
<body>
    <h1 id="hello">Hello World</h1>
</body>
```

```js
var obj = $(document.body).DocObject({
    elements:{
        hello:'#h1' 
    }
})

obj.elements.hello //Will Return jQuery object E.fn.init(1) [input#inp]
```


#### DOM Mode
```html
<body>
    <h1 id="hello">Hello World</h1>
</body>
```

```js
var obj = $(document.body).DocObject({
    elements:{
        hello:'#h1' 
    }
})

obj.elements.hello //Will Return NodeList [input#inp]
```

<br>

So what is the big deal? **Anytime we get an element DocObject re-selects for the element.** For a better undestanding let's see an example.
```html
<body>
    <h1 id="hello"></h1>
</body>
```
```js
const x = document.querySelectorAll('#h1');
var obj = $(document.body).DocObject({
    elements: {
        y:'#h1' 
    }
});

// ...Somewhere the #h1 gets replaced (maybe in a bind ect...) wih a new #h1 tag

x //References the old tag
obj.elements.y //References the new tag
```

<br>

## Undefined Elements

The `.elements` property will also select for passed in selectors if a selector is passed in as a key itself.

##### Using a Selector

```js
var obj = $(rootElement).DocObject({
    elements: {
    }
    //...other options
})
obj.elements['div.active'] //Will Return object E.fn.init(1) [div.active]
```

When referencing an element by id we can omit the `#` in the selector (as long as a predefined key does not share a name with the id of the element)

```html
<div id="test"></div>
```
```js
obj.elements.test //Will Return object E.fn.init(1) [div#test]
```
