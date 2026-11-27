# NEXUS Design System

The NEXUS Design System is authored natively inside [`design/NEXUS-Workflow-Studio.figcraft`](../design/NEXUS-Workflow-Studio.figcraft) across **Page 01 (`01 — Brand Identity`)**, **Page 06 (`06 — Design System`)**, and **Page 07 (`07 — Dark Mode`)**, aligned with **Astryx** accessibility and density guidelines.

![NEXUS Astryx Core Controls](../previews/design-system/01-astryx-core-controls.png)

## Verified FigCraft Inventory

Extracted directly from `document.json` inside `design/NEXUS-Workflow-Studio.figcraft`:

| Asset Type | Verified Count | Scope |
| :--- | :--- | :--- |
| **Document Pages** | `9` | Brand, Shell/Overlays, Studio, Execution States, Enterprise Screens, Design System, Dark Mode, Motion, Showcase |
| **Native FigCraft Components** | `29` | `7` Button variants, `4` Input/Search states, `5` Status Badges, `13` Workflow Node variants |
| **Variable Collections** | `2` | `NEXUS Colors` (`Light` / `Dark` modes) and `NEXUS Scale` (`Default` mode) |
| **Design Variables** | `25` | `18` dual-mode semantic color tokens + `7` spacing and corner radius tokens |
| **Total Canvas Layers** | `2,057` | `259` frames, `125` vectors, `31` ellipses, `1,076` text layers, `528` rectangles, `29` components, `9` pages |

## Semantic Color Architecture

| Token | Light Mode | Dark Mode | Purpose |
| :--- | :--- | :--- | :--- |
| `brand/primary` | `#0866FF` | `#4D8DFF` | Primary CTAs, focus rings, active selection, data flow edges |
| `brand/deep` | `#0047C7` | `#2F74FF` | Hover/pressed primary actions, accessible blue ink on tinted surfaces |
| `brand/skyTint` | `#E7F1FF` | `#162A4C` | Active sidebar items, selected badges, soft buttons |
| `surface/appBg` | `#F5F7FA` | `#0D1422` | Application workspace canvas and page shell |
| `surface/card` | `#FFFFFF` | `#141E30` | Elevated panels, node cards, tables, modals |
| `surface/elevated` | `#F0F3F8` | `#1C293E` | Subtle controls, secondary inputs, hover rows |
| `border/default` | `#E1E6EF` | `#2B3950` | Crisp 1px structural dividers and node borders |
| `text/primary` | `#17243C` | `#F1F5F9` | Primary headings, labels, node titles |
| `text/secondary` | `#55657D` | `#A6B4C8` | Supporting labels, captions, secondary metadata |
| `semantic/success` | `#16A34A` | `#22C55E` | Completed nodes, passed policy gates, recovered paths |
| `semantic/warning` | `#D97706` | `#F59E0B` | Human approval gates, retry failover indicators |
| `semantic/error` | `#DC4545` | `#F87171` | Failed nodes, HTTP 5xx timeouts, destructive actions |
| `semantic/logic` | `#7954C9` | `#A78BFA` | Conditional routers, threshold evaluators, technical branches |

## Typography & Spacing

- **Display / Brand / Key Metrics**: `Avenir Next` (`Bold`, tabular numerals enabled for telemetry counters).
- **Primary UI Sans**: `Helvetica Neue` (`Regular`, `Medium`, `Bold`).
- **Technical Monospace**: `JetBrainsMonoNL Nerd Font` (`Regular`, `Medium`, `Bold`) for JSON payloads, execution IDs, keyboard shortcuts (`Cmd+K`), and latency readouts.
- **Scale Tokens (`NEXUS Scale`)**: Spacing `4px` (`xs`), `8px` (`sm`), `16px` (`md`), `24px` (`lg`); Radii `6px` (`sm`), `10px` (`md`), `14px` (`lg`).

## Resilience & Edge States

Board `DS 03` ([`previews/design-system/03-enterprise-data-and-resilience-states.png`](../previews/design-system/03-enterprise-data-and-resilience-states.png)) documents first-class **Empty Workspace**, **Skeleton Loading**, and **Actionable Error Recovery** states alongside dense `44 px` data table and monospace JSON inspector specifications.
