---
name: saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with vertical sidebar navigation, consistent spacing, and a polished professional look. Use when the user wants to modernize the app layout or switch from top-nav to sidebar-nav.
---

# SaaS UI Redesign Skill

Transform a Vue 3 application from a traditional top-nav layout into a modern, polished SaaS-style interface with a vertical sidebar navigation. This skill provides a complete, opinionated redesign system.

## Design Philosophy

- **Sidebar-first layout**: Fixed vertical nav on the left, content area on the right
- **Information density**: Compact but readable — no wasted whitespace
- **Visual hierarchy**: Clear distinction between nav, page headers, and content
- **Consistency**: Uniform spacing scale, border radii, and color usage everywhere
- **Professional SaaS look**: Inspired by tools like Linear, Vercel, and Stripe Dashboard

## Layout Architecture

The app must use a two-column layout:

```
+------------------+------------------------------------------+
|                  |  Top bar (breadcrumb, filters, profile)  |
|    Sidebar       +------------------------------------------+
|    (fixed)       |                                          |
|                  |           Main Content Area               |
|  - Logo          |           (scrollable)                   |
|  - Nav items     |                                          |
|  - Bottom utils  |                                          |
+------------------+------------------------------------------+
```

### App.vue Template Structure

```vue
<template>
  <div class="app-layout">
    <aside class="sidebar">
      <div class="sidebar-header">
        <!-- Logo / App name -->
      </div>
      <nav class="sidebar-nav">
        <!-- Navigation links with icons -->
      </nav>
      <div class="sidebar-footer">
        <!-- Language switcher, profile, utilities -->
      </div>
    </aside>
    <div class="main-area">
      <header class="top-bar">
        <!-- FilterBar, search, or breadcrumbs -->
      </header>
      <main class="page-content">
        <router-view />
      </main>
    </div>
  </div>
</template>
```

## Spacing Scale

Use a consistent 4px-based spacing scale throughout the entire application:

| Token    | Value  | Usage                              |
|----------|--------|------------------------------------|
| `--sp-1` | 4px    | Tight gaps (icon-to-text)          |
| `--sp-2` | 8px    | Inner padding (badges, chips)      |
| `--sp-3` | 12px   | Small gaps between related items   |
| `--sp-4` | 16px   | Standard content padding           |
| `--sp-5` | 20px   | Card internal padding              |
| `--sp-6` | 24px   | Section spacing                    |
| `--sp-8` | 32px   | Page-level padding                 |

Define these as CSS custom properties on `:root`.

## Color System

### Core Palette

```css
:root {
  /* Backgrounds */
  --bg-app: #f8f9fb;          /* Main background */
  --bg-sidebar: #0f172a;       /* Dark sidebar */
  --bg-card: #ffffff;          /* Card surfaces */
  --bg-hover: #f1f5f9;         /* Hover states */
  --bg-active: rgba(59, 130, 246, 0.08); /* Active nav item */

  /* Text */
  --text-primary: #0f172a;     /* Headings, primary content */
  --text-secondary: #475569;   /* Descriptions, labels */
  --text-muted: #94a3b8;       /* Placeholders, disabled */
  --text-sidebar: #cbd5e1;     /* Sidebar text */
  --text-sidebar-active: #ffffff; /* Active sidebar item */

  /* Borders */
  --border-default: #e2e8f0;
  --border-light: #f1f5f9;

  /* Accent */
  --accent: #2563eb;
  --accent-light: #eff6ff;

  /* Status (keep existing) */
  --status-success: #059669;
  --status-warning: #ea580c;
  --status-danger: #dc2626;
  --status-info: #2563eb;
}
```

### Dark Sidebar Colors

The sidebar uses a dark theme regardless of the main content area:

```css
.sidebar {
  background: var(--bg-sidebar);
  color: var(--text-sidebar);
}

.sidebar-nav a {
  color: var(--text-sidebar);
  opacity: 0.7;
}

.sidebar-nav a:hover {
  opacity: 1;
  background: rgba(255, 255, 255, 0.06);
}

.sidebar-nav a.active {
  opacity: 1;
  color: var(--text-sidebar-active);
  background: var(--bg-active);
  border-left: 2px solid var(--accent);
}
```

## Sidebar Specifications

### Dimensions
- **Width**: 240px (fixed, not collapsible in the basic version)
- **Height**: 100vh, `position: fixed`
- **Z-index**: 50

### Structure

```css
.sidebar {
  width: 240px;
  height: 100vh;
  position: fixed;
  top: 0;
  left: 0;
  display: flex;
  flex-direction: column;
  background: var(--bg-sidebar);
  border-right: 1px solid rgba(255, 255, 255, 0.06);
  z-index: 50;
}
```

### Sidebar Header
- Height: 64px
- Contains: App logo/name
- Font: 1.125rem, weight 700
- Bottom border: `1px solid rgba(255, 255, 255, 0.06)`

