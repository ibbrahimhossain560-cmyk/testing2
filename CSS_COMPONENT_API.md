# MailPro Nafij CSS Component Library - Agent API Documentation

## Overview
This document provides all agents with the complete CSS component library reference for Phase 2 and beyond.

**Master CSS File:** `/static/style.css`
**Status:** Consolidated, tested, and ready for integration

## Core Design Tokens

### Color Palette
```css
/* Primary Brand Colors */
--color-indigo: #667eea;        /* Primary brand */
--color-purple: #764ba2;        /* Secondary brand */
--color-blue: #5a67d8;          /* Tertiary brand */

/* Status Colors */
--color-success: #10b981;       /* Green */
--color-warning: #f59e0b;       /* Orange */
--color-error: #ef4444;         /* Red */
--color-info: #3b82f6;          /* Blue */

/* Light Theme */
--color-light-bg: #f8f9fc;
--color-light-secondary: #ffffff;
--color-light-tertiary: #f0f2f7;

/* Text */
--color-text-primary: #1a202c;
--color-text-secondary: #4a5568;
--color-text-tertiary: #718096;

/* Borders */
--color-border-light: #e2e8f0;
```

### Spacing System (8px base)
```css
--spacing-xs: 0.25rem;  /* 4px */
--spacing-sm: 0.5rem;   /* 8px */
--spacing-md: 1rem;     /* 16px */
--spacing-lg: 1.5rem;   /* 24px */
--spacing-xl: 2rem;     /* 32px */
--spacing-2xl: 3rem;    /* 48px */
--spacing-3xl: 4rem;    /* 64px */
```

### Border Radius (Claymorphism)
```css
--radius-sm: 0.375rem;  /* 6px */
--radius-md: 0.5rem;    /* 8px */
--radius-lg: 1rem;      /* 16px */
--radius-xl: 1.5rem;    /* 24px */
--radius-full: 9999px;  /* Pill-shaped */
```

### Animation Timing
```css
--transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1);
--transition-normal: 300ms cubic-bezier(0.4, 0, 0.2, 1);
--transition-slow: 500ms cubic-bezier(0.4, 0, 0.2, 1);
```

### Shadows (Elevation System)
```css
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.04);
--shadow-md: 0 4px 6px rgba(0, 0, 0, 0.07);
--shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
--shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.1);
--shadow-glass: 0 8px 32px rgba(31, 38, 135, 0.15);
```

## Button Component Library

### Basic Button Classes
```html
<!-- Primary Button -->
<button class="mailpro-btn mailpro-btn-primary">Login</button>
<a href="/auth" class="mailpro-btn mailpro-btn-primary">Connect Account</a>

<!-- Secondary Button -->
<button class="mailpro-btn mailpro-btn-secondary">Cancel</button>

<!-- Success Button -->
<button class="mailpro-btn mailpro-btn-success">Save</button>

<!-- Danger Button -->
<button class="mailpro-btn mailpro-btn-danger">Delete</button>

<!-- Outline Button -->
<button class="mailpro-btn mailpro-btn-outline">Learn More</button>
```

### Button Sizes
```html
<button class="mailpro-btn mailpro-btn-primary mailpro-btn-sm">Small</button>
<button class="mailpro-btn mailpro-btn-primary">Medium (Default)</button>
<button class="mailpro-btn mailpro-btn-primary mailpro-btn-lg">Large</button>
<button class="mailpro-btn mailpro-btn-primary mailpro-btn-block">Full Width</button>
```

### Button States
```html
<!-- Hover: Automatic translateY(-2px) + shadow elevation -->
<!-- Active: Automatic back to baseline -->
<!-- Disabled -->
<button class="mailpro-btn mailpro-btn-primary" disabled>Disabled</button>

<!-- Loading (shows spinner) -->
<button class="mailpro-btn mailpro-btn-primary loading">Loading...</button>
```

### Legacy Compatibility
```html
<!-- These still work (backwards compatible) -->
<button class="btn btn-primary">Old Style Button</button>
<button class="btn-success">Old Success</button>
```

