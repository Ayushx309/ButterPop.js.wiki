# Creating Custom Themes

While ButterPop.js comes with 41 built-in themes, you might want to create your own custom theme to match your application's design. This guide will show you how to create and use custom themes.

## Understanding Theme Structure

ButterPop.js themes are defined using CSS. Each theme is a collection of CSS rules that style the toast notification elements. The main components of a toast notification are:

- The toast container (`.butterpop-toast`)
- The icon (`.butterpop-icon`)
- The content area (`.butterpop-content`)
- The message (`.butterpop-message`)
- Action buttons (`.butterpop-action-btn`)
- The close button (`.butterpop-close`)
- The progress bar (`.butterpop-progress`)

## Creating a Custom Theme

There are two ways to create a custom theme:

### Method 1: Add CSS to Your Stylesheet

The simplest way to create a custom theme is to add CSS rules to your application's stylesheet:

```css
/* Define your custom theme */
.butterpop-toast.theme-mytheme {
  background: linear-gradient(135deg, #6e48aa, #9d50bb);
  color: white;
  border: none;
  border-radius: 10px;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}

/* Style the icon */
.butterpop-toast.theme-mytheme .butterpop-icon {
  color: rgba(255, 255, 255, 0.9);
}

/* Style the action buttons */
.butterpop-toast.theme-mytheme .butterpop-action-btn {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: none;
  border-radius: 4px;
  padding: 5px 12px;
  transition: background 0.2s;
}

.butterpop-toast.theme-mytheme .butterpop-action-btn:hover {
  background: rgba(255, 255, 255, 0.3);
}

/* Style the progress bar */
.butterpop-toast.theme-mytheme .butterpop-progress {
  background: rgba(255, 255, 255, 0.5);
}

/* Different colors for different notification types */
.butterpop-toast.theme-mytheme.success {
  background: linear-gradient(135deg, #28a745, #20c997);
}

.butterpop-toast.theme-mytheme.error {
  background: linear-gradient(135deg, #dc3545, #ff6b6b);
}

.butterpop-toast.theme-mytheme.warning {
  background: linear-gradient(135deg, #ffc107, #fd7e14);
}

.butterpop-toast.theme-mytheme.info {
  background: linear-gradient(135deg, #17a2b8, #0dcaf0);
}
```

### Method 2: Add CSS Dynamically

You can also add your custom theme dynamically using JavaScript:

