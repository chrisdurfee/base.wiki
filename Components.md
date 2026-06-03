# Components Documentation

## Reusable Layouts

### Overview
Components are encapsulated layouts integrating both presentation and functionality. Utilizing a class-based design, they allow for multiple instances of the same component within a single application.

### Extensible Components
Components are designed to be extensible, supporting layering with abstract types to efficiently reduce code duplication.

```javascript
import { Component } from "@base-framework/base";

class Page extends Component
{
    render()
    {
        return Div([
            SecondaryButton({ text: 'Click Me' })
        ]);
    }
}
```
## Component Nesting
Components can be nested within other components, allowing for complex layouts with multiple layers of components.

```javascript
import { Component } from "@base-framework/base";

class Page extends Component
{
    render()
    {
        return Div([
            new BlogArticle(),
        ]);
    }
}
```

## Property Injection

### Methodology
For configuration, components utilize a "props" object in their constructor, structured as key-value pairs. These properties are accessible within the component.

```javascript
// Customizable property name
const page = new Page({ key: 'value' });
```

The 'key' in this instance is directly accessible within the component.

```javascript
class Page extends Component
{
    render()
    {
        // Renders a div with a class name based on 'key' value
        return { class: this.key };
    }
}
```
A "props" object and a children array can be passed to the constructor of the component. They should be passed in the order of "props" first and then the children array. Components also allow the "props" object to be omitted and only pass children array.

```javascript

// props only
new Page({class: 'text'});

// array child only
new Page([
    Div('test')
]);

// props and array children
new Page({class: 'text'}, [
    Div('test'),
    Div('test')
]);
```

The props and children can be accessible within the component.

```javascript
class Page extends Component
{
    render()
    {
        // Renders a div with a class name based on 'key' value
        return {
            class: this.key,
            children: this.children
        };
    }
}
```

## Native Rendering

### Design Principle
Components use JavaScript object literals for layout markup, eliminating the need for a build or compile process.

### Component Creation
There are multiple approaches to create a component, including extending the `Component` class, using functions, or the Jot API.

## Jot Shorthand Components

### Introduction
Jot is an API simplifying component creation, usable for both stateless and state components.

## Component Types

### Stateless Components
Stateless components, ideal for simple layouts with minimal functionality, are lightweight yet reusable.

#### Stateless Arrow Function
Utilizes an arrow function with function props, accessible via the "props" parameter.

```javascript
const Item = (props) => ({
    class: 'page',
    text: props.text
});
```

#### Stateless Jot without Props
Uses Jot shorthand without props.

```javascript
const ItemJot = Jot({ class: 'page' });
```

#### Stateless Jot with Props
Employs Jot shorthand with props access.

```javascript
const ItemJotObject = Jot(
{
    render()
    {
        return { class: 'page', text: this.text };
    }
});
```

### State Components
State components, using the Jot API, can access component properties.

```javascript
const JotComponent = Jot(
{
    state:
    {
        fullscreen: true
    },

    render()
    {
        return {
            class: 'page',
            text: this.text
        };
    }
});
```

### Lifecycle and Event Methods
Jot API supports lifecycle and event methods with shorthand aliases.

## Component Lifecycle

### Lifecycle Stages
Components undergo creation, setup, rendering, and destruction, with methods corresponding to each lifecycle stage.

```javascript
class Page extends Component
{
    onCreated() { /* constructor actions */ }
    beforeSetup() { /* pre-render actions */ }
    afterSetup() { /* post-setup actions */ }
    beforeDestroy() { /* pre-destruction cleanup */ }
}
```

## Remote Events

### Event Handling
To handle external events, override the "setupEvents" method. These will be automatically added when the component is rendered
and will be removed when the component is destroyed.

```javascript
setupEvents()
{
    return [
        // Format: [event, element, callback, capture]
        ['event-name', element, (e) => {}, false]
    ];
}
```

## Parent Accessing
The component can access it's parent component by calling the "parent" property.

```javascript
class Page extends Component
{
    render()
    {
        return Div([
            SecondaryButton({
                click: (e) =>
                {
                    // Access the parent component
                    this.parent.method();
                }
            })
        ]);
    }
}
```

## Component Data
Components can have a "Data" source added to share bindable data with it and it's direct atoms. The data source can be set in the "setData" method.

```javascript
class Page extends Component
{
    setData()
    {
        return new Data({
            count: 0
        });
    }
}
```

The data source can be accessed within the component. It should always be set the the "data" property.

```javascript
class Page extends Component
{
    render()
    {
        return Div([
            SecondaryButton({
                label: this.data.count
            })
        ]);
    }
}

/**
 * Deep data nesting is supported.
 */
class Page extends Component
{
    setData()
    {
        /**
         * This data can support deep nesting.
         */
        return new Data({
            count: 0,
            user: {
                name: 'John Doe',
                age: 30,
            }
        });
    }

    render()
    {
        return Div([
            Div(this.data.user.name),
        ]);
    }
}
```

## Component Scope

### Scope Management
Components create a scope shared with nested atoms, with nested components establishing a new scope. Any data, states, routes, or context are shared within the scope.

```javascript
class Page extends Component
{
    setData()
    {
        return new Data({
            count: 0
        });
    },

    render()
    {
        return Div([
            SecondaryButton({
                // This atom will bind to the parent components data count property.
                bind: 'count',
            })
        ]);
    }
}
```

## Component State

### State Management
Components can have states, with a method to declare these states.

```javascript
setupStates()
{
    return {
        count: 0,
        name: 'John Doe',
    }; // Adds a bindable state property
}

/**
 * If you want to perform an action when the state chnages, a callBack can be added.
 */
setupStates()
{
    return {
        count: {
            state: 0,
            callBack: (value) =>
            {
                console.log('Count changed to: ', value);
            }
        }
    };
}
```