## Card Component Library

### Basic Card
```html
<div class="mailpro-card">
  <h2>Card Title</h2>
  <p>Card content here</p>
</div>
```

### Card with Sections
```html
<div class="mailpro-card">
  <div class="card-header">
    <h3>Header Section</h3>
  </div>
  <div class="card-body">
    <!-- Main content -->
  </div>
  <div class="card-footer">
    <button class="mailpro-btn mailpro-btn-primary">Action</button>
  </div>
</div>
```

### Card Variants
```html
<!-- Primary (Indigo border) -->
<div class="mailpro-card mailpro-card-primary">...</div>

<!-- Success (Green border) -->
<div class="mailpro-card mailpro-card-success">...</div>

<!-- Danger (Red border) -->
<div class="mailpro-card mailpro-card-danger">...</div>

<!-- Warning (Orange border) -->
<div class="mailpro-card mailpro-card-warning">...</div>

<!-- Info (Blue border) -->
<div class="mailpro-card mailpro-card-info">...</div>
```

## Form Component Library

### Form Group
```html
<div class="form-group">
  <label for="email">Email Address</label>
  <input type="email" id="email" class="form-control" placeholder="Enter email">
  <small class="help-text">We'll never share your email</small>
</div>
```

### Form Row (Multi-column)
```html
<div class="form-row">
  <div class="form-group">
    <label for="fname">First Name</label>
    <input type="text" id="fname" class="form-control">
  </div>
  <div class="form-group">
    <label for="lname">Last Name</label>
    <input type="text" id="lname" class="form-control">
  </div>
</div>
<!-- Responsive: 1 column on mobile, 2 on tablet, 3 on desktop -->
```

### Form Validation
```html
<!-- Valid input shows green border -->
<input type="email" class="form-control" value="user@example.com" required>

<!-- Invalid input shows red border -->
<input type="email" class="form-control" value="invalid" required>
<small class="form-error">Please enter a valid email</small>

<!-- Success message -->
<small class="form-success">Email verified!</small>
```

### Checkbox & Radio
```html
<div class="form-group">
  <label>
    <input type="checkbox"> I agree to terms
  </label>
</div>

<div class="form-group">
  <label>
    <input type="radio" name="option" value="1"> Option 1
  </label>
  <label>
    <input type="radio" name="option" value="2"> Option 2
  </label>
</div>
```

## Navigation Component Library

### Navbar
```html
<header class="mailpro-navbar" role="banner">
  <a href="/" class="mailpro-logo-link">
    <img src="/logo.svg" alt="Logo" class="mailpro-logo-img">
    <span class="mailpro-logo-text">Brand Name</span>
  </a>
  
  <!-- Desktop Navigation -->
  <nav class="mailpro-nav">
    <a href="/page1" class="mailpro-nav-link">Page 1</a>
    <a href="/page2" class="mailpro-nav-link">Page 2</a>
    <a href="/page3" class="mailpro-nav-link active">Active Page</a>
  </nav>
  
  <!-- Right Side Actions -->
  <div class="mailpro-header-right">
    <button id="themeToggle" class="mailpro-btn-theme-toggle">🌙</button>
  </div>
  
  <!-- Mobile Menu Toggle -->
  <button class="menu-toggle" onclick="toggleMenu()">
    <span></span>
    <span></span>
    <span></span>
  </button>
</header>
```

### Mobile Menu Toggle JavaScript
```javascript
function toggleMenu() {
  const toggle = document.querySelector('.menu-toggle');
  const nav = document.querySelector('.mailpro-nav');
  toggle.classList.toggle('active');
  nav.classList.toggle('active');
}
```

## Alert Component Library

### Basic Alerts
```html
<!-- Success Alert -->
<div class="alert alert-success">
  <span>✓ Operation completed successfully!</span>
</div>

<!-- Danger Alert -->
<div class="alert alert-danger">
  <span>✗ An error occurred. Please try again.</span>
</div>

<!-- Warning Alert -->
<div class="alert alert-warning">
  <span>⚠ Warning: This action cannot be undone.</span>
</div>

<!-- Info Alert -->
<div class="alert alert-info">
  <span>ℹ Information: You have 3 new messages.</span>
</div>
```

