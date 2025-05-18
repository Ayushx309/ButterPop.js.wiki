# Installation Guide

There are several ways to include ButterPop.js in your project:

## Direct Download

Download the [latest release](https://github.com/Ayushx309/ButterPop.js/releases/) and include it in your project:

```html
<link rel="stylesheet" href="butterpop.css">
<script src="butterpop.js"></script>
```

## NPM (Coming Soon)

```bash
npm install butterpop
```

## CDN

You can include ButterPop.js directly from a CDN:

### jsDelivr

```html
<!-- CSS -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/butterpop@1.0.3/butterpop.min.css">

<!-- JavaScript -->
<script src="https://cdn.jsdelivr.net/npm/butterpop@1.0.3/butterpop.min.js"></script>
```

### ES Module (for modern applications)

```html
<script type="module">
  import ButterPop from 'https://cdn.jsdelivr.net/npm/butterpop@1.0.3/butterpop.esm.min.js';
  
  // Your code here
  ButterPop.success('Hello from ES Module!');
</script>
```

## Verify Installation

After including ButterPop.js in your project, you can verify that it's working correctly by running this simple test:

```javascript
document.addEventListener('DOMContentLoaded', function() {
  // Test if ButterPop is available
  if (typeof ButterPop !== 'undefined') {
    ButterPop.success('ButterPop.js installed successfully!');
  } else {
    console.error('ButterPop.js is not loaded correctly.');
  }
});
```

## Browser Compatibility

ButterPop.js is compatible with:

- Chrome 49+
- Firefox 52+
- Safari 10+
- Edge 16+
- Opera 36+
- iOS Safari 10+
- Android Browser 4.4+

## Next Steps

Once you've installed ButterPop.js, check out the [Getting Started](Getting-Started) guide to learn how to use it. 