# Design — lra-web

## Identity

Instrument panel for LoadRunner Analysis results. The visual language borrows from engineering dashboards: flat surfaces, hairline borders, monospace data, single warm accent. Graph-paper crosshatch on the body reinforces the measurement context.

## Palette

| Token | Light | Dark | Role |
|---|---|---|---|
| `--paper` / `--ink` | `#f4f3ee` / `#0b0e11` | swapped | Background surface |
| `--surface-raised` | `#fbfaf6` | `#10141a` | Cards, inputs, panels |
| `--line` | `#d6d3c8` | `#2a2e33` | Borders, grid lines |
| `--signal` | `#ff8a00` | same | Primary accent — amber, chosen for high contrast on both themes without blue/purple AI-default territory |
| `--ok` | `#3ddc84` | same | Success state |
| `--danger` | `#ff4136` | same | Error state |
| `--text` | `#1c1e1f` | `#edeff2` | Body text |
| `--text-muted` | `#6b6a63` | `#9aa0a8` | Secondary text, labels |

Accent rule: `--signal` appears on the active nav indicator, panel title bar, primary buttons, and chart highlight. Nowhere else.

## Typography

| Use | Family | Why |
|---|---|---|
| Display / UI | Space Grotesk | Geometric sans with an engineering feel — compact x-height reads well at small sizes used in toolbars and labels |
| Data / Mono | JetBrains Mono | Tabular figures, clear zero/O distinction — critical for reading response times and TPS values at 11-12px |

Both self-hosted (woff2, no CDN) so the tool works offline on internal networks.

## Radius

Single value: `3px` on all interactive and container elements. No pills, no variation. The tool is dense; uniform small radius keeps surfaces from competing.

## Motion

Near-zero: loading bar fill transition (180ms) and copy-button fade (120ms). No decorative animation. Data dashboards should not move unless reacting to user action.
