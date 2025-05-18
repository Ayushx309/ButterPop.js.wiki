# Themes Gallery

ButterPop.js comes with 41 beautiful built-in themes. This page showcases all available themes and how to use them.

## Using Themes

To apply a theme to a toast notification, use the `theme` option:

```javascript
// Apply a theme to a specific toast
ButterPop.success("Operation completed!", { theme: "glassmorphism" });

// Set a default theme for all toasts
ButterPop.configure({ theme: "material" });
```

## Available Themes

Here's a complete list of all 41 built-in themes:

### Basic Themes

1. **default** - Clean, simple style with colored borders
   ```javascript
   ButterPop.info("Default theme", { theme: "default" });
   ```

2. **minimal** - Subtle, minimalist style with thin borders
   ```javascript
   ButterPop.info("Minimal theme", { theme: "minimal" });
   ```

3. **dark** - Dark background with light text, suitable for light websites
   ```javascript
   ButterPop.info("Dark theme", { theme: "dark" });
   ```

4. **light** - Light background with dark text, suitable for dark websites
   ```javascript
   ButterPop.info("Light theme", { theme: "light" });
   ```

### Modern Themes

5. **glassmorphism** - Modern frosted glass effect with transparency
   ```javascript
   ButterPop.info("Glassmorphism theme", { theme: "glassmorphism" });
   ```

6. **material** - Google Material Design inspired with shadows and transitions
   ```javascript
   ButterPop.info("Material theme", { theme: "material" });
   ```

7. **gradient** - Smooth color gradients based on notification type
   ```javascript
   ButterPop.info("Gradient theme", { theme: "gradient" });
   ```

8. **rounded** - Pill-shaped toasts with fully rounded corners
   ```javascript
   ButterPop.info("Rounded theme", { theme: "rounded" });
   ```

9. **neumorphism** - Soft UI/Neumorphic design with adaptive light/dark mode support
   ```javascript
   ButterPop.info("Neumorphism theme", { theme: "neumorphism" });
   ```

### Creative Themes

10. **neon** - Glowing borders with colorful text shadows
    ```javascript
    ButterPop.info("Neon theme", { theme: "neon" });
    ```

11. **retro** - Vintage computer/pixel art inspired style
    ```javascript
    ButterPop.info("Retro theme", { theme: "retro" });
    ```

12. **cyberpunk** - Futuristic neon style with scan lines and glowing effects
    ```javascript
    ButterPop.info("Cyberpunk theme", { theme: "cyberpunk" });
    ```

13. **pastel** - Soft, gentle colors with smooth corners and subtle shadows
    ```javascript
    ButterPop.info("Pastel theme", { theme: "pastel" });
    ```

14. **terminal** - Command-line inspired theme with monospace font and console aesthetics
    ```javascript
    ButterPop.info("Terminal theme", { theme: "terminal" });
    ```

15. **elegant** - Sophisticated typography with subtle bottom borders and serif fonts
    ```javascript
    ButterPop.info("Elegant theme", { theme: "elegant" });
    ```

16. **bubble** - Speech bubble style with triangular tail and rounded corners
    ```javascript
    ButterPop.info("Bubble theme", { theme: "bubble" });
    ```

17. **forest** - Nature-inspired dark green theme with leaf pattern texture
    ```javascript
    ButterPop.info("Forest theme", { theme: "forest" });
    ```

18. **futuristic** - High-tech UI with gradients, accents, and modern typography
    ```javascript
    ButterPop.info("Futuristic theme", { theme: "futuristic" });
    ```

19. **comic** - Fun cartoon-style design with speech bubbles and bold outlines
    ```javascript
    ButterPop.info("Comic theme", { theme: "comic" });
    ```

20. **luxury** - Premium dark theme with gold accents and subtle gradients
    ```javascript
    ButterPop.info("Luxury theme", { theme: "luxury" });
    ```

### Artistic Themes

21. **neon-brutalism** - Bold, skewed design with bright contrasting colors and thick outlines
    ```javascript
    ButterPop.info("Neon Brutalism theme", { theme: "neon-brutalism" });
    ```

