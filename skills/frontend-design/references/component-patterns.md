# Component Patterns Reference

## shadcn/ui Component Inventory

Standard components for WP plugin admin UIs:

| Component | Package | Usage |
|-----------|---------|-------|
| Button | @radix-ui/react-slot | Actions, nav items, form submit |
| Card | Native | Content sections, stat cards, settings groups |
| Badge | Native | Status indicators, version labels, tags |
| Input | Native | Text fields, search, credentials |
| Label | @radix-ui/react-label | Form field labels |
| Select | @radix-ui/react-select | Dropdowns (regions, storage classes) |
| Switch | @radix-ui/react-switch | Toggle settings on/off |
| Tabs | @radix-ui/react-tabs | Sub-navigation within pages |
| Dialog | @radix-ui/react-dialog | Confirmation modals, wizards |
| DropdownMenu | @radix-ui/react-dropdown-menu | Action menus, context menus |
| Tooltip | @radix-ui/react-tooltip | Icon button descriptions |
| Sheet | @radix-ui/react-dialog | Side panels, mobile nav |
| Alert | Native | Persistent informational notices |
| Progress | @radix-ui/react-progress | Upload/sync progress bars |
| Separator | @radix-ui/react-separator | Section dividers |
| Toast | @radix-ui/react-toast | Feedback notifications |
| Textarea | Native | Multi-line input |

## Shared Component Patterns

### PageHeader
```tsx
<PageHeader
  title="Storage Configuration"
  description="Configure your S3 storage provider"
  actions={<Button>Save</Button>}
/>
```

### FormField
```tsx
<FormField label="Bucket Name" htmlFor="bucket" required error={errors.bucket}>
  <Input id="bucket" value={config.bucket} onChange={...} onBlur={() => markTouched('bucket')} />
</FormField>
```

### ComingSoon
```tsx
<ComingSoon
  title="CDN Configuration"
  description="Configure CloudFront for optimized delivery."
  icon={Globe}
  features={["CloudFront integration", "Custom domains", "Cache invalidation"]}
/>
```

### NavigationContext
```tsx
// In App.tsx
<NavigationProvider activeTab={activeTab} onTabChange={setActiveTab}>
  ...
</NavigationProvider>

// In any page component
const { navigate } = useNavigation()
<Button onClick={() => navigate('storage')}>Configure Storage</Button>
```

## Provider Icon Pattern

```tsx
import { ProviderIconColored, type ProviderId } from '@adminSettings/components/provider-icons'

// Renders brand-colored icon
<ProviderIconColored provider="s3" size={22} />
<ProviderIconColored provider="wasabi" size={22} />
<ProviderIconColored provider="cloudflare" size={22} />
```

## Stat Card with Accent

```tsx
<Card className="border-l-4 border-l-blue-500">
  <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
    <CardTitle className="text-sm font-medium">Total Media Files</CardTitle>
    <Database className="h-4 w-4 text-muted-foreground" />
  </CardHeader>
  <CardContent>
    <div className="text-2xl font-bold">1,234</div>
    <p className="text-xs text-muted-foreground">Media library attachments</p>
  </CardContent>
</Card>
```

## Status Dot Pattern

```tsx
{/* Connected — green pulse */}
<span className="relative flex h-2.5 w-2.5">
  <span className="absolute inline-flex h-full w-full animate-pulse rounded-full bg-green-400 opacity-75" />
  <span className="relative inline-flex h-2.5 w-2.5 rounded-full bg-green-500" />
</span>

{/* Not configured — gray static */}
<span className="inline-flex h-2.5 w-2.5 rounded-full bg-gray-300" />
```
