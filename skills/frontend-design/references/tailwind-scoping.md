# Tailwind CSS Scoping for WordPress Admin

## The Problem

WordPress admin loads its own CSS globally. Without scoping, Tailwind's base reset and utilities will:
- Override WP admin menu styling
- Break WP admin bar layout
- Conflict with other plugin UIs
- Cause `border-color` inheritance issues

## Solution: Container-Scoped Important

### tailwind.config.js

```js
export default {
  important: '#your-plugin-container-id',
  content: ['./dev/js/admin/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        primary: { DEFAULT: 'hsl(var(--primary))', foreground: 'hsl(var(--primary-foreground))' },
        secondary: { DEFAULT: 'hsl(var(--secondary))', foreground: 'hsl(var(--secondary-foreground))' },
        destructive: { DEFAULT: 'hsl(var(--destructive))', foreground: 'hsl(var(--destructive-foreground))' },
        muted: { DEFAULT: 'hsl(var(--muted))', foreground: 'hsl(var(--muted-foreground))' },
        accent: { DEFAULT: 'hsl(var(--accent))', foreground: 'hsl(var(--accent-foreground))' },
        popover: { DEFAULT: 'hsl(var(--popover))', foreground: 'hsl(var(--popover-foreground))' },
        card: { DEFAULT: 'hsl(var(--card))', foreground: 'hsl(var(--card-foreground))' },
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
    },
  },
  plugins: [require('tailwindcss-animate')],
}
```

### postcss.config.js

```js
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

### index.css — Scoped Base Styles

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 240 10% 3.9%;
    --primary: 221 83% 53%;
    --border: 240 5.9% 90%;
    --radius: 0.5rem;
    /* ... full token list */
  }

  #your-plugin-container-id *,
  #your-plugin-container-id *::before,
  #your-plugin-container-id *::after {
    box-sizing: border-box;
    border-color: hsl(var(--border));
  }

  #your-plugin-container-id {
    color: hsl(var(--foreground));
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    line-height: 1.5;
    -webkit-font-smoothing: antialiased;
    margin-left: -20px;  /* Reset WP admin content padding */
    margin-right: -10px;
    margin-top: -10px;
  }
}
```

## WordPress Script Dependencies

```php
wp_enqueue_script(
    'your-plugin-app',
    $js_url,
    array( 'wp-element', 'wp-api-fetch', 'wp-hooks' ), // wp-hooks needed for heartbeat
    $version,
    true
);

// Dequeue scripts that break on custom settings pages
wp_dequeue_script( 'svg-painter' );
```

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Raw `@tailwind` in built CSS | Missing postcss.config.js or tailwind.config.js |
| WP admin bar overlapped | Use `sticky top-[32px]` for header |
| Border-color bleeding | Scope `border-color` to container, not `*` globally |
| Heartbeat.js errors | Add `wp-hooks` to script dependencies |
| svg-painter.js errors | Dequeue on plugin pages |
| Body/global styles | Never target `body`, only `#container-id` |
