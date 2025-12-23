# Ajax - HTTP Request Handling

## Overview
The Ajax module in Base Framework provides a simple, flexible API for making HTTP requests. It wraps the native XMLHttpRequest API with a more convenient interface, supporting both quick request patterns and detailed configuration options.

## Basic Usage

### Simple GET Request

```javascript
import { Ajax } from '@base-framework/base';

// Simple GET request with callback
Ajax('/api/users', null, (response) => {
    console.log('Users:', response);
});
```

### Simple POST Request

```javascript
// POST request with data
Ajax('/api/users', { name: 'John', age: 30 }, (response) => {
    console.log('Created user:', response);
}, 'json', 'POST');
```

## Request Patterns

### Shorthand Syntax

```javascript
Ajax(url, params, callback, responseType, method, async);
```

Parameters (in order):
1. **url** (string) - The request URL
2. **params** (string|object|FormData) - Request parameters
3. **callback** (function) - Success/error callback
4. **responseType** (string) - Response type: 'json', 'text', 'blob', etc. (default: 'json')
5. **method** (string) - HTTP method: 'GET', 'POST', 'PUT', 'DELETE' (default: 'POST')
6. **async** (boolean) - Asynchronous request (default: true)

### Examples

```javascript
// GET request
Ajax('/api/users', null, (data) => {
    console.log(data);
}, 'json', 'GET');

// POST with form data
const formData = new FormData();
formData.append('name', 'John');
Ajax('/api/users', formData, (response) => {
    console.log('Created:', response);
});

// Text response
Ajax('/api/content', null, (text) => {
    console.log('Content:', text);
}, 'text', 'GET');

// Blob response (for files)
Ajax('/api/download/file.pdf', null, (blob) => {
    const url = URL.createObjectURL(blob);
    window.open(url);
}, 'blob', 'GET');
```

## Object Configuration

For more control, use an object configuration:

```javascript
Ajax({
    url: '/api/users',
    method: 'POST',
    params: { name: 'John', age: 30 },
    responseType: 'json',
    headers: {
        'Authorization': 'Bearer token123',
        'Custom-Header': 'value'
    },
    withCredentials: true,
    async: true,
    completed(response, xhr) {
        console.log('Success:', response);
    },
    failed(error, xhr) {
        console.error('Error:', error);
    },
    aborted(error, xhr) {
        console.log('Request aborted');
    },
    progress(event) {
        const percent = (event.loaded / event.total) * 100;
        console.log(`Upload progress: ${percent}%`);
    }
});
```

## Configuration Options

### Core Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `url` | string | required | Request URL |
| `method` | string | 'POST' | HTTP method (GET, POST, PUT, DELETE, PATCH) |
| `params` | string\|object\|FormData | null | Request parameters |
| `responseType` | string | 'json' | Response type (json, text, blob, arraybuffer) |
| `async` | boolean | true | Asynchronous request |
| `withCredentials` | boolean | false | Include credentials in CORS requests |
| `headers` | object | {} | Custom request headers |

### Callback Functions

| Callback | Parameters | Description |
|----------|------------|-------------|
| `completed` | (response, xhr) | Called on successful response |
| `failed` | (error, xhr) | Called on request failure |
| `aborted` | (error, xhr) | Called when request is aborted |
| `progress` | (event) | Called during upload progress |

## Response Types

```javascript
// JSON response (default)
Ajax({
    url: '/api/data',
    responseType: 'json',
    completed(data) {
        console.log(data.items);
    }
});

// Plain text
Ajax({
    url: '/api/content',
    responseType: 'text',
    completed(text) {
        console.log(text);
    }
});

// Binary data (Blob)
Ajax({
    url: '/api/image.jpg',
    responseType: 'blob',
    completed(blob) {
        const img = document.createElement('img');
        img.src = URL.createObjectURL(blob);
        document.body.appendChild(img);
    }
});

// ArrayBuffer
Ajax({
    url: '/api/binary-data',
    responseType: 'arraybuffer',
    completed(buffer) {
        const view = new Uint8Array(buffer);
        console.log(view);
    }
});
```

## HTTP Methods

### GET Request

```javascript
Ajax({
    url: '/api/users/123',
    method: 'GET',
    completed(user) {
        console.log('User:', user);
    }
});
```

### POST Request

```javascript
Ajax({
    url: '/api/users',
    method: 'POST',
    params: {
        name: 'John Doe',
        email: 'john@example.com'
    },
    completed(newUser) {
        console.log('Created:', newUser);
    }
});
```

### PUT Request

```javascript
Ajax({
    url: '/api/users/123',
    method: 'PUT',
    params: {
        name: 'Jane Doe',
        email: 'jane@example.com'
    },
    completed(updatedUser) {
        console.log('Updated:', updatedUser);
    }
});
```

### DELETE Request

