<p align="center">
  <strong>Arcadia Controls — Community Edition</strong><br>
  <em>Free, open-source Blazor charts and dashboard widgets</em>
</p>

<p align="center">
  <a href="https://www.nuget.org/packages?q=Arcadia">
    <img src="https://img.shields.io/nuget/v/Arcadia.Charts?label=NuGet&color=8b5cf6" alt="NuGet" />
  </a>
  <a href="https://arcadiaui.com">
    <img src="https://img.shields.io/badge/docs-arcadiaui.com-blue" alt="Documentation" />
  </a>
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />
  </a>
</p>

---

## What's Included

The Community Edition includes 4 chart types and 7 dashboard widgets — free forever under the MIT license.

### Charts
| Chart | Component |
|-------|-----------|
| Line / Area | `ArcadiaLineChart<T>` |
| Bar / Column | `ArcadiaBarChart<T>` |
| Pie / Donut | `ArcadiaPieChart<T>` |
| Scatter / Bubble | `ArcadiaScatterChart<T>` |

### Dashboard Widgets
`ArcadiaKpiCard` · `ArcadiaSparkline` · `ArcadiaProgressBar` · `ArcadiaDeltaIndicator` · `ArcadiaBarList` · `ArcadiaTracker` · `ArcadiaCategoryBar`

### Also Included
- **Arcadia.Core** — base classes, theming engine, accessibility utilities
- **Arcadia.Theme** — design tokens, CSS custom properties, dark/light themes
- **Arcadia.Notifications** — toast notification system

## Quick Start

```bash
dotnet add package Arcadia.Charts
dotnet add package Arcadia.Theme
```

```razor
@using Arcadia.Charts.Core
@using Arcadia.Charts.Components.Charts

<ArcadiaLineChart TItem="SalesRecord" Data="@data"
                  XField="@(d => (object)d.Month)"
                  Series="@series"
                  Height="350" Width="0"
                  ShowPoints="true" AnimateOnLoad="true" />
```

## Want More?

The **Pro Edition** ($299/dev/year) adds 8 more chart types: Candlestick, Radar, Gauge, Heatmap, Funnel, Treemap, Waterfall, and Rose — plus the Form Builder, MCP server for AI-assisted development, and IDE snippet packs.

[Compare editions](https://arcadiaui.com/#pricing) · [Documentation](https://arcadiaui.com/docs/)

## License

MIT — free for personal and commercial use.

---

© 2026 Arcadia Controls.
