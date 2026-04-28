# Quick CSS Reference for All Agents

## AGENT 1: Admin Dashboard Enhancement

### CSS Classes You'll Need
```html
<!-- Statistics Cards -->
<div class="stats">
  <div class="stat-card animate-fade-in">
    <div class="stat-number">42</div>
    <div class="stat-label">Active Accounts</div>
  </div>
</div>

<!-- Admin Buttons -->
<button class="mailpro-btn mailpro-btn-primary">Save</button>
<button class="mailpro-btn mailpro-btn-danger">Delete</button>

<!-- Admin Table -->
<div class="table-container">
  <table>
    <thead>
      <tr>
        <th>Email</th>
        <th>Status</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="email">user@example.com</td>
        <td><span class="status status-premium">Premium</span></td>
        <td class="actions">
          <button class="mailpro-btn mailpro-btn-sm mailpro-btn-primary">Edit</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>

<!-- Lock Modal Card -->
<div class="mailpro-card mailpro-card-danger">
  <div class="card-header">
    <h3>Lock Account</h3>
  </div>
  <div class="card-body">
    <div class="form-group">
      <label for="lockReason">Reason:</label>
      <input type="text" id="lockReason" class="form-control">
    </div>
  </div>
  <div class="card-footer">
    <button class="mailpro-btn mailpro-btn-danger">Confirm Lock</button>
  </div>
</div>
```

### Key Classes
- `.stat-card` - Statistics display
- `.stats` - Statistics grid (responsive)
- `.status-badge` - Status indicator
- `.table-container` - Table wrapper
- `.mailpro-card` - Card container
- `.mailpro-btn-danger` - Danger button (red)

### Animations
- `animate-fade-in` - Fade in effect for stat cards
- `animate-pulse` - Pulse effect for loading states

---

## AGENT 2: Inbox Reader Upgrade

### CSS Classes You'll Need
```html
<!-- Email List -->
<div class="email-list">
  <div class="email-item">
    <div class="email-from">sender@example.com</div>
    <div class="email-subject">Email Subject</div>
    <div class="email-snippet">Email preview text...</div>
    <div class="email-date">2 hours ago</div>
  </div>
</div>

<!-- Email Detail View -->
<div class="email-detail">
  <h3>Email Subject</h3>
  <div class="email-meta">
    <p><strong>From:</strong> sender@example.com</p>
    <p><strong>To:</strong> recipient@example.com</p>
    <p><strong>Date:</strong> April 28, 2026</p>
  </div>
  <div class="email-body">
    <pre>Email content here...</pre>
  </div>
</div>

<!-- View Mode Buttons -->
<div class="mailpro-button-group">
  <button class="mailpro-btn mailpro-btn-primary">Raw Email</button>
  <button class="mailpro-btn mailpro-btn-secondary">HTML View</button>
  <button class="mailpro-btn mailpro-btn-secondary">Text View</button>
</div>

<!-- Success/Error Messages -->
<div class="alert alert-success">✓ Email loaded successfully</div>
<div class="alert alert-danger">✗ Error loading email</div>
<div class="alert alert-info">ℹ This email contains HTML</div>
```

### Key Classes
- `.email-list` - Email list container
- `.email-item` - Individual email item
- `.email-detail` - Email detail view
- `.email-meta` - Email metadata section
- `.email-body` - Email content body
- `.alert` - Alert messages (success/danger/info)
- `.mailpro-button-group` - Button group layout

### Animations
- `slideInDown` - Alert entrance animation (auto)
- `animate-fade-in` - Fade in email content

---

## AGENT 4: SEO & Content Pages

### CSS Classes You'll Need
```html
<!-- Hero Section -->
<div class="mailpro-card mailpro-cta-card mailpro-hero-section">
  <h2 class="mailpro-section-title">Page Title</h2>
  <p class="mailpro-description">Page description text</p>
  <div class="mailpro-button-group">
    <a href="#" class="mailpro-btn mailpro-btn-primary mailpro-btn-lg">
      Call to Action
    </a>
  </div>
</div>

<!-- Features Grid -->
<div class="mailpro-features" id="features-section">
  <h2 class="mailpro-section-title mailpro-features-heading">Features</h2>
  <div class="mailpro-feature-card">
    <h3 class="mailpro-feature-title">Feature Title</h3>
    <p class="mailpro-feature-description">Feature description</p>
  </div>
</div>

<!-- Footer -->
<footer class="mailpro-footer">
  <div class="mailpro-footer-content">
    <div class="mailpro-footer-section">
      <h3 class="mailpro-footer-title">Section</h3>
      <nav class="mailpro-footer-nav">
        <a href="#" class="mailpro-footer-link">Link</a>
        <a href="#" class="mailpro-footer-link">Link</a>
      </nav>
    </div>
  </div>
  <div class="mailpro-footer-bottom">
    <p class="mailpro-copyright">Copyright 2026</p>
  </div>
</footer>

<!-- Author/Credits Page -->
<div class="mailpro-card">
  <div class="card-header">
    <h2>Author Information</h2>
  </div>
  <div class="card-body">
    <p>Author bio and details</p>
  </div>
</div>
```

