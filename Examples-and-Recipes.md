# Examples and Recipes

This page provides practical examples and recipes for common use cases with ButterPop.js.

## Form Validation Notifications

Show validation errors when a form is submitted:

```javascript
function validateForm() {
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;
  let isValid = true;
  
  if (!email.includes('@')) {
    ButterPop.error("Please enter a valid email address", {
      position: "top-center",
      theme: "material"
    });
    isValid = false;
  }
  
  if (password.length < 8) {
    ButterPop.error("Password must be at least 8 characters", {
      position: "top-center",
      theme: "material"
    });
    isValid = false;
  }
  
  if (isValid) {
    ButterPop.success("Form submitted successfully!");
    // Submit the form...
  }
  
  return isValid;
}

// Usage
document.getElementById('myForm').addEventListener('submit', function(e) {
  e.preventDefault();
  if (validateForm()) {
    this.submit();
  }
});
```

## API Request Notifications

Show loading, success, and error states for API requests:

```javascript
async function fetchData() {
  // Show loading notification
  const loadingId = ButterPop.info("Fetching data...", { 
    duration: 0,  // Won't auto-close
    closable: false,
    theme: "material"
  });
  
  try {
    const response = await fetch('https://api.example.com/data');
    
    // Remove loading notification
    ButterPop.remove(loadingId);
    
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    
    const data = await response.json();
    
    // Show success notification
    ButterPop.success("Data loaded successfully!", {
      duration: 3000,
      theme: "material"
    });
    
    return data;
  } catch (error) {
    // Remove loading notification
    ButterPop.remove(loadingId);
    
    // Show error notification with retry button
    ButterPop.error(`Failed to load data: ${error.message}`, {
      duration: 0,  // Won't auto-close
      theme: "material",
      actions: [{
        text: "Retry",
        callback: fetchData
      }]
    });
    
    throw error;
  }
}

// Usage
fetchData().then(data => {
  console.log('Data:', data);
}).catch(error => {
  console.error('Error:', error);
});
```

## Confirmation Dialog

Create a confirmation dialog using toast notifications:

```javascript
function confirmAction(message, onConfirm) {
  return new Promise((resolve) => {
    ButterPop.show({
      message: message,
      type: "warning",
      position: "center",
      duration: 0,  // Won't auto-close
      theme: "glassmorphism",
      closable: true,
      actions: [
        {
          text: "Cancel",
          callback: (toast) => {
            ButterPop.remove(toast.id);
            resolve(false);
          }
        },
        {
          text: "Confirm",
          callback: (toast) => {
            ButterPop.remove(toast.id);
            if (typeof onConfirm === 'function') onConfirm();
            resolve(true);
          }
        }
      ]
    });
  });
}

// Usage
document.getElementById('deleteButton').addEventListener('click', async function() {
  const confirmed = await confirmAction("Are you sure you want to delete this item?");
  if (confirmed) {
    // Perform the delete operation
    deleteItem();
  }
});
```

## Multi-Step Process Indicator

Track progress through a multi-step process:

```javascript
function showProcessStep(step, totalSteps) {
  // Remove any existing process notifications
  ButterPop.clear('top-center');
  
  // Calculate progress percentage
  const progress = (step / totalSteps) * 100;
  
  // Show the current step
  ButterPop.info(`Step ${step} of ${totalSteps}: ${getStepDescription(step)}`, {
    position: 'top-center',
    theme: 'material',
    duration: 0,  // Won't auto-close
    progress: true,
    progressColor: `linear-gradient(90deg, #4caf50 0%, #4caf50 ${progress}%, #e0e0e0 ${progress}%, #e0e0e0 100%)`,
    actions: [
      {
        text: step < totalSteps ? "Next" : "Finish",
        callback: () => {
          if (step < totalSteps) {
            processNextStep(step + 1, totalSteps);
          } else {
            completeProcess();
          }
        }
      }
    ]
  });
}

function getStepDescription(step) {
  const descriptions = [
    "Personal Information",
    "Contact Details",
    "Review",
    "Confirmation"
  ];
  return descriptions[step - 1] || `Step ${step}`;
}

function processNextStep(step, totalSteps) {
  // Process the current step...
  showProcessStep(step, totalSteps);
}

function completeProcess() {
  ButterPop.clear('top-center');
  ButterPop.success("Process completed successfully!", {
    position: 'top-center',
    theme: 'material'
  });
}

// Start the process
showProcessStep(1, 4);
```

## Auto-Save Indicator

Show an auto-save status indicator:

```javascript
let saveTimeout;
let saveStatus = 'saved'; // 'saved', 'saving', 'error'
let saveToastId = null;

function autoSave(content) {
  // Clear any existing timeout
  clearTimeout(saveTimeout);
  
  // Update status to saving
  updateSaveStatus('saving');
  
  // Set a timeout to simulate saving
  saveTimeout = setTimeout(() => {
    // Simulate API call
    saveToAPI(content)
      .then(() => {
        updateSaveStatus('saved');
      })
      .catch((error) => {
        console.error('Save error:', error);
        updateSaveStatus('error');
      });
  }, 1000);
}

