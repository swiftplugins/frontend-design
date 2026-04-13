# frontend-design

Design system skill for WordPress plugin admin UIs built with React + Tailwind CSS + shadcn/ui.

## Install

```bash
/plugin install frontend-design@claude-plugins-official
```

## What It Does

Automatically activates when you're building or modifying admin UI components in a WordPress plugin. Provides:

- **Navigation patterns** — horizontal header nav with dark pill active state
- **Card & border conventions** — soft selection glow, no heavy borders
- **Color tokens** — consistent HSL variables for theming
- **Feedback rules** — Toast for actions, Alert for info, Dialog for destructive confirms
- **Form patterns** — FormField component, validation, required indicators
- **CSS scoping** — Tailwind isolation for WP admin compatibility
- **Icon guidelines** — lucide-react for UI, react-icons for brands
- **Anti-patterns** — explicit list of what NOT to do

## Stack

- React 18 + TypeScript
- Tailwind CSS (scoped to plugin container)
- shadcn/ui (Radix UI primitives)
- Vite build system
- WordPress admin integration

## Structure

```
frontend-design/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── frontend-design/
│       ├── SKILL.md              ← main design guide
│       └── references/
│           ├── component-patterns.md
│           └── tailwind-scoping.md
└── README.md
```

## License

MIT