Components can listen to other components' state by using the remotes property.

```javascript
setupStates()
{
    return {
        count: {
            state: 0,

            /**
             * This will listen to the parent component state count and set the value to the child
             * state.
             *
             * This is bi-directional, meaning if the parent or child state changes, both statse will
             * be synced.
             */
            remotes: [
                {
                    count: null, // this will accept the parents count state as the default
                    active: true, // this will bind to the parents active state and set to true
                    id: this.parnent.getId() // this will bind to the parent component state count
                },

                /**
                 * more remote states can be added.
                 */
                {
                    authed: false,
                    id: this.parent.parent.getId()
                }
            ]
        }
    };
}
```

## Context Management

### Adding Context
Sharing data between components and atoms can be achieved through a "context" object that is shared across all nested components and atoms, avoiding prop-drilling. The context is set in the parent component using the `setContext` method, which returns an object containing the data to be shared.

```javascript
/**
 * Sets the context data for the component.
 *
 * @param {Object} context - The parent context object.
 * @returns {Object} - The context data to be shared.
 */
setContext(context)
{
    return { data: new Data() };
}
```

### Adding Context
A child component can add additional keys to the current context without overriding the context by setting an "addContext" method. The new branch is set by the key name and will automatically be removed from the context when the child component is removed.

```javascript
/**
 * Adds a branch to the current context.
 *
 * @param {object|null} context The current context if set
 * @return {Array<any>}
*/
addContext(context)
{
    return ['exampleName', {
        data: Data()
    }];
}

/**
 * Example to use the added context in the child component.
 */
afterSetup()
{
    this.context.exampleName.data.title = 'Page';
}

```

### Context Usage
Child components can access the context object by calling `this.context` in any method. Atoms can use the "context" directive to access the context. Bindable data can be watched by using the \[\[contextPropName\]\] on any attribute on an element. Atoms can also access the context directly by using the `context` property on the parent parameter in their event handlers.

```javascript
import { Atom, Component } from "@base-framework/base";
import { Div, Label, Input } from "@base-framework/atoms";

/**
 * Parent component example with context.
 *
 * This component will set the context data that can be accessed by the child components and atoms.
 *
 * @class
 */
class Item extends Component
{
    /**
     * This method sets the context data that can be accessed by the child components and atoms.
     * The context data is shared across all nested components and atoms.
     *
     * @param {object} context - The parent context object.
     * @returns {object} - The context data to be shared.
     */
    setContext(context)
    {
        return {
            data: new Data({
                user: {
                    firstName: 'John',
                    lastName: 'Smith',
                    age: 30,
                    phones: [
                        { number: '555-456-7890', type: 'home' },
                        { number: '555-654-3210', type: 'work' }
                    ],
                    status: 'active'
                }
            })
        };
    }

    /**
     * Renders the component with the child component that access the context data.
     *
     *  @returns {object} - The layout to render.
     */
    render()
    {
        /**
         * The component can access the context user directly or through atoms.
         */
        return Div({
            class: 'item [[user.status]]', // sets the status class based on the context user data that will update automatically if changed
        }, [
            new Item(), // child component that will access the context
        ]);
    }
}

/**
 * Child component example that accesses the context data.
 *
 * @class
 */
class Item extends Component
{
    /**
     * Renders the component with the child atoms that access the context data.
     *
     * @returns {object} - The layout to render.
     */
    render()
    {
        return Div([
            NameLabel(),
            NameInput()
        ]);
    }

    afterSetup()
    {
        this.context.data.user.firstName = 'Jane'; // updates the context user first name
    }
}

/**
 * Atoms can access the context data using the "context" directive or by watching or binding to [[contextPropName]].
 */

/**
 * Context directive example.
 *
 * @param {Object} props - The properties passed to the atom.
 * @returns {Object} - The atom object with the input element.
 */
const UserStatus = Atom((props) => (
    Div({
        /**
         * Context directive to access the context data.
         *
         * @param {Object} context - The context object found on the parent component.
         * @returns {Object} - The attributes to be applied to the element.
         */
        context(context)
        {
            return {
                class: `${context.data.user.status}`, // accesses the context user status
            };
        }
    })
));

/**
 * Label example that uses the context to watch the user first and last name.
 *
 * @param {Object} props - The properties passed to the atom.
 * @returns {Object} - The atom object with the label element.
 */
const NameLabel = Atom((props) => (
    Label('[[user.firstName]] [[user.lastName]]') // watches the context user first and last name and changes automatically if updated
));

/**
 * Input example that uses the context to bind the user first name.
 *
 * @param {Object} props - The properties passed to the atom.
 * @returns {Object} - The atom object with the input element.
 */
const NameInput = Atom((props) => (
    Input({
        bind: 'user.firstName', // binds to the context user first name bi-directionally

        /**
         * Handles the change event for the input element.
         *
         * @param {Event} e - The change event.
         * @param {Object} context - The context object found on the parent component.
         * @returns {void}
         */
        change: (e, { context }) =>
        {
            // Access the context data
            const user = context.context.data.user;
            console.log(user);
        }
    })
));
```

## Rendering Components

### Standard Render
For rendering on either the browser or server, instantiate the component and pass it to the base builder's render method.

```javascript
const item = new ItemJot();
Builder.render(item, document.body);

/**
 * If the component is a child of another component, the parent component should be passed as the
 * third argument.
 */
const parentComponent = new ParentComponent();
const item = new ItemJot();
Builder.render(item, document.body, parentComponent);
```
