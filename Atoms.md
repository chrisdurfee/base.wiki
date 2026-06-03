# Atoms in Component Design

## Overview
This documentation aims to guide the enhancement of component scalability and reusability within your projects through the use of atoms. Atoms are designed to function as the fundamental building blocks in a component-based architecture.

## Atom Scope
Within our component model, each component autonomously generates its own scope. When components are nested, unique scopes are established at each level. Atoms inherit the scope of their parent component, gaining access to the component's state and data, and enabling directive manipulation and event handling.

### Global Reusability
Atoms are globally defined and reusable entities, mirroring the nested capabilities characteristic of other layout constructs.

## Atom Types
Atoms can be instantiated using various methodologies:

### Function Atoms
These atoms are instantiated with either standard functions or arrow functions, equipped with a props object to transfer properties to the atoms.

```typescript
const Div = (props, children) => ({
    ...props,
    children
});
```

### Atom Callbacks
Atoms may be created using the Atom function, which accepts a callback function as its sole parameter. The callback function is passed a props object and children array and returns an object containing the atom's layout.

```typescript
const Button = Atom((props, children) => ({
    tag: 'button',
    ...props,
    children
}));
```

#### Atom Nesting
Atoms should use composition to nest other atoms. This is achieved by passing the children array to the atom's arguments and using the spread operator to merge props.

```typescript
const SecondaryButton = Atom((props, children) => (Button({
    ...props,
    class: 'secondary-btn',
    children
}));
```

### Prop Merging with Spread Operator
When composing atoms, use the spread operator to merge incoming props with default props. Props specified after the spread will override incoming props:

```typescript
// Override pattern - default class can be overridden
const PrimaryButton = Atom((props, children) => (Button({
    class: 'primary-btn',  // default
    ...props,              // incoming props override defaults
    children
}));

// Fixed pattern - class is always applied
const SecondaryButton = Atom((props, children) => (Button({
    ...props,              // incoming props first
    class: 'secondary-btn', // this class always wins
    children
}));

// Combination pattern - merge classes
const DangerButton = Atom((props, children) => (Button({
    ...props,
    class: `danger-btn ${props.class || ''}`,
    children
}));
```

## Adding Event Listeners
Event listener callbacks within atoms accept two parameters: the originating event object and the "parent" component object in which the atom resides.

### Accessing the Parent Component in an Atom
```typescript
class Page extends Component
{
    render()
    {
        return Div([
            SecondaryButton({
                /**
                 * This will add a click event listener to the button.
                 *
                 * @param {Event} event The event object
                 * @param {Component} parent The parent component object
                 * @returns {void}
                 */
                click(event, parent) =>
                {
                    // Code to access the parent component
                }
            })
        ]);
    }
}
```

## Utilization of Atoms
To leverage an atom, invoke its function and pass the requisite values via props and children. Atoms created with the Atom callback function support flexible argument passing with intelligent parsing.

### Argument Parsing Rules
The Atom function intelligently parses arguments based on what's passed:

1. **String or Number as first argument**: Treated as text content
2. **Array as first argument**:
   - If it's a watcher array (contains `[[...]]`), treated as `watch` directive
   - Otherwise, treated as children array
3. **Object as first argument**: Treated as props, second argument as children
4. **No arguments**: Empty props and children

### All Supported Patterns
```javascript
// No arguments - empty atom
Div();

// String/number only - becomes text content
Div('Hello World');
Div(42);

// Props only - no children
Div({class: 'text'});

// Array children only - no props
Div([
    Span('child 1'),
    Span('child 2')
]);

// Watcher array only - becomes watch directive
Div(['Count: [[count]]']);

// Watcher array with custom data source
Div(['Name: [[name]]', customData]);

// Props and text child
Div({class: 'text'}, 'test');

// Props and number child
Div({class: 'counter'}, 42);

// Props and array children
Div({class: 'container'}, [
    Div('test'),
    Div('test')
]);

// Props with watch directive in props
Div({
    class: 'text',
    watch: ['[[count]]']
});

// Props with watcher array as children (automatically becomes watch directive)
Div({class: 'text'}, ['Count: [[count]]']);
```

### Example of Atom Utilization
```javascript
SecondaryButton({
    click(e) =>
    {
        // Handle the click event
    }
})
```

The implementation of atoms is aimed at enhancing the readability and modularity of extensive layouts.

### Illustrative Example of a Complex Layout
```javascript
Section([
    Article({ class: 'post' }, [
        Header([
            H1('Title')
        ])
    ])
])
```

## Directives
Atoms have access to directives to make them more powerful. Directives are functions that can be called on an atom to perform actions set by the directive. The directive is called by setting the property name and passing the value to the directive.

### Common Directives in Atoms
```javascript
{
    // data binding (two-way)
    bind: 'count',

    // data watching and layout updating
    onSet: ['login', (value) =>
        {
            return (value)
            ?
            App()
            :
            Login();
        }
    ],

    // cache element for later access
    cache: 'buttonRef',

    // element lifecycle hooks
    onCreated: (ele, parent) => {
        // called when element is added to DOM
    },
    onDestroyed: (ele, parent) => {
        // called before element is removed from DOM
    }
}
```

## Watch Directive for Reactive Text
Atoms support the `watch` directive for reactive text content and attributes. This is particularly useful when you want atoms to display dynamic data using watcher syntax.

### Using Watch Directive
The watch directive accepts a watcher array and automatically updates the atom's content when the watched data changes.

```javascript
// Watch directive with watcher array
const Count = Atom((props, children) => ({
    tag: 'span',
    ...props,
    children
}));

// Using watch directive - option 1: pass watcher array as children
Count(['Count: [[count]]']);

// Using watch directive - option 2: explicit watch property
Count({
    watch: ['Count: [[count]]'],
    class: 'counter'
});

// Using watch directive - option 3: watcher array with custom data
Count({
    watch: ['Count: [[count]]', customData],
    class: 'counter'
});
```

### Watch Directive Behavior
- When a watcher array is passed as the first argument to an atom, it's automatically converted to a `watch` directive
- The watch directive works with the [[property]] syntax to bind to data sources
- Supports custom data sources by passing them in the watcher array
- Works seamlessly with nested properties: `[[user.profile.name]]`
