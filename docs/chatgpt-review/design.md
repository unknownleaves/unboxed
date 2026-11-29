# GUI and visual identity
Retain current violet branding. Evaluate PySide6/Qt model-view architecture against current Tkinter baseline for startup, RAM, installer size, accessibility, licensing and platform compatibility before committing. Current custom FlatButton derives from tk.Label; improve keyboard focus and semantics even if Tkinter remains.
## Design direction
- Compact navigation sidebar: Archives, Recent, Tasks, History, Locations.
- Clear toolbar: Open, Create, Extract, Test, Settings; archive tabs and breadcrumbs.
- Virtualized file list with name, size, packed size, modified date and optional compression ratio. Sort/filter/search without blocking.
- Persistent progress panel with throughput, remaining time, current file, cancel and clear error/warning outcomes.
- Compact and comfortable density, scalable fonts, accessible keyboard navigation, high contrast, light/dark/system themes, SVG icons. Avoid expensive decoration.
## Typography and palette
Inter 13–14px UI, 16–18px semibold headings; Manrope bold 24–28px branding; JetBrains Mono 12px for hashes/logs; tabular numerals for statistics. Use DPI-aware logical sizes, fallback fonts and appropriate redistribution licenses. Violet #7965F5, obsidian #111218, surface #1B1D26, success #4CC38A. Verify contrast in both themes.
## Concept (not actual screenshot)
```text
 Unboxed                      [Open] [Create] [Extract] [Test]
 ┌─────────────┬──────────────────────────────────────────────┐
 │ Archives    │ Project-backup.zip             [Search...]   │
 │ Recent      │ Name                   Size       Modified   │
 │ Tasks       │ Documents              —          ...        │
 │ History     │ backup.sql             3.2 GB     ...        │
 │ Downloads   │ README.md              12 KB      ...        │
 ├─────────────┴──────────────────────────────────────────────┤
 │ Extracting  [==================       ] 68%      [Cancel] │
 └────────────────────────────────────────────────────────────┘
```
Validate with actual screenshots and usability tests on Windows/macOS/Linux, including high-DPI and keyboard-only operation.

## Visual references

### Proposed dark interface

![Unboxed dark GUI concept](images/gui-dark.svg)

Illustrative mockup, not a running application screenshot. Values are examples.

### Typography and brand palette

![Typography and colour palette](images/typography-palette.svg)

SVG uses named font families with fallbacks; actual rendering depends on installed fonts.