```javascript
Ajax({
    url: '/api/users/123',
    method: 'DELETE',
    completed(response) {
        console.log('Deleted successfully');
    }
});
```

## Custom Headers

```javascript
Ajax({
    url: '/api/protected',
    headers: {
        'Authorization': 'Bearer ' + token,
        'Content-Type': 'application/json',
        'X-Custom-Header': 'CustomValue'
    },
    completed(data) {
        console.log('Protected data:', data);
    }
});
```

## Form Data

### Object Parameters (Automatic Encoding)

```javascript
Ajax({
    url: '/api/users',
    method: 'POST',
    params: {
        name: 'John',
        age: 30,
        email: 'john@example.com'
    }
    // Automatically encoded as: name=John&age=30&email=john%40example.com
});
```

### FormData Object

```javascript
const formData = new FormData();
formData.append('name', 'John');
formData.append('file', fileInput.files[0]);

Ajax({
    url: '/api/upload',
    method: 'POST',
    params: formData,
    completed(response) {
        console.log('Upload complete:', response);
    }
});
```

### Query String

```javascript
Ajax({
    url: '/api/search',
    method: 'GET',
    params: 'q=javascript&limit=10&offset=0',
    completed(results) {
        console.log('Search results:', results);
    }
});
```

## Upload Progress

Track file upload progress:

```javascript
Ajax({
    url: '/api/upload',
    method: 'POST',
    params: formData,
    progress(event) {
        if (event.lengthComputable) {
            const percent = Math.round((event.loaded / event.total) * 100);
            console.log(`Upload progress: ${percent}%`);

            // Update progress bar
            progressBar.style.width = percent + '%';
            progressText.textContent = percent + '%';
        }
    },
    completed(response) {
        console.log('Upload complete:', response);
    }
});
```

## Error Handling

```javascript
Ajax({
    url: '/api/users',
    method: 'POST',
    params: userData,
    completed(response, xhr) {
        console.log('Success:', response);
        console.log('Status:', xhr.status);
    },
    failed(error, xhr) {
        console.error('Request failed');
        console.error('Status:', xhr.status);
        console.error('Status Text:', xhr.statusText);

        // Handle specific errors
        if (xhr.status === 404) {
            console.error('Resource not found');
        } else if (xhr.status === 500) {
            console.error('Server error');
        }
    },
    aborted(error, xhr) {
        console.log('Request was cancelled');
    }
});
```

## Global Configuration

### Set Default Fixed Parameters

Add parameters to all requests:

```javascript
import { base } from '@base-framework/base';

// Add authentication token to all requests
base.addFixedParams({
    token: 'abc123',
    appVersion: '1.0.0'
});

// Now all Ajax requests include these params
Ajax('/api/users', { name: 'John' }, callback);
// Sends: token=abc123&appVersion=1.0.0&name=John
```

### Before Send Hook

Execute code before every request:

```javascript
import { base } from '@base-framework/base';

// Add authorization header to all requests
base.beforeSend((xhr, settings) => {
    const token = localStorage.getItem('authToken');
    if (token) {
        xhr.setRequestHeader('Authorization', 'Bearer ' + token);
    }

    // Log all requests
    console.log('Request:', settings.method, settings.url);
});
```

### Global Settings

Configure default Ajax settings:

```javascript
import { base } from '@base-framework/base';

base.ajaxSettings({
    responseType: 'json',
    headers: {
        'Content-Type': 'application/json',
        'X-Requested-With': 'XMLHttpRequest'
    },
    withCredentials: true
});

// Reset to defaults
base.resetAjaxSettings();
```

## Advanced Patterns

### Request with Authentication

```javascript
const makeAuthenticatedRequest = (url, params) => {
    const token = localStorage.getItem('token');

    return new Promise((resolve, reject) => {
        Ajax({
            url,
            params,
            headers: {
                'Authorization': `Bearer ${token}`
            },
            completed: resolve,
            failed: reject
        });
    });
};

// Usage
makeAuthenticatedRequest('/api/profile', null)
    .then(profile => console.log(profile))
    .catch(error => console.error(error));
```

### Retry Logic

```javascript
const ajaxWithRetry = (settings, maxRetries = 3) => {
    let attempt = 0;

    const tryRequest = () => {
        attempt++;

        Ajax({
            ...settings,
            failed(error, xhr) {
                if (attempt < maxRetries) {
                    console.log(`Retry attempt ${attempt}/${maxRetries}`);
                    setTimeout(tryRequest, 1000 * attempt);
                } else if (settings.failed) {
                    settings.failed(error, xhr);
                }
            }
        });
    };

    tryRequest();
};

// Usage
ajaxWithRetry({
    url: '/api/unreliable-endpoint',
    completed(data) {
        console.log('Success:', data);
    },
    failed() {
        console.error('Failed after all retries');
    }
}, 3);
```

### Request Queue

