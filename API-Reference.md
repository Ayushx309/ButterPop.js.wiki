# API Reference

This page documents all the methods and properties available in the ButterPop.js API.

## Core Methods

| Method | Description |
|--------|-------------|
| `ButterPop.show(options)` | Create and display a toast with custom options |
| `ButterPop.success(message, options)` | Show a success toast (green) |
| `ButterPop.error(message, options)` | Show an error toast (red) |
| `ButterPop.warning(message, options)` | Show a warning toast (orange/yellow) |
| `ButterPop.info(message, options)` | Show an info toast (blue) |
| `ButterPop.remove(id)` | Remove a specific toast by ID |
| `ButterPop.clearAll()` | Remove all active toasts |
| `ButterPop.clear(position)` | Remove all toasts at a specific position |
| `ButterPop.configure(options)` | Set global default options |
| `ButterPop.update(id, options)` | Update an existing toast |
| `ButterPop.getToasts()` | Get information about all active toasts |
| `ButterPop.getQueue(position)` | Get information about queued toasts |

## Method Details

### ButterPop.show(options)

Creates and displays a toast notification with custom options.

```javascript
const toastId = ButterPop.show({
  message: "Hello world!",
  type: "success",
  position: "top-right",
  duration: 5000
});
```

Returns: `string` - The ID of the created toast.

### ButterPop.success(message, options)

Shows a success toast notification.

```javascript
const toastId = ButterPop.success("Operation completed successfully!");
```

Parameters:
- `message` (string): The notification message
- `options` (object, optional): Custom options for this toast

Returns: `string` - The ID of the created toast.

### ButterPop.error(message, options)

Shows an error toast notification.

```javascript
const toastId = ButterPop.error("An error occurred!");
```

Parameters:
- `message` (string): The notification message
- `options` (object, optional): Custom options for this toast

Returns: `string` - The ID of the created toast.

### ButterPop.warning(message, options)

Shows a warning toast notification.

```javascript
const toastId = ButterPop.warning("This action cannot be undone!");
```

Parameters:
- `message` (string): The notification message
- `options` (object, optional): Custom options for this toast

Returns: `string` - The ID of the created toast.

### ButterPop.info(message, options)

Shows an info toast notification.

```javascript
const toastId = ButterPop.info("Here's some information for you.");
```

Parameters:
- `message` (string): The notification message
- `options` (object, optional): Custom options for this toast

Returns: `string` - The ID of the created toast.

### ButterPop.remove(id)

Removes a specific toast by ID.

```javascript
ButterPop.remove(toastId);
```

Parameters:
- `id` (string): The ID of the toast to remove

Returns: `boolean` - `true` if the toast was found and removed, `false` otherwise.

### ButterPop.clearAll()

Removes all active toasts.

```javascript
ButterPop.clearAll();
```

Returns: `number` - The number of toasts that were removed.

### ButterPop.clear(position)

Removes all toasts at a specific position.

```javascript
ButterPop.clear('top-right');
```

Parameters:
- `position` (string): The position of toasts to clear (e.g., 'top-right', 'bottom-center')

Returns: `number` - The number of toasts that were removed.

### ButterPop.configure(options)

Sets global default options for all future toasts.

```javascript
ButterPop.configure({
  position: 'bottom-center',
  duration: 8000,
  theme: 'material'
});
```

Parameters:
- `options` (object): Default options to apply globally

Returns: `object` - The updated global configuration.

### ButterPop.update(id, options)

Updates an existing toast with new options.

```javascript
ButterPop.update(toastId, {
  message: "Updated message",
  duration: 3000
});
```

Parameters:
- `id` (string): The ID of the toast to update
- `options` (object): New options to apply to the toast

Returns: `boolean` - `true` if the toast was found and updated, `false` otherwise.

### ButterPop.getToasts()

Gets information about all currently active toasts.

```javascript
const activeToasts = ButterPop.getToasts();
console.log(`There are ${activeToasts.length} active toasts`);
```

Returns: `array` - An array of objects containing information about each active toast.

### ButterPop.getQueue(position)

Gets information about queued toasts.

```javascript
// Get all queued toasts
const queuedCount = ButterPop.getQueue();
console.log(`There are ${queuedCount} toasts in the queue`);

// Get queued toasts for a specific position
const topRightQueued = ButterPop.getQueue('top-right');
console.log(`There are ${topRightQueued} toasts queued for top-right`);
```

Parameters:
- `position` (string, optional): The position to check for queued toasts

Returns: `number` - The number of toasts in the queue (total or for the specified position). 