# Element Directives

## Overview
Directives are specialized helpers within our element model, designed to simplify and address common implementation patterns effectively.The framework comes with default directives but the Directives system is extensible and allow for custom directives to be added.

## Caching Elements
Utilizing the `cache` directive, elements can be instantiated once and stored within the parent component, thereby enhancing element selection efficiency by negating the need for repetitive querying.

```javascript
{
    cache: 'propertyName'
}
```

Cached elements are accessible via the designated property on the parent component post-render.

```javascript
// in a component
afterSetup()
{
    this.propertyName.style = 'background-color: red;';
}
```

Note: The `panel` property is reserved for caching the root element in every component.

### On Element Created
The `onCreated` callback is invoked with the new DOM element upon creation.

```javascript
{
    /**
     * This will be invoked when the element is created.
     *
     * @param {HTMLElement} element
     * @returns {void}
     */
    onCreated(element, parent)
    {
        // Element object is accessible here
    }
}
```

### On Element Destroyed
The `onDestroyed` callback is invoked with the new DOM element before removal.

```javascript
{
    /**
     * This will be invoked when the element before removal.
     *
     * @param {HTMLElement} element
     * @returns {void}
     */
    onDestroyed(element)
    {
        // Element object is accessible here
    }
}
```

### Debug an Element
The `debug` property can be set to `true` to log the element, parent component, and layout to the console.

```javascript
{
    debug: true
}
```

### Add HTML String to Element
An HTML string can be directly injected into an element.

```javascript
{
    html: '<div class="page"></div>'
}
```

### Dynamic Routes
The `route` directive enables elements to alter their content dynamically, responding to the application's routing logic.

```javascript
// Single route example
{
    route: {
        uri: '/page/:id?',
        component: new Page(),
        title: 'Page'
    }
}

// Multiple routes example
{
    route: [
        // ...
    ]
}

// dynamic import example
// This will load the module when the route is accessed
{
    route: {
        uri: '/page/:id?',
        import: import('./Page'),
        title: 'Page'
    }
}

// dynamic import example using vite
// This will load the module when the route is accessed
{
    route: {
        uri: '/page/:id?',
        import: () => import('./Page'),
        title: 'Page'
    }
}
```

Routes must be linked to a component, with `uri` and `title` as optional attributes. If no `uri` is specified, the route will be treated as a default route.

#### Route URI
URIs are appended to the base URL established by the application router.

#### Route Patterns
URIs support wildcards, mandatory parameters, and optional parameters.

```javascript
// Examples of route patterns
{
    uri: '/client*' // Wildcard pattern
    // or
    uri: '/client/:id' // Mandatory parameter
    // or
    uri: '/client/:id?' // Optional parameter
    // or
    uri: '/client/:id/page/:page?*' // Multiple parameters
}
```

#### Route Activation Conditions
URIs can also include activation conditions for hash and query values.

```javascript
// Hash condition
{
    uri: '/docs#{api}' // Active only when hash is exactly #api
    // or
    uri: '#{modal}' // Condition-only route (pathname is ignored)
}

// Query condition
{
    uri: '/users?mode=edit' // Active only when query contains mode=edit
    // or
    uri: '/users?mode=edit&tab=permissions' // Multiple required query conditions
    // or
    uri: '?drawer=true' // Condition-only route (pathname is ignored)
}
```

Matching behavior for route directive URIs:

1. Path segment is matched first using normal route pattern matching.
2. Required hash/query conditions are enforced after path matching.
3. Route deactivates automatically when required conditions are no longer present.

Condition-only URIs (for example `#{modal}` or `?drawer=true`) activate by condition alone regardless of pathname.

#### Route Persistence
The `persist` property determines if the layout should be retained across reroutes.

```javascript
{
    persist: true
}
```

Issues with persistence often arise from data sources initialized in `beforeSetup`. Adjusting the persistence flag or initializing data in `onCreated` can mitigate these issues.

### Injected Route Object
Components routed via a `route` or `switch` gain a `route` property, binding route parameters to the component's scope.

### Switch Routes
The `switch` directive operates similarly to `route` but only renders the first matching route.

Switch route entries support the same URI pattern and activation-condition syntax as `route`, including `#{token}`, `?key=value`, and condition-only URIs.

```javascript
{
    switch: [
        // ...
    ]
}
```

## Binding to Data
Bindable elements can be linked to data sources, enabling two-way data binding.

### Bind without Filter
Direct binding to a component's data source is straightforward.

```javascript
// Binding to "data" property of a component
Input({
    bind: 'count'
})
```

### Binding to Attributes
Override the default binding attribute by specifying it in the `bind` directive.