```javascript
function addCustomTheme() {
  const style = document.createElement('style');
  style.textContent = `
    /* Define your custom theme */
    .butterpop-toast.theme-mytheme {
      background: linear-gradient(135deg, #6e48aa, #9d50bb);
      color: white;
      border: none;
      border-radius: 10px;
      box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
    }
    
    /* Style the icon */
    .butterpop-toast.theme-mytheme .butterpop-icon {
      color: rgba(255, 255, 255, 0.9);
    }
    
    /* Style the action buttons */
    .butterpop-toast.theme-mytheme .butterpop-action-btn {
      background: rgba(255, 255, 255, 0.2);
      color: white;
      border: none;
      border-radius: 4px;
      padding: 5px 12px;
      transition: background 0.2s;
    }
    
    .butterpop-toast.theme-mytheme .butterpop-action-btn:hover {
      background: rgba(255, 255, 255, 0.3);
    }
    
    /* Style the progress bar */
    .butterpop-toast.theme-mytheme .butterpop-progress {
      background: rgba(255, 255, 255, 0.5);
    }
    
    /* Different colors for different notification types */
    .butterpop-toast.theme-mytheme.success {
      background: linear-gradient(135deg, #28a745, #20c997);
    }
    
    .butterpop-toast.theme-mytheme.error {
      background: linear-gradient(135deg, #dc3545, #ff6b6b);
    }
    
    .butterpop-toast.theme-mytheme.warning {
      background: linear-gradient(135deg, #ffc107, #fd7e14);
    }
    
    .butterpop-toast.theme-mytheme.info {
      background: linear-gradient(135deg, #17a2b8, #0dcaf0);
    }
  `;
  document.head.appendChild(style);
}

// Add the custom theme when the page loads
document.addEventListener('DOMContentLoaded', addCustomTheme);
```

## Using Your Custom Theme

Once you've defined your custom theme, you can use it just like any built-in theme:

```javascript
// Use your custom theme for a specific toast
ButterPop.success("Operation completed successfully!", { 
  theme: "mytheme" 
});

// Or set it as the default theme for all toasts
ButterPop.configure({ 
  theme: "mytheme" 
});
```

## Advanced Theme Customization

### Adding Animations

You can add animations to your custom theme:

```css
@keyframes slide-in {
  from { transform: translateX(100%); opacity: 0; }
  to { transform: translateX(0); opacity: 1; }
}

@keyframes slide-out {
  from { transform: translateX(0); opacity: 1; }
  to { transform: translateX(100%); opacity: 0; }
}

.butterpop-toast.theme-mytheme {
  /* ... other styles ... */
  animation: slide-in 0.3s ease forwards;
}

.butterpop-toast.theme-mytheme.butterpop-exit {
  animation: slide-out 0.3s ease forwards;
}
```

### Dark Mode Support

You can make your theme adapt to dark mode:

```css
/* Light mode (default) */
.butterpop-toast.theme-mytheme {
  background: #f8f9fa;
  color: #212529;
  /* ... other styles ... */
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  .butterpop-toast.theme-mytheme {
    background: #343a40;
    color: #f8f9fa;
    /* ... other styles ... */
  }
}

/* Alternative: Support for .dark-mode class */
body.dark-mode .butterpop-toast.theme-mytheme {
  background: #343a40;
  color: #f8f9fa;
  /* ... other styles ... */
}
```

### Adding Special Effects

You can add special effects to make your theme stand out:

```css
/* Add a subtle pattern */
.butterpop-toast.theme-mytheme::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: url("data:image/svg+xml,%3Csvg width='20' height='20' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 0h20v20H0z' fill='%23ffffff' fill-opacity='0.05'/%3E%3C/svg%3E");
  pointer-events: none;
}

/* Add a glowing effect */
.butterpop-toast.theme-mytheme {
  /* ... other styles ... */
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2), 0 0 15px rgba(110, 72, 170, 0.5);
}
```

## Complete Example

Here's a complete example of a custom "Candy Shop" theme:

```javascript
// Add the custom theme
const style = document.createElement('style');
style.textContent = `
  @keyframes candy-float {
    0% { transform: translateY(0); }
    50% { transform: translateY(-5px); }
    100% { transform: translateY(0); }
  }
  
  .butterpop-toast.theme-candyshop {
    background: linear-gradient(135deg, #ffcce5, #fcdfff);
    color: #ad1283;
    border: none;
    border-radius: 20px;
    box-shadow: 0 10px 20px rgba(173, 18, 131, 0.15), 0 0 0 6px rgba(255, 255, 255, 0.8);
    font-family: 'Quicksand', 'Segoe UI', sans-serif;
    padding: 16px 22px;
    position: relative;
    overflow: hidden;
    animation: candy-float 3s ease-in-out infinite;
  }
  
  .butterpop-toast.theme-candyshop::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    right: -50%;
    bottom: -50%;
    background: radial-gradient(circle, rgba(255, 255, 255, 0.8) 10%, transparent 10.5%),
                radial-gradient(circle, rgba(255, 255, 255, 0.7) 10%, transparent 10.5%);
    background-size: 30px 30px;
    background-position: 0 0, 15px 15px;
    transform: rotate(30deg);
    opacity: 0.2;
    z-index: 0;
    pointer-events: none;
  }
  
  .butterpop-toast.theme-candyshop .butterpop-content {
    position: relative;
    z-index: 1;
  }
  
  .butterpop-toast.theme-candyshop .butterpop-message {
    font-size: 15px;
    font-weight: 600;
    letter-spacing: 0.3px;
  }
  
  .butterpop-toast.theme-candyshop .butterpop-icon {
    background: rgba(255, 255, 255, 0.8);
    border-radius: 50%;
    width: 34px;
    height: 34px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 15px;
    box-shadow: inset 0 0 0 3px rgba(173, 18, 131, 0.2);
  }
  
  .butterpop-toast.theme-candyshop.success {
    background: linear-gradient(135deg, #d8f8e1, #c9f4ff);
    color: #0d865f;
    box-shadow: 0 10px 20px rgba(13, 134, 95, 0.15), 0 0 0 6px rgba(255, 255, 255, 0.8);
  }
  
  .butterpop-toast.theme-candyshop.success .butterpop-icon {
    box-shadow: inset 0 0 0 3px rgba(13, 134, 95, 0.2);
  }
  
  .butterpop-toast.theme-candyshop.error {
    background: linear-gradient(135deg, #ffe1e1, #ffd4d4);
    color: #c53030;
    box-shadow: 0 10px 20px rgba(197, 48, 48, 0.15), 0 0 0 6px rgba(255, 255, 255, 0.8);
  }
  
  .butterpop-toast.theme-candyshop.error .butterpop-icon {
    box-shadow: inset 0 0 0 3px rgba(197, 48, 48, 0.2);
  }
  
  .butterpop-toast.theme-candyshop.warning {
    background: linear-gradient(135deg, #fff4d9, #ffebba);
    color: #cb6e17;
    box-shadow: 0 10px 20px rgba(203, 110, 23, 0.15), 0 0 0 6px rgba(255, 255, 255, 0.8);
  }
  
  .butterpop-toast.theme-candyshop.warning .butterpop-icon {
    box-shadow: inset 0 0 0 3px rgba(203, 110, 23, 0.2);
  }
  
  .butterpop-toast.theme-candyshop.info {
    background: linear-gradient(135deg, #d4edff, #bfe3ff);
    color: #0c70b4;
    box-shadow: 0 10px 20px rgba(12, 112, 180, 0.15), 0 0 0 6px rgba(255, 255, 255, 0.8);
  }
  
  .butterpop-toast.theme-candyshop.info .butterpop-icon {
    box-shadow: inset 0 0 0 3px rgba(12, 112, 180, 0.2);
  }
  
  .butterpop-toast.theme-candyshop .butterpop-action-btn {
    background: rgba(255, 255, 255, 0.8);
    border: none;
    border-radius: 30px;
    font-family: 'Quicksand', 'Segoe UI', sans-serif;
    font-weight: 600;
    font-size: 13px;
    padding: 6px 16px;
    color: inherit;
    box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
    transition: all 0.2s;
  }
  
  .butterpop-toast.theme-candyshop .butterpop-action-btn:hover {
    transform: translateY(-2px) scale(1.05);
    box-shadow: 0 5px 12px rgba(0, 0, 0, 0.15);
    background: rgba(255, 255, 255, 0.95);
  }
  
  .butterpop-toast.theme-candyshop .butterpop-progress {
    height: 6px;
    border-radius: 3px;
    background: rgba(255, 255, 255, 0.6);
    overflow: hidden;
    position: relative;
  }
  
  .butterpop-toast.theme-candyshop .butterpop-progress::after {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    height: 100%;
    width: 100%;
    background: repeating-linear-gradient(
      45deg,
      rgba(255, 255, 255, 0.2),
      rgba(255, 255, 255, 0.2) 10px,
      rgba(255, 255, 255, 0.4) 10px,
      rgba(255, 255, 255, 0.4) 20px
    );
    z-index: 1;
    animation: candy-progress 1s linear infinite;
  }
  
  @keyframes candy-progress {
    0% { background-position: 0 0; }
    100% { background-position: 20px 0; }
  }
`;
document.head.appendChild(style);

// Use the custom theme
ButterPop.success("Welcome to the Candy Shop!", { 
  theme: "candyshop",
  progress: true,
  duration: 5000
});
```

## Tips for Creating Great Themes

1. **Maintain Consistency**: Keep your theme consistent with your application's design language.
2. **Consider Accessibility**: Ensure good contrast between text and background colors.
3. **Test Different Toast Types**: Make sure your theme looks good with all toast types (success, error, warning, info).
4. **Test Responsiveness**: Ensure your theme works well on different screen sizes.
5. **Add Subtle Animations**: Subtle animations can enhance the user experience, but don't overdo it.
6. **Support Dark Mode**: If your application supports dark mode, make sure your theme does too.
7. **Test with Different Content**: Make sure your theme works well with short and long messages, and with action buttons.

## Sharing Your Theme

If you've created a great theme that you'd like to share with the community, consider submitting a pull request to the [ButterPop.js GitHub repository](https://github.com/Ayushx309/ButterPop.js). 