### Key Classes
- `.mailpro-card` - Card container
- `.mailpro-section-title` - Section heading
- `.mailpro-features` - Feature grid
- `.mailpro-feature-card` - Feature item
- `.mailpro-footer` - Footer container
- `.mailpro-button-group` - Button group
- `.mailpro-description` - Description text

### Utility Classes for Content
- `.text-center` - Center text
- `.text-bold` - Bold text
- `.text-muted` - Muted/gray text
- `.mb-lg`, `.mt-xl` - Spacing
- `.rounded-lg` - Rounded corners
- `.shadow-lg` - Large shadow

---

## AGENT 5: Security & Critical Bug Fixes

### CSS Classes You'll Need
```html
<!-- Logout Button -->
<button class="mailpro-btn mailpro-btn-danger" onclick="logout()">
  Logout
</button>

<!-- Security Alerts -->
<div class="alert alert-danger">
  ✗ Security Warning: Invalid session
</div>

<div class="alert alert-warning">
  ⚠ Your session will expire in 5 minutes
</div>

<!-- Login Form -->
<div class="mailpro-card">
  <h2>Admin Login</h2>
  <div class="form-group">
    <label for="password">Admin Password:</label>
    <input type="password" id="password" class="form-control">
    <small class="form-error" id="errorMsg" style="display:none;">
      Invalid credentials
    </small>
  </div>
  <button class="mailpro-btn mailpro-btn-primary">Login</button>
</div>

<!-- Form Validation -->
<div class="form-group">
  <label>Email Address:</label>
  <input type="email" class="form-control" required>
  <small class="form-error">Please enter a valid email</small>
</div>

<!-- Rate Limiting Message -->
<div class="alert alert-warning">
  ⚠ Too many login attempts. Try again in 15 minutes.
</div>
```

### Key Classes
- `.mailpro-btn-danger` - Danger button (red, for logout)
- `.alert-danger` - Error alert
- `.alert-warning` - Warning alert
- `.form-error` - Error message
- `.form-control` - Form input
- `.mailpro-card` - Form container

### Focus on Accessibility
- All buttons have focus rings (automatic with `.mailpro-btn`)
- All form inputs have focus states
- Error messages clearly marked with color + icon

### No CSS Changes Needed
- All security features can be implemented with existing classes
- Focus on backend security, UI is already styled

---

## All Agents: Common Classes

### Buttons
```html
<!-- Primary (Blue Gradient) -->
<button class="mailpro-btn mailpro-btn-primary">Primary</button>

<!-- Secondary (Light) -->
<button class="mailpro-btn mailpro-btn-secondary">Secondary</button>

<!-- Success (Green) -->
<button class="mailpro-btn mailpro-btn-success">Success</button>

<!-- Danger (Red) -->
<button class="mailpro-btn mailpro-btn-danger">Danger</button>

<!-- Outline (White Border) -->
<button class="mailpro-btn mailpro-btn-outline">Outline</button>

<!-- Sizes -->
<button class="mailpro-btn mailpro-btn-sm">Small</button>
<button class="mailpro-btn">Medium (Default)</button>
<button class="mailpro-btn mailpro-btn-lg">Large</button>
<button class="mailpro-btn mailpro-btn-block">Full Width</button>
```

### Cards
```html
<!-- Basic Card -->
<div class="mailpro-card">Content</div>

<!-- With Sections -->
<div class="mailpro-card">
  <div class="card-header"><h3>Title</h3></div>
  <div class="card-body">Content</div>
  <div class="card-footer">
    <button class="mailpro-btn mailpro-btn-primary">Action</button>
  </div>
</div>

<!-- Colored Variants -->
<div class="mailpro-card mailpro-card-primary">Primary variant</div>
<div class="mailpro-card mailpro-card-danger">Danger variant</div>
<div class="mailpro-card mailpro-card-success">Success variant</div>
```