```javascript
// Binding an anchor element's href attribute
A({
    bind: 'href:count'
})
```

### Complex Binds
An array passed to `bind` can modify binding behavior, including filters.

```javascript
// Bind with a filter string
{
    bind: ['count', 'the filter [[value]]']
}

// Bind using a callback function
{
    bind: ['count', (value) => Math.round(value)]
}
```

### Custom Data for Bind
Override the default data source by specifying it before the property name.

```javascript
// Binding to a custom data source
{
    bind: [this.route, 'id', (value) => `the user id: ${value}`]
}
```

### On-Sets and On-States
Respond to data or state changes with `onSet` or `onState`.

```javascript
// Example of onSet adding/removing classes
{
    onSet: ['property', {
        'adding-class-name': 'value'
        // ...
    }]
}
```

### Reactive Layouts
Re-render layout content upon data or state updates.

```javascript
// Example of onState re-rendering content
{
    /**
     * This will be invoked when the state is updated.
     *
     * @param {mixed} value
     * @param {HTMLElement} element
     * @returns {mixed}
     */
    onState: ['propertyName', (value, ele) =>
    {
        // Return layout object based on the value
        return (value === 'something')? Header() : Div(value);
    }],

    /**
     * This will be invoked when the data is updated.
     *
     * @param {mixed} value
     * @param {HTMLElement} element
     * @returns {void}
     */
    onSet: ['propertyName', (ele, value) =>
    {
        // Return layout object based on the value
        return (value === 'something')? Header() : Div(value);
    }]
}
```

### Multiple On Sets or On States
Multiple directives can be combined within a single array.

```javascript
// Array of onStates
{
    onState: [
        // ...
    ]
}
```

### Watchers
Watchers provide one-way data binding, capable of observing and responding to data changes. Any bindable data source can be watched on any attribute by setting a "[[propName]]" placeholder.

```javascript
// Attribute watcher
Div({class: '[[propName]]'})
```

```javascript
// Multi-attribute watching
A({href: '/account/user/[[userId]]'}, '[[userName]] and [[age]]')
```

```javascript
// Custom data watching
Div({class: ['[[propName]]', data]})
```

```javascript
// Watcher with callback
Div({class: ['[[propName]]', (value) => `class-${value}`]})
```

```javascript
// Multi-data watcher
Div({class: [`[[propName]] [[otherPropName]]`, [data, otherData]]})
```

```javascript
// Multi-data watcher with callback
Div({class: [`[[propName]] [[otherPropName]]`, [data, otherData], (values) => `class-${values[0]} class-${values[1]}`]})
```

```javascript
// With callback
const callBack = ([propName, otherProp]) =>
{
    const active = propName === true? 'active' : 'inactive';
    return `${active} ${otherProp}}`;
};

Div({class: ['[[propName]] [[otherPropName]]', [data, otherData], callBack]})
```

The `watch` directive can be used to customize the behavior of watchers.

```javascript
// Multi-property string updating
{
    watch: 'this is the data [[id]] and this is the name: [[name]]'
}

// Shorthand syntax for watchers
{
    watch: ['[[id]]', data, 'href']
}

// Custom watcher with aattribute
{
    watch: {
        attr: 'href',
        value: ['[[id]]', data]
    }
}

// Custom watcher with callback
{
    watch: {
        value: ['[[id]]', data],
        callback: (values, ele) =>
        {
            // do something with the values
        }
    }
}
```

### Use Parent, Use Data, and Use State
Gain access to the parent's scope within an atom and add additional layout to the parent
element with information used by the parent component.

```javascript
// Accessing parent component, data, or state
{
    useParent(parent)
    {
        // Access parent component
        const route = parent.route;
        const album = route.album;

        return Div([
            Header([
                H1(album)
            ])
        ]);
    }
}
```

## Use Data
Access the parent component's data object within an atom.

```javascript
// Accessing parent component data
{
    useData(data)
    {
        // Access parent component data
        const count = data.count;

        return Div([
            Header([
                H1(count)
            ])
        ]);
    }
}
```

### Add State
Introduce new state properties to the parent component from an atom.

```javascript
// Adding state to parent
{
    addState(parentState)
    {
        return {
            state: 'value'
        };
    }
}
```

### Add Events
Introduce new remote events to the parent component from an atom.

```javascript
// Adding event to parent
{
    addEvent: ['click', document, (e, parent) =>
    {

    }]
}
```

### Context
Utilize `context` to share data across all nested components and atoms without prop drilling.

```javascript
// Example of using context in an atom
{
    context: (context) => ({
        text: context.data.name
    })
}
```

### Map Array as Children
Map an array to an element as child elements, either components or atoms.

