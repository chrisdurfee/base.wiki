# Advanced Layout Scaffolding in Base Framework

## Introduction
This document details the implementation of layout scaffolding in the Base framework, demonstrating the process of constructing web layouts using native JavaScript and rendering them into HTML.

## Element Definition via JavaScript Objects

Elements in Base are defined through JavaScript objects. These objects utilize key-value pairs to define HTML attributes and directives.

### Attribute Specification

Attributes are defined as properties on a JavaScript object. For instance, to create an element with a class 'page':

```javascript
{ class: 'page' }
```

This is functionally equivalent to the HTML:

```html
<div class="page"></div>
```

### Complex Attribute and Directive Configuration

Multiple attributes and directives can be included within a single element object:

```javascript
{
    class: 'page',
    click(e)
    {
        // Click event listener
    },
    text: 'This is the element text'
}
```

## Data Attributes

Data attributes in HTML should be set using string-hyphen properties in the object:

```javascript
{ 'data-id': 1 }
```

## Tag Type

The default tag is 'div'. To specify a different tag type, use the 'tag' property:

```javascript
{
    tag: 'a',
    href: 'test.com'
}
```

## Nullable Element Properties

To conditionally add properties, set the value to 'null' or 'undefined':

```javascript
{
    click: (typeof callBack !== 'function') ? null : callBack,
    mouseover: callBack // Will not add if the callback is undefined
}
```

## Event Listeners

Event listeners can be added by setting the event name in lowercase:

```javascript
{
    mousemove(e)
    {
        // Event handler
    }
}
```

## Nesting Children

Children can be nested within an element in two ways:

1. By setting a property with another layout object:

```javascript
{
    tag: 'section',
    post: {
        tag: 'article',
        class: 'post',
        title: {
            tag: 'header',
            label: {
                tag: 'h1',
                text: 'Title'
            }
        }
    }
}
```

2. Using the 'nest' or 'children' directive with an array of children:

```javascript
{
    nest: [
        { class: 'page' },
        { class: 'page' }
    ]
}
```

## Nulling Children

To conditionally add children, use 'null':

```javascript
{
    nest: [
        (addChild === true) ? { class: 'page' } : null
    ]
}
```

## Optional Props or Children

Properties or children set as undefined or null are not added to the element:

```javascript
{
    class: className, // Only added if className is set
    nest: [addChild && { class: 'page' }]
}
```

## Nesting Components

Components can be nested within others:

```javascript
class Post extends Component
{
    render()
    {
        return {
            postPage: new Page({ class: 'page' }),
            nest: [new Page({ class: 'page' })]
        };
    }
}
```

## Parent Property

Nested components receive a 'parent' property:

```javascript
// Inside a component
afterSetup()
{
    this.parent.data.get('name');
}
```

## Component Scope

Components define the scope for their nested layouts:

```javascript
class Page extends Component
{
    render()
    {
        return {
            bind: 'count',
            nest: [new ChildPage()]
        };
    }
}
```

## Scalability
To keep the codebase scalable, use Atoms to reuse elements across components:

```javascript
const Button = Atom((props, children) => ({
    tag: 'button',
    ...props,
    children
}));
```

### Illustrative Example of a Complex Layout
```javascript
class Page extends Component
{
    render()
    {
        return Section([
            Article({ class: 'post' }, [
                Header([
                    H1('Title')
                ]),
                Button({ class: 'primary' }, 'Click Me')
            ])
        ]);
    }
}
```

