# Configuration Options

ButterPop.js provides a wide range of configuration options to customize your toast notifications. This page documents all available options.

## Basic Configuration

Here's a complete list of all configuration options with their default values:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `message` | String | `''` | The notification message |
| `type` | String | `''` | Toast type (`success`, `error`, `warning`, `info`) |
| `position` | String | `'top-right'` | Position on screen (`top-left`, `top-right`, `top-center`, `bottom-left`, `bottom-right`, `bottom-center`, `center`) |
| `duration` | Number | `5000` | Duration in milliseconds (0 for persistent toast) |
| `theme` | String | `'default'` | Theme name (see [Themes Gallery](Themes-Gallery)) |
| `progress` | Boolean | `false` | Show progress bar |
| `progressColor` | String | `null` | Custom color for progress bar (CSS color) |
| `closable` | Boolean | `true` | Show close button |
| `closeOnClick` | Boolean | `false` | Close when clicking on the toast |
| `pauseOnHover` | Boolean | `true` | Pause timer when hovering |
| `preventDuplicates` | Boolean | `false` | Prevent duplicate notifications |
| `onClick` | Function | `null` | Callback function when toast is clicked |
| `onClose` | Function | `null` | Callback function when toast is closed |
| `actions` | Array | `[]` | Action buttons with callbacks |
| `className` | String | `''` | Additional CSS class to apply to the toast |
| `icon` | String/HTML/Boolean | `true` | Custom icon content or `false` to disable icon |
| `maxVisible` | Number | `5` | Maximum number of visible toasts (global option) |
| `escapeHtml` | Boolean | `true` | Whether to escape HTML in the message |
| `rtl` | Boolean | `false` | Right-to-left text direction |
| `showClass` | String | `'butterpop-enter'` | CSS class for show animation |
| `hideClass` | String | `'butterpop-exit'` | CSS class for hide animation |
| `autoInject` | Boolean | `true` | Auto-inject CSS if not present |

## Detailed Options

### Position

Controls where toasts appear on the screen:

```javascript
ButterPop.success('Top center notification', {
  position: 'top-center'
});
```

Available positions:
- `top-left`
- `top-right` (default)
- `top-center`
- `bottom-left`
- `bottom-right`
- `bottom-center`
- `center`

### Duration

Controls how long (in milliseconds) the toast is displayed before automatically closing:

```javascript
// Toast will display for 3 seconds
ButterPop.info('Quick notification', {
  duration: 3000
});

// Toast will stay until manually closed
ButterPop.warning('Important warning', {
  duration: 0
});
```

### Theme

Specifies which visual theme to use:

```javascript
ButterPop.success('Glassmorphism theme', {
  theme: 'glassmorphism'
});
```

See [Themes Gallery](Themes-Gallery) for a complete list of available themes.

### Progress

Shows a progress bar indicating the remaining time:

```javascript
ButterPop.info('Progress bar example', {
  progress: true,
  progressColor: '#ff5722' // Optional custom color
});
```

### Closable and Close on Click

Controls how the toast can be dismissed:

```javascript
// No close button
ButterPop.info('No close button', {
  closable: false
});

// Close when clicking anywhere on the toast
ButterPop.info('Click me to close', {
  closeOnClick: true
});
```

### Pause on Hover

Pauses the timer when the user hovers over the toast:

```javascript
ButterPop.info('Hover over me to pause the timer', {
  pauseOnHover: true,
  progress: true
});
```

### Prevent Duplicates

Prevents showing multiple toasts with the same message and type:

```javascript
const options = {
  preventDuplicates: true
};

// This will show
ButterPop.info('Hello world', options);

// This won't show because it's a duplicate
ButterPop.info('Hello world', options);

// This will show because the type is different
ButterPop.success('Hello world', options);
```

### Callbacks

Execute code when the toast is clicked or closed:

```javascript
ButterPop.info('Click me for more info', {
  onClick: () => {
    console.log('Toast was clicked');
    window.open('https://example.com', '_blank');
  },
  onClose: () => {
    console.log('Toast was closed');
  }
});
```

### Actions

Add interactive buttons to your toasts:

```javascript
ButterPop.warning('Your session will expire soon', {
  actions: [
    {
      text: 'Extend Session',
      callback: () => extendUserSession(),
      className: 'my-custom-button-class' // Optional custom CSS class
    },
    {
      text: 'Logout',
      callback: (toast) => {
        logoutUser();
        ButterPop.remove(toast.id);
      }
    }
  ]
});
```

### Custom Icons

Customize the icon displayed in your toast:

```javascript
// Use an emoji as an icon
ButterPop.info('Toast with emoji icon', {
  icon: '🚀'
});

// Use custom SVG
const svgIcon = `<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line></svg>`;

ButterPop.info('Toast with custom SVG icon', {
  icon: svgIcon
});

// Remove the icon completely
ButterPop.info('Toast with no icon', {
  icon: false
});
```

### Global Configuration

Set default options for all toasts:

```javascript
ButterPop.configure({
  position: 'bottom-center',
  duration: 8000,
  theme: 'material',
  progress: true,
  pauseOnHover: true,
  maxVisible: 3
});
```

## Advanced Options

### Animation

Control the animation of toasts:

```javascript
ButterPop.configure({
  animation: {
    type: 'slide',  // 'slide', 'fade', 'bounce'
    duration: 300   // milliseconds
  }
});
```

### Accessibility

Configure accessibility attributes:

```javascript
ButterPop.configure({
  accessibility: {
    role: 'alert',
    ariaLive: 'polite',
    ariaRelevant: 'additions text',
    closeAriaLabel: 'Close notification'
  }
});
``` 