```javascript
// Mapping an array to child elements
{
    map: [items, (item, index) => new Item(item)]
}
```

## Dataset
The `dataset` directive allows for the addition of data attributes to bind to bindable data to
update the dataset value when the data chnages.

```javascript
{
    // the state key name, the data property name, the value to match, and the value to add when true
    dataSet: ['selected', ['state', value, 'active']],
}
```

### For Each Array as Children on Bindable Data
The for directive will map all the items in a bindable array. This will automatically update the children when the array changes.

```javascript
// Mapping an array to child elements
{
    /**
     * This will be invoked when the data is updated.
     *
     * @param {mixed} item the item in the array
     * @param {number} index the index of the item in the array
     * @param {object} scopedData a locally scoped and bi-directionally bindable data object
     * @returns {mixed}
     */
    for: ['propName', (item, index, scopedData) => new Item(item)]
}
```

### Accessibility with Aria
Enhance element accessibility by adding ARIA attributes.

```javascript
// ARIA attributes example
{
    'aria-valuemin': 0
    // or
    aria: {
        'valuemin': 0
    }
}
```

## Get ID
The `getId` directive sets an ID using the parent component's getId method to uniquely identify elements even with multiple instances of the same component.

```javascript
{
    getId: 'buttonId' // will generate ID like: cp-0-buttonId
}
```

## Hook Directives
These directives provide access to parent component properties and methods.

### useParent
Access the parent component and build dynamic content:

```javascript
{
    useParent: (parent, ele) => {
        // Return layout that will be built as children
        return Div({ text: parent.title });
    }
}
```

### useData
Access the parent component's data:

```javascript
{
    useData: (data, ele) => {
        // Build content using parent's data
        return Span({ text: data.userName });
    }
}
```

### useState
Access the parent component's state:

```javascript
{
    useState: (state, ele) => {
        // Build content using parent's state
        return Div({ class: state.theme });
    }
}
```

### useContext
Access the parent component's context:

```javascript
{
    useContext: (context, ele) => {
        // Build content using context
        return Div({ text: context.appName });
    }
}
```

## Component Integration Directives

### addState
Add states to a parent component:

```javascript
{
    addState: {
        myState: 'initialValue',
        counter: 0
    }
}
```

### addEvent
Add event listeners to the parent component's event system:

```javascript
{
    addEvent: ['resize', window, (e) => {
        console.log('Window resized');
    }, false]
}
```

### addContext
Add a branch to the parent's context:

```javascript
{
    addContext: ['branchName', {
        customData: 'value'
    }]
}
```

## Animation Directives

### animateIn
Apply CSS animation when element is created:

```javascript
{
    animateIn: 'fade-in' // CSS animation class name
}
```

### animateOut
Apply CSS animation before element is destroyed:

```javascript
{
    animateOut: 'fade-out' // Animation plays before removal
}
```

Example CSS for animations:

```css
@keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes fade-out {
    from { opacity: 1; }
    to { opacity: 0; }
}

.fade-in {
    animation: fade-in 0.3s ease-in;
}

.fade-out {
    animation: fade-out 0.3s ease-out;
}
```

## Data State Directives

### dataSet
Conditionally add a class based on data property value:

```javascript
{
    // Adds 'active' class when data.selected === true
    dataSet: ['selected', 'active']
}
```

### dataStateSet
Conditionally add a class based on state property value:

```javascript
{
    // Format: [stateKey, dataProperty, matchValue, classToAdd]
    dataStateSet: ['selected', ['state', 'value', 'active']]
}
```

## Accessibility Directives

### role
Add ARIA role to element:

```javascript
{
    role: 'button' // Adds role="button"
}
```

### aria
Add ARIA attributes to element:

```javascript
{
    aria: {
        'valuemin': 0,
        'valuemax': 100,
        'valuenow': 50,
        'label': 'Progress bar'
    }
    // Adds aria-valuemin="0", aria-valuemax="100", etc.
}
```

## Cusotm Directives
Custom directives can be added to the framework to extend the functionality of the framework. The custom directive is a function that is called with the element and the value of the directive.

```javascript
import { Directives } from "@base-framework/base";

/**
 * This will add an event to the parent events.
 *
 * @param {object} ele
 * @param {*} data
 * @param {object} parent
 * @returns {void}
 */
export const debug = (ele, data, parent) =>
{
    if (!parent)
    {
        return;
    }

    const layout = (parent._layout)? parent._layout : parent.render();
    console.log('Debug: ', 'ele: ', ele);
    console.log('Data: ', data);
    console.log('Layout: ', layout);
    console.log('parent: ', parent);
};

Directives.add('debug', debug);
```