### Alert with Close Button
```html
<div class="alert alert-success">
  <span>Success message</span>
  <button class="alert-close" onclick="this.parentElement.style.display='none'">×</button>
</div>
```

### Status Messages (Initially Hidden)
```html
<div class="status-message success" id="successMsg">
  Profile updated successfully!
</div>

<!-- Show it via JavaScript -->
<script>
  document.getElementById('successMsg').style.display = 'block';
</script>
```

## Table Component Library

### Basic Table
```html
<div class="table-container">
  <table>
    <thead>
      <tr>
        <th>Name</th>
        <th>Email</th>
        <th>Status</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>John Doe</td>
        <td>john@example.com</td>
        <td>
          <span class="status status-public">Active</span>
        </td>
        <td>
          <button class="mailpro-btn mailpro-btn-sm mailpro-btn-primary">Edit</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

### Status Badges
```html
<!-- Premium Status -->
<span class="status status-premium">Premium</span>

<!-- Public Status -->
<span class="status status-public">Public</span>
```

## Badge Component Library

### Badges
```html
<!-- Primary Badge -->
<span class="mailpro-badge mailpro-badge-primary">Primary</span>

<!-- Success Badge -->
<span class="mailpro-badge mailpro-badge-success">Success</span>

<!-- Danger Badge -->
<span class="mailpro-badge mailpro-badge-danger">Danger</span>

<!-- Warning Badge -->
<span class="mailpro-badge mailpro-badge-warning">Warning</span>

<!-- Info Badge -->
<span class="mailpro-badge mailpro-badge-info">Info</span>
```

## Progress Bar Component

```html
<div class="mailpro-progress">
  <div class="mailpro-progress-bar" style="width: 65%"></div>
</div>

<!-- Label it -->
<div class="mailpro-progress">
  <div class="mailpro-progress-bar" style="width: 45%"></div>
</div>
<small>45% Complete</small>
```

## Utility Classes Reference

### Display Utilities
```html
<div class="d-none">Hidden</div>
<div class="d-block">Block</div>
<div class="d-inline-block">Inline Block</div>
<div class="d-flex">Flexbox</div>
<div class="d-grid">Grid</div>
```

### Flexbox Utilities
```html
<div class="d-flex flex-row justify-center items-center gap-md">
  <button>Button 1</button>
  <button>Button 2</button>
</div>
```

### Spacing Utilities
```html
<div class="m-0">No margin</div>
<div class="mx-auto">Centered (auto margins)</div>
<div class="mb-lg">Large bottom margin</div>
<div class="mt-xl">Extra large top margin</div>
<div class="p-md">Medium padding</div>
```

### Text Utilities
```html
<h1 class="text-center text-bold text-indigo">Centered Bold Title</h1>
<p class="text-muted text-italic">Muted italic text</p>
<span class="text-success">Success text</span>
<span class="text-danger">Danger text</span>
```

### Background & Border Utilities
```html
<div class="bg-light">Light background</div>
<div class="bg-success">Success background</div>
<div class="border border-indigo">Indigo border</div>
<div class="rounded-lg">Rounded corners</div>
<div class="shadow-lg">Large shadow</div>
```

### Opacity Utilities
```html
<div class="opacity-50">50% opacity</div>
<div class="opacity-75">75% opacity</div>
```

## Responsive Breakpoint System

### Mobile First Strategy
```css
/* Default (mobile): 0-639px */
/* Small devices: 640px+ */
/* Tablets: 768px+ */
/* Desktops: 1024px+ */
/* Large desktops: 1280px+ */
```

### Grid Responsive
```html
<div class="mailpro-grid">
  <!-- 1 column on mobile, 2 on 640px+, 3 on 768px+, 4 on 1024px+ -->
</div>

<div class="features">
  <!-- Auto-fit min 300px columns -->