```javascript
class RequestQueue {
    constructor() {
        this.queue = [];
        this.processing = false;
    }

    add(settings) {
        this.queue.push(settings);
        if (!this.processing) {
            this.process();
        }
    }

    process() {
        if (this.queue.length === 0) {
            this.processing = false;
            return;
        }

        this.processing = true;
        const settings = this.queue.shift();
        const originalCompleted = settings.completed;

        settings.completed = (response, xhr) => {
            if (originalCompleted) {
                originalCompleted(response, xhr);
            }
            this.process();
        };

        Ajax(settings);
    }
}

// Usage
const queue = new RequestQueue();
queue.add({ url: '/api/request1', completed: (data) => console.log(data) });
queue.add({ url: '/api/request2', completed: (data) => console.log(data) });
queue.add({ url: '/api/request3', completed: (data) => console.log(data) });
```

## Integration with Components

### Using in Components

```javascript
class UserList extends Component
{
    onCreated()
    {
        this.users = [];
        this.loadUsers();
    }

    loadUsers()
    {
        Ajax({
            url: '/api/users',
            method: 'GET',
            completed: (users) => {
                this.users = users;
                this.updateView();
            },
            failed: () => {
                console.error('Failed to load users');
            }
        });
    }

    updateView()
    {
        // Re-render with new data
        Builder.render(this, this.container);
    }

    render()
    {
        return Div([
            ...this.users.map(user =>
                Div({ class: 'user' }, user.name)
            )
        ]);
    }
}
```

### With Data Binding

```javascript
class UserProfile extends Component
{
    setData()
    {
        return new Data({
            user: null,
            loading: false,
            error: null
        });
    }

    afterSetup()
    {
        this.loadProfile();
    }

    loadProfile()
    {
        this.data.set('loading', true);

        Ajax({
            url: '/api/profile',
            method: 'GET',
            completed: (user) => {
                this.data.set({
                    user: user,
                    loading: false,
                    error: null
                });
            },
            failed: () => {
                this.data.set({
                    loading: false,
                    error: 'Failed to load profile'
                });
            }
        });
    }

    render()
    {
        return Div([
            {
                onSet: ['loading', (loading) => {
                    return loading
                        ? Div('Loading...')
                        : null;
                }]
            },
            {
                onSet: ['user', (user) => {
                    return user
                        ? Div([
                            H1(user.name),
                            P(user.email)
                          ])
                        : null;
                }]
            }
        ]);
    }
}
```

## Best Practices

### 1. Use Promises for Complex Flows

```javascript
const ajaxPromise = (settings) => {
    return new Promise((resolve, reject) => {
        Ajax({
            ...settings,
            completed: resolve,
            failed: reject
        });
    });
};

// Usage with async/await
async function loadData() {
    try {
        const users = await ajaxPromise({ url: '/api/users', method: 'GET' });
        const posts = await ajaxPromise({ url: '/api/posts', method: 'GET' });
        console.log({ users, posts });
    } catch (error) {
        console.error('Error loading data:', error);
    }
}
```

### 2. Centralize API Calls

```javascript
// api.js
export const API = {
    users: {
        list: (callback) => Ajax('/api/users', null, callback, 'json', 'GET'),
        get: (id, callback) => Ajax(`/api/users/${id}`, null, callback, 'json', 'GET'),
        create: (data, callback) => Ajax('/api/users', data, callback, 'json', 'POST'),
        update: (id, data, callback) => Ajax(`/api/users/${id}`, data, callback, 'json', 'PUT'),
        delete: (id, callback) => Ajax(`/api/users/${id}`, null, callback, 'json', 'DELETE')
    }
};

// Usage
API.users.list((users) => console.log(users));
API.users.create({ name: 'John' }, (user) => console.log(user));
```

### 3. Handle Errors Gracefully

```javascript
Ajax({
    url: '/api/data',
    completed(response, xhr) {
        // Check for application-level errors
        if (response.error) {
            console.error('API Error:', response.error);
            return;
        }

        // Process successful response
        console.log('Data:', response.data);
    },
    failed(error, xhr) {
        // Handle HTTP errors
        if (xhr.status === 401) {
            // Redirect to login
            window.location.href = '/login';
        } else {
            // Show error message
            alert('An error occurred. Please try again.');
        }
    }
});
```

## CORS and Credentials

```javascript
// Include credentials (cookies) in cross-origin requests
Ajax({
    url: 'https://api.example.com/data',
    withCredentials: true,
    completed(data) {
        console.log('Data:', data);
    }
});
```

## Accessing the XMLHttpRequest Object

The Ajax function returns the XMLHttpRequest object:

```javascript
const xhr = Ajax({
    url: '/api/large-file',
    completed(data) {
        console.log('Complete');
    }
});

// Cancel the request
setTimeout(() => {
    xhr.abort();
}, 1000);

// Check status
console.log('Ready state:', xhr.readyState);
console.log('Status:', xhr.status);
```