### Alerts
```html
<div class="alert alert-success">✓ Success message</div>
<div class="alert alert-danger">✗ Error message</div>
<div class="alert alert-warning">⚠ Warning message</div>
<div class="alert alert-info">ℹ Info message</div>
```

### Utility Spacing
```html
<!-- Margins -->
<div class="mb-lg">Large bottom margin</div>
<div class="mt-xl">Extra large top margin</div>
<div class="mx-auto">Centered (auto margins)</div>

<!-- Padding -->
<div class="p-md">Medium padding</div>
<div class="p-lg">Large padding</div>

<!-- Flexbox -->
<div class="d-flex justify-center items-center gap-md">
  <button>Button</button>
  <button>Button</button>
</div>

<!-- Text -->
<p class="text-center">Centered text</p>
<p class="text-bold">Bold text</p>
<p class="text-muted">Gray text</p>
```

---

## CSS Variables You Can Use

### Colors
```css
var(--color-indigo)          /* #667eea - Brand color */
var(--color-purple)          /* #764ba2 - Secondary */
var(--color-blue)            /* #5a67d8 - Tertiary */
var(--color-success)         /* #10b981 - Green */
var(--color-error)           /* #ef4444 - Red */
var(--color-warning)         /* #f59e0b - Orange */
var(--color-text-primary)    /* #1a202c - Dark text */
var(--color-text-secondary)  /* #4a5568 - Gray text */
```

### Spacing
```css
var(--spacing-xs)    /* 4px */
var(--spacing-sm)    /* 8px */
var(--spacing-md)    /* 16px */
var(--spacing-lg)    /* 24px */
var(--spacing-xl)    /* 32px */
```

### Timing
```css
var(--transition-fast)       /* 150ms */
var(--transition-normal)     /* 300ms */
var(--transition-slow)       /* 500ms */
```

### Shadows
```css
var(--shadow-sm)             /* Light shadow */
var(--shadow-md)             /* Medium shadow */
var(--shadow-lg)             /* Large shadow */
var(--shadow-glass)          /* Glassmorphism shadow */
```

---

## Responsive Breakpoints

### Media Query Ranges
```css
/* Mobile (default) - 0 to 639px */
/* Tablet - 640px and up */
@media (min-width: 768px) { /* 2-3 columns, nav visible */ }

/* Desktop - 1024px and up */
@media (min-width: 1024px) { /* 4+ columns */ }

/* Large Desktop - 1280px and up */
@media (min-width: 1280px) { /* Max width 1280px */ }

/* Mobile Only - up to 767px */
@media (max-width: 767px) { /* 1 column, hamburger menu */ }
```

### Common Responsive Patterns
```html
<!-- Grid - Auto-responsive -->
<div class="mailpro-grid">
  <!-- 1 col on mobile, 2 on 640px+, 3 on 768px+, 4 on 1024px+ -->
</div>

<!-- Container - Responsive padding -->
<div class="container">
  <!-- 10px padding on mobile, 24px on tablet, 32px on desktop -->
</div>

<!-- Button group - Stacks on mobile -->
<div class="mailpro-button-group">
  <!-- Horizontal on desktop, vertical on mobile -->
</div>
```

---

## Accessibility Features (Built-In)

All components have built-in accessibility:
- Focus rings on all interactive elements (automatic)
- Dark mode support (automatic via @media query)
- High contrast mode support (automatic)
- Reduced motion support (automatic)
- Proper semantic HTML support
- ARIA label compatibility

**No extra work needed - accessibility is baked in!**

---

## Performance Tips

1. Use CSS variables for dynamic styling
2. Let animations handle hover states (don't add custom JS)
3. Use `.d-flex` for layout instead of floats
4. Stick to predefined spacing and sizes
5. Use `.animate-*` classes for entrance animations

---

## Need Help?

- **CSS Component API** - See `CSS_COMPONENT_API.md` for detailed examples
- **Consolidation Summary** - See `CSS_CONSOLIDATION_SUMMARY.md` for complete reference
- **Implementation Report** - See `PHASE2_IMPLEMENTATION_REPORT.md` for technical details

---

**Last Updated:** 2026-04-28
**CSS Version:** 2.0 (Consolidated)
**Status:** Ready for Integration