22. **monochrome** - Minimalist black and white design with geometric accents
    ```javascript
    ButterPop.info("Monochrome theme", { theme: "monochrome" });
    ```

23. **candy** - Sweet, colorful design with dotted patterns and soft gradients
    ```javascript
    ButterPop.info("Candy theme", { theme: "candy" });
    ```

24. **aqua** - Water-inspired theme with ocean gradients and wave effects
    ```javascript
    ButterPop.info("Aqua theme", { theme: "aqua" });
    ```

25. **nordic** - Clean Scandinavian design with minimal colors and crisp aesthetics
    ```javascript
    ButterPop.info("Nordic theme", { theme: "nordic" });
    ```

26. **blueprint** - Technical drawing style with grid backgrounds and structured layout
    ```javascript
    ButterPop.info("Blueprint theme", { theme: "blueprint" });
    ```

27. **paper** - Paper texture with folded corner effect and subtle patterns
    ```javascript
    ButterPop.info("Paper theme", { theme: "paper" });
    ```

28. **origami** - Paper-fold inspired design with sharp angles and geometric patterns
    ```javascript
    ButterPop.info("Origami theme", { theme: "origami" });
    ```

### Visual Effect Themes

29. **sunset** - Warm gradient colors inspired by sunset with soft light effects
    ```javascript
    ButterPop.info("Sunset theme", { theme: "sunset" });
    ```

30. **holographic** - Iridescent metallic effect with rainbow highlights and reflections
    ```javascript
    ButterPop.info("Holographic theme", { theme: "holographic" });
    ```

31. **chalk** - Chalkboard texture with handwritten style text and rustic appeal
    ```javascript
    ButterPop.info("Chalk theme", { theme: "chalk" });
    ```

32. **aurora** - Northern lights inspired with flowing gradients and soft glows
    ```javascript
    ButterPop.info("Aurora theme", { theme: "aurora" });
    ```

33. **corporate** - Professional business-like design with clean lines and subtle accents
    ```javascript
    ButterPop.info("Corporate theme", { theme: "corporate" });
    ```

34. **zen** - Minimalist, calm design with subtle gradient accents and balanced aesthetics
    ```javascript
    ButterPop.info("Zen theme", { theme: "zen" });
    ```

35. **frost** - Translucent frosted glass effect with subtle shadows and light reflections
    ```javascript
    ButterPop.info("Frost theme", { theme: "frost" });
    ```

### Premium Themes

36. **velvet** - Rich, luxurious dark theme with elegant typography and gradient accents
    ```javascript
    ButterPop.info("Velvet theme", { theme: "velvet" });
    ```

37. **quantum** - Futuristic sci-fi inspired theme with animated gradients and tech aesthetics
    ```javascript
    ButterPop.info("Quantum theme", { theme: "quantum" });
    ```

38. **neon-glow** - Vibrant glowing text with colorful shadows and pulsing effects
    ```javascript
    ButterPop.info("Neon Glow theme", { theme: "neon-glow" });
    ```

39. **watercolor** - Soft, artistic style with gradient backgrounds and subtle texture
    ```javascript
    ButterPop.info("Watercolor theme", { theme: "watercolor" });
    ```

40. **vintage** - Retro-inspired design with aged paper texture and classic typography
    ```javascript
    ButterPop.info("Vintage theme", { theme: "vintage" });
    ```

41. **pixel** - 8-bit style design with pixelated aesthetics and game-inspired colors
    ```javascript
    ButterPop.info("Pixel theme", { theme: "pixel" });
    ```

42. **handwritten** - Casual note-like appearance with handwritten font and paper texture
    ```javascript
    ButterPop.info("Handwritten theme", { theme: "handwritten" });
    ```

## Dark Mode Support

Some themes (like `neumorphism`) automatically adapt to dark mode when your website has a `.dark-mode` class on the body element or when the user's system is set to dark mode.

## Creating Custom Themes

If you want to create your own theme, check out the [Custom Themes](Custom-Themes) guide. 