</div>
```

### Mobile Layout Example
```html
<!-- Single column on mobile, multi-column on tablet+ -->
<div class="mailpro-grid">
  <div class="mailpro-card">Column 1</div>
  <div class="mailpro-card">Column 2</div>
  <div class="mailpro-card">Column 3</div>
</div>
```

## Animation Classes

### Fade Animations
```html
<div class="animate-fade-in">Fades in</div>
<div class="animate-fade-out">Fades out</div>
```

### Slide Animations
```html
<div class="animate-slide-in">Slides in from left</div>
<div class="animate-slide-in-right">Slides in from right</div>
<div class="animate-slide-up">Slides up from bottom</div>
```

### Special Animations
```html
<div class="animate-pulse">Pulsing effect</div>
<div class="animate-float">Floating effect</div>
<div class="animate-bounce">Bouncing effect</div>
```

## Dark Mode Implementation

### HTML Structure (No Changes Needed)
The dark mode is automatic via CSS media queries and theme toggle button.

### Manual Dark Mode Toggle
```html
<!-- Add button to page -->
<button id="themeToggle" class="mailpro-btn-theme-toggle" onclick="toggleDarkMode()">🌙</button>

<!-- JavaScript to handle toggle -->
<script>
  function toggleDarkMode() {
    document.body.classList.toggle('dark-mode');
    localStorage.setItem('theme', document.body.classList.contains('dark-mode') ? 'dark' : 'light');
  }
  
  // Load saved preference
  if (localStorage.getItem('theme') === 'dark' || 
      (!localStorage.getItem('theme') && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
    document.body.classList.add('dark-mode');
  }
</script>
```

## Layout Components

### Container
```html
<div class="container">
  <!-- Max-width: 1280px, responsive padding -->
</div>
```

### Page Wrapper
```html
<div class="page-wrapper">
  <header>...</header>
  <div class="page-content">
    <!-- Content here gets flex: 1 -->
  </div>
  <footer>...</footer>
</div>
```

### Grid Layout
```html
<div class="mailpro-grid">
  <!-- Auto-fit columns with 300px minimum -->
</div>

<div class="mailpro-row">
  <!-- Flexbox row with gap -->
</div>

<div class="mailpro-col">
  <!-- Flex column item -->
</div>
```

## Accessibility Features

### Focus Visible
```css
/* Automatic on all interactive elements */
button:focus-visible { outline: 3px solid indigo; }
```

### Skip Link
```html
<a href="#main-content" class="skip-link">Skip to main content</a>
<main id="main-content">
  <!-- Page content -->
</main>
```

### High Contrast Mode
```css
/* Automatically increases border width and contrast in high contrast mode */
@media (prefers-contrast: more) {
  /* Enhanced styles applied automatically */
}
```

### Reduced Motion
```css
/* All animations automatically disabled for users with prefers-reduced-motion */
@media (prefers-reduced-motion: reduce) {
  /* Animations set to 0.01ms */
}
```

## Integration Checklist for Agents

When adding new components, ensure:
- [ ] Use `.mailpro-*` naming convention
- [ ] Use CSS variables for colors/spacing
- [ ] Include hover/active states
- [ ] Add focus-visible styling
- [ ] Test at all breakpoints
- [ ] Ensure mobile touch targets are ≥ 48x48px
- [ ] Maintain dark mode support
- [ ] Include accessibility attributes in HTML

## Performance Tips

1. **Use CSS Variables**: Allows dynamic theme switching without repainting
2. **Combine Selectors**: Reduce specificity conflicts
3. **Use Animations Sparingly**: Stick to 200-300ms for best UX
4. **Leverage Flexbox/Grid**: More performant than floats
5. **Minimize Box Shadows**: Can impact performance on older devices

## Questions & Support

For questions about component usage, refer to:
- Component library sections in main CSS file
- Example HTML in static/*.html files
- This documentation file

---

**Last Updated:** 2026-04-28
**CSS Version:** 2.0 (Consolidated)
**Status:** Ready for Agent Integration
