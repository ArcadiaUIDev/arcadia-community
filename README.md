# Arcadia Controls — Community Edition

**Free Blazor UI components for .NET.** MIT licensed. No watermarks. No time limits.

## What's Included

| Package | Components | Description |
|---|---|---|
| **Arcadia.Charts** | 4 chart types | Line, Bar, Pie, Scatter — pure SVG, dark mode, animations, tooltips |
| **Arcadia.Gauge** | Radial Gauge | 41 parameters — ranges, ticks, gradients, editable, custom angles |
| **Arcadia.UI** | 46 components | Dialog, Tabs, Card, Alert, Switch, Slider, Rating, Pagination, and more |
| **Arcadia.Notifications** | Toast system | Success/error/warning toasts with stacking and auto-dismiss |
| **Arcadia.Theme** | 6 themes | Dark, Light, Obsidian, Vapor, Carbon, Slate + CSS custom properties |
| **Arcadia.Core** | Base classes | CssBuilder, theming, accessibility utilities |

## Quick Start

```bash
dotnet add package Arcadia.Charts
dotnet add package Arcadia.Gauge
dotnet add package Arcadia.UI
dotnet add package Arcadia.Notifications
```

```razor
@using Arcadia.Charts.Components.Charts
@using Arcadia.Gauge.Components
@using Arcadia.UI.Components

<ArcadiaLineChart Data="@sales" XField="@(d => d.Month)"
                  Series="@(new[] { new ChartSeries<Sale> { Name = "Revenue", YField = d => d.Revenue } })" />

<ArcadiaRadialGauge Value="78" Min="0" Max="100" Title="Score" />

<ArcadiaCard Title="Dashboard" Variant="glass" Elevation="3">
    <p>Glassmorphism card with frosted glass effect.</p>
</ArcadiaCard>
```

## Features

- **Pure .NET** — zero JavaScript for core rendering
- **Multi-target** — .NET 5, 6, 7, 8, 9
- **Render modes** — Blazor Server, WebAssembly, Auto
- **Accessible** — WCAG 2.1 AA, keyboard navigation, screen reader support
- **Themeable** — 6 built-in themes + CSS custom properties
- **Animations** — respects `prefers-reduced-motion`

## UI Components (46)

**Layout:** Card, Sidebar, Drawer, Tabs, Accordion, Stepper, Carousel, Pagination, Separator, AspectRatio, ScrollArea

**Overlay:** Dialog, Tooltip, Menu, CommandPalette, HoverCard, Popover, ContextMenu

**Navigation:** Breadcrumb, TreeView, Timeline

**Form:** DatePicker, Switch, Slider, Rating, TagInput, ColorPicker, TextArea

**Display:** Badge, Avatar, Skeleton, Alert, Progress, CircularProgress, Spinner, EmptyState, Chip

## Pro Upgrade

Need more? [Arcadia Pro](https://arcadiaui.com) adds:

- **20 chart types** — Candlestick, Radar, Heatmap, Sankey, Waterfall, Funnel, Treemap, and more
- **DataGrid** — sorting, filtering, grouping, batch edit, Excel/PDF export, virtual scroll
- **DashboardKit** — drag-and-drop dashboard grid with FLIP animations
- **FormBuilder** — dynamic form generation from schema
- Priority support

[View pricing](https://arcadiaui.com/#pricing) | [Live playground](https://arcadiaui.com/playground/)

## License

MIT License. Free for personal and commercial use.

## Links

- [Documentation](https://arcadiaui.com/docs/)
- [Live Demo](https://arcadiaui.com/playground/)
- [NuGet Packages](https://www.nuget.org/profiles/ArcadiaControls)
