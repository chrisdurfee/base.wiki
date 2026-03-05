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
Jot and Pod APIs support lifecycle and event methods with shorthand aliases for cleaner, more concise code.

### Shorthand Method Aliases
The following shorthand methods are available for use with Jot and Pod:

| Shorthand | Full Method Name | Purpose |
|-----------|-----------------|---------|
| `created` | `onCreated` | Called when component is instantiated |
| `setStates` or `state` | `setupStates` | Define component states |
| `events` | `setupEvents` | Setup event listeners |
| `before` | `beforeSetup` | Called before component setup |
| `render` | `render` | Define component layout |
| `after` | `afterSetup` | Called after component is rendered |
| `destroy` | `beforeDestroy` | Called before component is destroyed |

### Using Shorthand Methods with Jot

```javascript
const Counter = Jot({
    // Shorthand: state instead of setupStates
    state: {
        count: 0
    },

    // Shorthand: created instead of onCreated
    created() {
        console.log('Counter created');
    },

    // Shorthand: before instead of beforeSetup
    before() {
        console.log('About to setup');
    },

    // Standard render method
    render() {
        return Div([
            Button({
                text: `Count: [[count]]`,
                click: () => this.state.increment('count')
            })
        ]);
    },

    // Shorthand: after instead of afterSetup
    after() {
        console.log('Setup complete');
    },

    // Shorthand: destroy instead of beforeDestroy
    destroy() {
        console.log('Cleaning up');
    }
});
```

### Using Shorthand Methods with Pod

Pod allows you to pass methods via a proxy object:

```javascript
const Counter = Pod((setup) => {
    // Define methods on the proxy
    setup.created = () => {
        console.log('Counter created');
    };

    setup.state = {
        count: 0
    };

    setup.before = () => {
        console.log('About to setup');
    };

    setup.after = () => {
        console.log('Setup complete');
    };

    // Return the render function
    return () => Div([
        Button({
            text: `Count: [[count]]`,
            click: () => setup.state.increment('count')
        })
    ]);
});
```

## Hybrid Atoms
In base 3.5 and later, atoms can be created as hybrid atoms that combine the simplicity of atoms with the power of components. These atoms get wrapped in a component automatically and can have their own state or data.

The children of the hybrid atom inherit the scope of the hybrid atom component. The parent proprety of the hybrid atom will point to the hybrid atom component instance.

```javascript
import { Atom, OnState, IfState, On, If, Div } from "@base-framework/atoms";
import { State, Data } from "@base-framework/base";
import { UnresolveButton, ResolveButton } from "@components/atoms";

/**
 * this will convert the layout to it's own component
 * and assign the scope to the state.
 *
 * the state will only be local state for this component.
 */
export const ResultButtons = ({ id, resolved }) =>
{
	const state = State({
		resolved
	});

	return Div({ state }, [
		OnState('resolved', (resolved) => resolved === 1
		? UnresolveButton({ id })
		: ResolveButton({ id })),

		IfState('resolved', 1, () => UnresolveButton({ id }))
	])
};

/**
 * this will convert the layout to it's own component
 * and assign the scope to the data.
 */
export const ResultButton = ({ id, resolved }) =>
{
	const data = new Data({
		resolved
	});

	return Div({ data }, [
		On('resolved', (resolved) => resolved === 1
		? UnresolveButton({ id })
		: ResolveButton({ id })),

		If('resolved', 1, () => UnresolveButton({ id }))
	])
};

/**
 * Hybrid atoms can have custom methods added to the component. The methods will be added to the component instance.
 */
export const ResultButton = ({ id, resolved }) =>
{
	const data = new Data({
		resolved
	});

	return Div({
            data,

            // Custom methods can be added to the component instance
            methods: {
                toggleResolved: () => data.set('resolved', data.get('resolved') === 1 ? 0 : 1)
            }
        }, [
		On('resolved', (resolved) => resolved === 1
		? UnresolveButton({ id })
		: ResolveButton({ id })),

		If('resolved', 1, () => UnresolveButton({ id }))
	])
};

```

## Component Lifecycle

### Lifecycle Stages
Components undergo creation, setup, rendering, and destruction, with methods corresponding to each lifecycle stage.

```javascript
class Page extends Component
{
    onCreated() { /* Called when component instance is created */ }
    beforeSetup() { /* Called before component renders and sets up */ }
    afterSetup() { /* Called after component is rendered and setup complete */ }
    beforeDestroy() { /* Called before component is destroyed */ }
}
```

### Complete Lifecycle Order
1. **constructor** - Component instance created
2. **onCreated()** - Custom initialization logic
3. **setData()** - Data source initialization (if defined)
4. **setupContext()** - Context setup
5. **setupStates()** - State initialization
6. **beforeSetup()** - Pre-render setup
7. **render()** - Layout creation
8. **afterLayout()** - Post-render processing
9. **setupEvents()** - Event binding
10. **afterSetup()** - Final setup complete
11. **beforeDestroy()** - Cleanup before removal

## Component Helper Methods

### Array Mapping with map()
The `map()` method simplifies array iteration for creating multiple elements:

