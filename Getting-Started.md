# Getting Started with ButterPop.js

This guide will help you get started with ButterPop.js and show you the basics of creating toast notifications.

## Basic Usage

After [installing ButterPop.js](Installation), you can start creating toast notifications with just a single line of code:

```javascript
// Show a success notification
ButterPop.success('Your changes have been saved successfully!');

// Show an error notification
ButterPop.error('Oops! Something went wrong.');

// Show a warning notification
ButterPop.warning('This action cannot be undone.');

// Show an info notification
ButterPop.info('Did you know you can customize these notifications?');
```

## Adding Custom Options

You can customize your notifications by passing an options object as the second parameter:

```javascript
ButterPop.success('Profile updated!', {
  position: 'top-center',
  duration: 3000,
  theme: 'material',
  progress: true,
  pauseOnHover: true
});
```

## Advanced Usage

For more control, use the `show` method with a comprehensive options object:

```javascript
ButterPop.show({
  message: "Custom notification with many options",
  type: "info",
  position: "top-right",
  duration: 5000,
  theme: "glassmorphism",
  progress: true,
  pauseOnHover: true,
  onClick: () => console.log("Toast clicked!"),
  actions: [{
    text: "View",
    callback: () => console.log("View clicked!")
  }, {
    text: "Dismiss",
    callback: (toast) => ButterPop.remove(toast.id)
  }]
});
```

## Adding Action Buttons

You can add interactive buttons to your notifications:

```javascript
ButterPop.warning('Your session will expire soon.', {
  actions: [
    {
      text: 'Extend Session',
      callback: () => extendUserSession()
    },
    {
      text: 'Logout',
      callback: () => logoutUser()
    }
  ]
});
```

## Setting Global Defaults

Configure default options for all notifications:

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

## Managing Notifications

Remove notifications programmatically:

```javascript
// Show a notification and store its ID
const toastId = ButterPop.info('This is a notification');

// Remove it later
setTimeout(() => {
  ButterPop.remove(toastId);
}, 2000);

// Or remove all notifications
ButterPop.clearAll();
```

## Next Steps

Now that you know the basics, explore these topics:

- [API Reference](API-Reference) - Complete documentation of all methods and options
- [Themes Gallery](Themes-Gallery) - Explore the 41 built-in themes
- [Configuration Options](Configuration-Options) - Detailed explanation of all configuration options
- [Examples & Recipes](Examples-and-Recipes) - Common use cases and patterns 