function updateSaveStatus(status) {
  saveStatus = status;
  
  // Remove existing toast if any
  if (saveToastId) {
    ButterPop.remove(saveToastId);
    saveToastId = null;
  }
  
  // Show appropriate toast based on status
  if (status === 'saving') {
    saveToastId = ButterPop.info("Saving...", {
      position: 'bottom-right',
      theme: 'minimal',
      duration: 0,
      closable: false
    });
  } else if (status === 'saved') {
    saveToastId = ButterPop.success("Changes saved", {
      position: 'bottom-right',
      theme: 'minimal',
      duration: 3000
    });
  } else if (status === 'error') {
    saveToastId = ButterPop.error("Failed to save changes", {
      position: 'bottom-right',
      theme: 'minimal',
      duration: 0,
      actions: [{
        text: "Retry",
        callback: () => {
          updateSaveStatus('saving');
          saveToAPI(document.getElementById('editor').value)
            .then(() => updateSaveStatus('saved'))
            .catch(() => updateSaveStatus('error'));
        }
      }]
    });
  }
}

function saveToAPI(content) {
  // Simulate API call
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (Math.random() > 0.1) { // 90% success rate
        resolve();
      } else {
        reject(new Error('Save failed'));
      }
    }, 1000);
  });
}

// Usage
document.getElementById('editor').addEventListener('input', function() {
  autoSave(this.value);
});
```

## Notification Queue Management

Manage a queue of important notifications:

```javascript
class NotificationManager {
  constructor() {
    this.queue = [];
    this.isDisplaying = false;
    
    // Configure global settings
    ButterPop.configure({
      position: 'top-right',
      theme: 'material',
      duration: 5000,
      maxVisible: 1  // Only show one at a time
    });
  }
  
  addNotification(message, type = 'info', options = {}) {
    // Add to queue
    this.queue.push({ message, type, options });
    
    // If not currently displaying, show next
    if (!this.isDisplaying) {
      this.showNext();
    }
  }
  
  showNext() {
    if (this.queue.length === 0) {
      this.isDisplaying = false;
      return;
    }
    
    this.isDisplaying = true;
    const { message, type, options } = this.queue.shift();
    
    // Merge with default options
    const finalOptions = {
      ...options,
      onClose: () => {
        // When closed, show the next notification
        setTimeout(() => this.showNext(), 300);
        
        // Call the original onClose if provided
        if (typeof options.onClose === 'function') {
          options.onClose();
        }
      }
    };
    
    // Show the notification
    switch (type) {
      case 'success':
        ButterPop.success(message, finalOptions);
        break;
      case 'error':
        ButterPop.error(message, finalOptions);
        break;
      case 'warning':
        ButterPop.warning(message, finalOptions);
        break;
      default:
        ButterPop.info(message, finalOptions);
        break;
    }
  }
  
  clearAll() {
    this.queue = [];
    ButterPop.clearAll();
    this.isDisplaying = false;
  }
}

// Usage
const notifications = new NotificationManager();

// Add some notifications
notifications.addNotification("First notification", "info");
notifications.addNotification("Operation successful", "success");
notifications.addNotification("Warning: Low disk space", "warning");
notifications.addNotification("Error occurred", "error");
```

## Custom Animation Effects

Create custom animation effects for your toasts:

```javascript
// Add custom CSS to your page
const style = document.createElement('style');
style.textContent = `
  .butterpop-bounce-in {
    opacity: 0;
    transform: scale(0.5);
  }
  
  .butterpop-bounce-out {
    opacity: 0;
    transform: scale(1.5);
  }
  
  .butterpop-flip-in {
    opacity: 0;
    transform: perspective(400px) rotateX(90deg);
  }
  
  .butterpop-flip-out {
    opacity: 0;
    transform: perspective(400px) rotateX(-90deg);
  }
`;
document.head.appendChild(style);

// Configure ButterPop to use your custom animations
function showWithAnimation(animationType) {
  let showClass, hideClass;
  
  switch (animationType) {
    case 'bounce':
      showClass = 'butterpop-bounce-in';
      hideClass = 'butterpop-bounce-out';
      break;
    case 'flip':
      showClass = 'butterpop-flip-in';
      hideClass = 'butterpop-flip-out';
      break;
    default:
      showClass = 'butterpop-enter';
      hideClass = 'butterpop-exit';
  }
  
  ButterPop.info(`This toast uses ${animationType} animation`, {
    showClass: showClass,
    hideClass: hideClass,
    theme: 'material'
  });
}

// Usage
showWithAnimation('bounce');
setTimeout(() => showWithAnimation('flip'), 2000);
```

These examples should help you implement common patterns with ButterPop.js in your applications. 