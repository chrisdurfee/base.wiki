# Bindable Data Sources

## Overview
Bindable objects facilitate data encapsulation and reactive update dissemination upon data mutations. Diverse data source types can be defined and extended for enhanced flexibility within applications.

## Setting Up Data
Initialization of data sources is performed with an object encapsulating the desired data attributes.

```javascript
@import { Data } from '@base-framework/base';

const data = new Data({
    name: 'name',
    age: 21,

    // supports deep data
    team: [
        { name: 'name', age: 21},
        // ...
    ]
});
```

## Using Data
Data manipulation within these sources is conducted via getter and setter methods or using the dot notation as the data sources use a data proxy layer to notify the layout when they are updated.

```javascript
// Retrieval
let prop = data.name;
// or
let name = data.get('name');

// Assignment
data.name = 'batman';
// or
data.set('name', 'batman');

// Batch updates using an object
data.set({
    name: 'batman',
    age: 21
});

// Deletion
data.delete('name');
```

## Basic Helper Methods
The `BasicData` class, from which all data sources inherit, provides utility methods for routine tasks.

### Increment
Incrementation is performed on the specified attribute.

```javascript
data.increment('count');
```

### Decrement
Decremental adjustments follow a similar pattern.

```javascript
data.decrement('count');
```

### Toggle
Boolean values are toggled using:

```javascript
data.toggle('selected');
```

## Local Storage
Data persistence is achieved via local storage, keyed by a specified identifier.

```javascript
const STORAGE_KEY = 'key-name';
data.setKey(STORAGE_KEY);
```

### Getting Local Data
Resumption of data is conditional upon prior existence, with defaults provided as necessary.

```javascript
data.resume(defaultValue);
```

### Storing Local Data
Local storage is updated with the current state of the data object.

```javascript
data.store();
```

## Generic Shallow Data
`SimpleData` is optimized for flat data structures, maintaining key-value pairs.

```javascript
const data = new SimpleData({
    name: 'name',
    age: 21
});
```

## Generic Deep Data
`Data` objects manage complex, deeply nested structures, with dual-layered staging to facilitate binding and publishing updates, while maintaining a definitive source layer.

```javascript
const data = new Data({
    team: [
        { name: 'name', age: 21},
        // ...
    ]
});
```

### Data Helper Methods
Nested data manipulation is streamlined with a suite of helper methods.

#### Splice
Array manipulation is performed relative to the specified index.

```javascript
data.splice('team', 0);
```

#### Push
Appending to arrays is straightforward.

```javascript
data.push('team', { name: 'name', age: 21});
```

#### Unshift, Shift, Pop
Array element manipulation is similarly intuitive.

```javascript
data.unshift('team', { name: 'name', age: 21});
data.shift('team');
data.pop('team');
```

#### Refresh
Value refreshment is enabled for reactive updates.

```javascript
data.refresh('team');
```

#### Revert
Reversion to the previous state is possible prior to committing changes.

```javascript
data.revert();
```

## Data Scoping
Scoping facilitates localized path referencing within deeply nested data, streamlining binding and manipulation.

```javascript
// Scoped component data
data.scope('teams[0]');
```

## Models with Services
`Model` extensions accommodate deep nesting and integrate with API services for data synchronization, supporting default values and custom methods.

```javascript
const ClientModel = Model.extend({
    // ...
});
```

## Data Linking
Two-way data synchronization is established between bindable objects.

### Property Linking
Individual property linking is as simple as:

```javascript
data.link(otherData, 'prop');
```

### Link Data
Full object linkage synchronizes all attributes.

```javascript
data.link(otherData);
```