### Navigation Items
- Padding: `var(--sp-2) var(--sp-4)` (8px 16px)
- Height: 38px per item
- Border-radius: 6px
- Margin: 2px 8px (so items don't touch sidebar edges)
- Font: 0.875rem, weight 500
- Include an SVG icon (20x20) before each label with `var(--sp-3)` gap
- Group related items with subtle section labels (uppercase, 0.688rem, muted color)

### SVG Icons for Navigation

Use simple, clean inline SVG icons. Each icon should be 20x20 with `stroke="currentColor"` and `stroke-width="1.5"`, `fill="none"`. Provide an icon for every navigation route.

Common icon shapes for inventory management:
- **Overview/Dashboard**: Grid of 4 squares
- **Inventory**: Box/package
- **Orders**: Clipboard with list
- **Finance/Spending**: Dollar sign in circle or bar chart
- **Demand Forecast**: Trending-up line chart
- **Reports**: Document with chart
- **Restocking**: Refresh/restock arrows

### Sidebar Footer
- Push to bottom with `margin-top: auto`
- Contains: language switcher, profile menu
- Separated from nav by `border-top: 1px solid rgba(255, 255, 255, 0.06)`
- Padding: `var(--sp-4)`

## Main Content Area

### Offset and Sizing

```css
.main-area {
  margin-left: 240px;  /* Sidebar width */
  min-height: 100vh;
  background: var(--bg-app);
  display: flex;
  flex-direction: column;
}
```

### Top Bar
- Height: 56px
- Background: white
- Border-bottom: `1px solid var(--border-default)`
- Contains: FilterBar component (restyled to be horizontal and compact)
- Sticky: `position: sticky; top: 0; z-index: 40`
- Padding: `0 var(--sp-8)`
- Align items: center

### Page Content

```css
.page-content {
  flex: 1;
  padding: var(--sp-8);
  max-width: 1400px;
  width: 100%;
}
```

## Component Restyling

### Cards

```css
.card {
  background: var(--bg-card);
  border: 1px solid var(--border-default);
  border-radius: 10px;
  padding: var(--sp-5);
  margin-bottom: var(--sp-6);
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
}
```

- Remove heavy shadows, use subtle `box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04)`
- Border-radius: 10px consistently
- Hover: add `box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06)` and `border-color: #cbd5e1`

### Stat Cards

```css
.stat-card {
  padding: var(--sp-5);
  border-radius: 10px;
  border: 1px solid var(--border-default);
  background: var(--bg-card);
}

.stat-label {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-secondary);
  margin-bottom: var(--sp-2);
}

.stat-value {
  font-size: 1.875rem;
  font-weight: 700;
  letter-spacing: -0.025em;
  color: var(--text-primary);
}
```

### Tables

```css
table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f8fafc;
  border-top: 1px solid var(--border-default);
  border-bottom: 1px solid var(--border-default);
}

th {
  padding: var(--sp-2) var(--sp-3);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-secondary);
  text-align: left;
}

td {
  padding: var(--sp-2) var(--sp-3);
  font-size: 0.875rem;
  color: var(--text-primary);
  border-top: 1px solid var(--border-light);
}

tbody tr:hover {
  background: var(--bg-hover);
}
```

### Badges

```css
.badge {
  display: inline-block;
  padding: 0.25rem 0.625rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}
```

Keep existing color variants (success, warning, danger, info, etc.) but ensure all use the same size and radius.

### Page Headers

```css
.page-header {
  margin-bottom: var(--sp-6);
}

.page-header h2 {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.025em;
  margin-bottom: 0.25rem;
}

.page-header p {
  font-size: 0.875rem;
  color: var(--text-secondary);
}
```

### Buttons

```css
button, .btn {
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
  border: 1px solid var(--border-default);
  background: var(--bg-card);
  color: var(--text-primary);
}

button:hover, .btn:hover {
  background: var(--bg-hover);
  border-color: #cbd5e1;
}

.btn-primary {
  background: var(--accent);
  color: white;
  border-color: var(--accent);
}

.btn-primary:hover {
  background: #1d4ed8;
}

button:disabled, .btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

## Implementation Steps

When applying this skill, follow these steps **in order**:

### Step 1: Update App.vue Template
- Replace the `<header class="top-nav">` with the sidebar + main-area layout
- Move navigation links into `<aside class="sidebar">`
- Add SVG icons to each nav link
- Move FilterBar into the `<header class="top-bar">` inside `.main-area`
- Move LanguageSwitcher and ProfileMenu into `.sidebar-footer`
- Keep all existing modals (ProfileDetailsModal, TasksModal) unchanged

### Step 2: Update App.vue Styles
- Remove old `.top-nav`, `.nav-container`, `.nav-tabs` styles
- Add new `.app-layout`, `.sidebar`, `.sidebar-header`, `.sidebar-nav`, `.sidebar-footer`, `.main-area`, `.top-bar`, `.page-content` styles
- Update all global component styles (`.card`, `.stat-card`, `table`, `.badge`, `.page-header`, etc.) to use the new spacing and color tokens
- Add `:root` CSS custom properties for the spacing scale and colors
- Keep all existing badge color variants

### Step 3: Verify Child Components
- Ensure all views still render correctly inside the new layout
- Check that FilterBar works in the top-bar position
- Verify modals still open/close properly
- Test that router-link active state works with new sidebar styles

## Important Rules

1. **MANDATORY**: Delegate ALL `.vue` file modifications to the `vue-expert` subagent
2. **Do NOT remove** any existing functionality — this is a visual redesign only
3. **Do NOT change** the router configuration or component logic
4. **Do NOT modify** individual view components unless strictly necessary for layout compatibility
5. **Keep** all existing CSS class names working — views reference `.card`, `.stat-card`, `.badge`, etc.
6. **Preserve** all i18n `t()` function calls in navigation labels
7. **No emojis** in the UI
8. **Test** the layout at 1280px+ width — responsive/mobile sidebar is out of scope for the base redesign
9. **Scoped styles in App.vue must remain unscoped** since they provide global styles used by all views
