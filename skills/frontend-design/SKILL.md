---
name: frontend-design
description: Design system for WordPress plugin admin UIs. Use when building or modifying admin pages, components, forms, navigation, or any frontend element in a WP plugin React app. Enforces shadcn/ui conventions, Tailwind CSS scoping, and consistent visual patterns.
version: 1.0.0
---

# Frontend Design System — WordPress Plugin Admin UI

A comprehensive design guide for building polished, professional admin interfaces in WordPress plugins using React + Tailwind CSS + shadcn/ui. Prevents "AI slop" aesthetics and ensures visual consistency.

## When to Activate

This skill MUST be active for:
- Building or modifying React admin pages
- Creating new UI components
- Changing navigation, cards, forms, or feedback patterns
- CSS or Tailwind changes
- Any visual/styling work

## Stack

- **React 18** + TypeScript
- **Tailwind CSS** (scoped via `important: '#plugin-container-id'`)
- **shadcn/ui** (Radix UI primitives + class-variance-authority + cn utility)
- **lucide-react** for UI icons
- **react-icons** for brand/provider logos
- **Vite** build system (dev/ → assets/)

## Layout Conventions

### Navigation
- **Horizontal header nav** with ALL tabs visible in a single row (no dropdown/overflow menus)
- Active tab: `bg-gray-900 text-white rounded-md px-3 py-1.5` (dark pill)
- Inactive: `text-gray-500 hover:bg-gray-100 hover:text-gray-900 rounded-md px-3 py-1.5`
- Coming soon tabs: same styling but `opacity-40 cursor-not-allowed` + tiny "Soon" text
- Logo: `bg-gray-900 rounded-lg` container with white icon
- Header: `sticky top-[32px]` (below WP admin bar), `border-b border-gray-200 bg-white`
- Version badge on the right

### Content Area
- Background: `bg-gray-50`
- Container: `max-w-7xl mx-auto px-5 py-6`
- Page header: title (`text-2xl font-bold tracking-tight`) + description + action buttons

## Component Patterns

### Cards
- Base: `rounded-lg border border-gray-200 bg-white shadow-sm`
- **Single `border`** — never use `border-2`
- Selected/active: `border-primary bg-primary/5 ring-1 ring-primary/20` (soft glow)
- Unselected: `border-gray-200 hover:border-gray-300 hover:bg-gray-50/50`
- Provider/selection cards: `rounded-xl` for extra visual softness
- Stat cards: `border-l-4` with color accents (`blue-500`, `green-500`, `indigo-500`, `amber-500`)

### Buttons
- Primary: shadcn default (`bg-primary text-primary-foreground`)
- Outline: `variant="outline"`
- Destructive: `variant="destructive"` (red, for danger zone)
- Ghost: `variant="ghost"` (no background)
- Active nav: `bg-gray-900 text-white` (dark pill, not blue)

### Forms
- Use `FormField` component for all fields (wraps Label + input + error/description)
- Required fields: red asterisk via `required` prop
- Validation: touched state tracking, inline error text (`text-xs text-red-500`)
- Save button disabled when required fields empty
- Input descriptions: `text-xs text-muted-foreground` below field

### Status Indicators
- Connected/active: small green dot with `animate-pulse` overlay
- Disconnected/inactive: small gray dot (static)
- Badge variants: `success` (green), `destructive` (red), `outline` (neutral)

## Feedback Patterns

### Decision Tree
```
User action completed → Toast notification
  ├── Success: title + description, auto-dismiss
  ├── Error: title + description, variant: "destructive"
  └── Loading: "Refreshing..." with loading state

Persistent information → Alert component
  ├── Security notices
  ├── Setup instructions
  └── Warnings about configuration

Destructive action → Dialog confirmation
  ├── Reset settings
  ├── Delete operations
  └── Credential changes
```

**Never** stack inline Alert components for save/error feedback. Always use Toast.

## Color Tokens

```css
:root {
  --primary: 221 83% 53%;        /* Blue-600 */
  --background: 0 0% 100%;       /* White */
  --foreground: 240 10% 3.9%;    /* Near-black */
  --muted: 240 4.8% 95.9%;       /* Light gray */
  --muted-foreground: 240 3.8% 46.1%; /* Medium gray */
  --border: 240 5.9% 90%;        /* Border gray */
  --destructive: 0 84.2% 60.2%;  /* Red */
}
```

- Headings: `text-gray-900`
- Body text: `text-gray-600`
- Muted text: `text-gray-500`
- Background: `bg-gray-50` (content), `bg-white` (header, cards)

## Typography

- Font: system font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, ...`)
- Nav items: `text-[13px] font-medium`
- Card titles: `text-2xl font-semibold`
- Page headers: `text-2xl font-bold tracking-tight`
- Descriptions: `text-sm text-muted-foreground`
- Small labels: `text-xs text-muted-foreground`
- Badges: `text-[10px] font-medium`

## Icons

- **UI icons**: `lucide-react` — sizes `h-3.5` (nav), `h-4` (inline), `h-5` (cards)
- **Brand logos**: `react-icons/si` for known brands; inline SVG for brands not in react-icons
- Provider icons should use brand-official colors, not monochrome

## CSS Scoping (WordPress Admin)

**Critical**: WordPress admin has its own global styles. Plugin CSS MUST NOT bleed out.

```js
// tailwind.config.js
export default {
  important: '#your-plugin-container-id',
  content: ['./dev/js/admin/**/*.{ts,tsx}'],
  // ...
}
```

```css
/* index.css — scoped base reset */
#your-plugin-container-id *,
#your-plugin-container-id *::before,
#your-plugin-container-id *::after {
  box-sizing: border-box;
  border-color: hsl(var(--border));
}

#your-plugin-container-id {
  margin-left: -20px;   /* Reset WP admin padding */
  margin-right: -10px;
  margin-top: -10px;
}
```

**Rules**:
- ALL Tailwind scoped via `important` selector
- Base styles target container, NEVER `body` or `*` globally
- Dequeue conflicting WP scripts (`svg-painter`) on plugin pages
- Add `wp-hooks` to script dependencies for heartbeat compatibility

## File Organization (Master Addons Pattern)

```
plugin-root/
├── dev/                           ← source (NEVER ship to production)
│   ├── js/admin/app-name/src/     ← React app
│   │   ├── components/ui/         ← shadcn/ui primitives
│   │   ├── components/            ← shared components
│   │   ├── pages/                 ← page components
│   │   ├── hooks/                 ← custom hooks
│   │   └── lib/                   ← utilities (cn, api client)
│   └── scss/                      ← SCSS source
├── assets/                        ← built output
│   ├── css/admin/                 ← compiled CSS
│   └── js/admin/                  ← compiled JS
└── includes/                      ← PHP backend
```

## Anti-Patterns (Never Do)

- `border-2` or `border-gray-900` on cards (too heavy)
- Dropdown "More" menu hiding nav items (show all flat)
- Inline Alert stacking for feedback (use Toast)
- `@apply` in built CSS (means Tailwind didn't compile)
- Targeting `body` or `*` in CSS (will break WP admin)
- Generic icons for brand logos (use real brand SVGs)
- `any` type in TypeScript without justification
- Hardcoded colors instead of CSS variables