```javascript
class Page extends Component
{
    setData()
    {
        return new Data({
            items: ['Apple', 'Banana', 'Cherry']
        });
    }

    render()
    {
        return Div([
            // Maps array items to list items
            ...this.map(this.data.items, (item, index) =>
                Div({ class: 'item' }, item)
            )
        ]);
    }
}
```

### Unique IDs with getId()
The `getId()` method generates unique IDs for elements within a component:

```javascript
class Page extends Component
{
    render()
    {
        return Div([
            // Generates ID like: cp-0-button
            Button({ id: this.getId('button') }),

            // Generates component root ID like: cp-0
            Div({ id: this.getId() })
        ]);
    }
}
```

### Property Declaration with declareProps()
Use `declareProps()` to set default values for component properties before props are applied:

```javascript
class Page extends Component
{
    declareProps()
    {
        // Set default values
        this.title = 'Default Title';
        this.theme = 'light';
        this.showHeader = true;
    }

    render()
    {
        return Div([
            this.if(this.showHeader,
                Header({ text: this.title, class: this.theme })
            )
        ]);
    }
}

// Usage: passed props override defaults
const page = new Page({ title: 'Custom Title', theme: 'dark' });
```

### Context Management
Components can set and access context for nested children:

```javascript
class ParentComponent extends Component
{
    setContext(parentContext)
    {
        // Replace parent context entirely
        return {
            theme: 'dark',
            locale: 'en-US'
        };
    }

    addContext(parentContext)
    {
        // Add branch to parent context
        return ['myBranch', { customValue: 'data' }];
    }

    getContext()
    {
        // Access current context
        return this.context;
    }
}

class ChildComponent extends Component
{
    render()
    {
        // Access parent context
        const theme = this.context.theme;
        return Div({ class: theme });
    }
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
Components can have states accessed via `this.state`. States are managed by the StateTracker and provide reactive updates throughout the application.

### Defining States with setupStates()

```javascript
class Counter extends Component
{
    setupStates()
    {
        return {
            // Simple state with initial value
            count: 0,
            name: 'John Doe',
            isActive: true
        };
    }

    render()
    {
        return Div([
            // Access state values
            Span(`Count: ${this.state.count}`),
            Button({
                text: 'Increment',
                click: () => this.state.increment('count')
            })
        ]);
    }
}
```

### State with Callbacks
Execute custom logic when state changes:

```javascript
setupStates()
{
    return {
        count: {
            state: 0,
            callBack: (newValue, oldValue) =>
            {
                console.log(`Count changed from ${oldValue} to ${newValue}`);

                // Perform side effects
                if (newValue > 10) {
                    this.state.set('warning', true);
                }
            }
        }
    };
}
```

### State Methods
The state object provides several helper methods:

```javascript
// Set a value
this.state.set('count', 10);

// Get a value
const count = this.state.get('count');

// Increment numeric value
this.state.increment('count'); // adds 1
this.state.increment('count', 5); // adds 5

// Decrement numeric value
this.state.decrement('count'); // subtracts 1
this.state.decrement('count', 3); // subtracts 3

// Toggle boolean value
this.state.toggle('isActive');

// Batch update multiple states
this.state.set({
    count: 0,
    name: 'Jane',
    isActive: false
});

// Delete a state
this.state.delete('count');
```

### Remote States (Cross-Component State Sync)
Components can listen to and sync with other component states using the `remotes` property. This creates bi-directional synchronization between component states.

```javascript
class ChildComponent extends Component
{
    setupStates()
    {
        return {
            count: {
                state: 0,
                remotes: [
                    {
                        // Sync with parent's 'count' state, null means accept any initial value
                        count: null,

                        // Sync with parent's 'active' state, set default to true
                        active: true,

                        // Specify which component's state to sync with
                        id: this.parent.id
                    }
                ]
            }
        };
    }
}
```

### Remote State Configuration
- **Property name** (e.g., `count`): The state property name to sync with
- **Value**: Default value if the remote state doesn't exist (use `null` to accept remote value)
- **id**: Target component's state ID (use `this.parent.id` for parent component)

When synced, changes in either component's state will update the other automatically.

### Adding States Dynamically
States can be added after component initialization using `addState()`:

```javascript
class Page extends Component
{
    afterSetup()
    {
        // Add new states after component setup
        this.addState({
            newCount: 5,
            newFlag: {
                state: true,
                callBack: (value) => console.log('Flag changed:', value)
            }
        });
    }
}
```

### Custom State Target ID
Override the default state target ID to share states across specific components:

```javascript
class Page extends Component
{
    constructor(...args)
    {
        super(...args);

        // Custom state target ID for state sharing
        this.stateTargetId = 'shared-state-pool';
    }

    setupStates()
    {
        return {
            sharedCount: 0
        };
    }
}

// Other components with the same stateTargetId will share these states
class AnotherPage extends Component
{
    constructor(...args)
    {
        super(...args);
        this.stateTargetId = 'shared-state-pool'; // same ID = shared states
    }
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
 * @return {array}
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
