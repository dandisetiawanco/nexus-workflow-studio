# Accessibility Specification & Audit

NEXUS applies **WCAG 2.2 AA** contrast, keyboard-first navigation, non-color status redundancy, and reduced-motion principles informed by **Astryx** and **Anti-Slop Human** guidelines.

## Verified Color Contrast Pairs

| Context | Foreground | Background | Ratio | WCAG 2.2 Level |
| :--- | :--- | :--- | :--- | :--- |
| Primary CTA Button (Light) | `#FFFFFF` | `#0866FF` | `4.65:1` | AA Pass (Normal & Large) |
| Deep Hover CTA (Light) | `#FFFFFF` | `#0047C7` | `8.05:1` | AAA Pass |
| Primary Heading / Body (Light) | `#17243C` | `#FFFFFF` | `15.5:1` | AAA Pass |
| Secondary Text on App Canvas (Light) | `#55657D` | `#F5F7FA` | `5.8:1` | AA Pass |
| Success Badge Ink (Light) | `#137A38` | `#E8F7EE` | `5.0:1` | AA Pass |
| Warning / Approval Badge Ink (Light) | `#A35200` | `#FFF4DB` | `5.4:1` | AA Pass |
| Error Badge Ink (Light) | `#B92626` | `#FDECEC` | `5.6:1` | AA Pass |
| Decision Logic Ink (Light) | `#5E38B0` | `#F1ECFF` | `6.5:1` | AA Pass |
| Primary Text (Dark) | `#F1F5F9` | `#0D1422` | `16.9:1` | AAA Pass |
| Secondary Text (Dark) | `#A6B4C8` | `#141E30` | `7.8:1` | AAA Pass |
| Primary Accent (Dark) | `#0D1422` | `#4D8DFF` | `5.9:1` | AA Pass |

## Non-Color State Signaling

Every workflow node state and execution edge avoids color-only encoding:

- **Failed / Recovery Edges**: Distinguished via dashed stroke geometry (`[6, 4]` / `[7, 5]`) plus explicit pill labels (`On Error`, `HTTP 504`, `FAILED`).
- **Skipped Branches**: Distinguished via reduced card opacity, dashed border stroke, and explicit `(Skipped)` text tags.
- **Focus & Selection Rings**: Active controls and selected canvas nodes render high-contrast `2px` to `2.4px` focus outlines (`#0866FF` light / `#4D8DFF` dark).
- **Modal Scrim Discipline**: Dialog overlays (such as Frame F Human Approval) sit over a 45% `#0F172A` scrim preserving spatial context rather than floating over empty dark canvases.

## Keyboard Navigation & Motion Preferences

- Designed shortcuts documented in Command Palette (`00-command-palette-and-overlays.png`): `Cmd+K` (Command Palette), `Cmd+Enter` (Run Workflow), `Shift+A` (Add Node), `Cmd+0` (Zoom Fit), `Cmd+Z` (Undo), `Esc` (Dismiss Modal/Drawer).
- All repository SVG animations wrap transitions inside `@media (prefers-reduced-motion: reduce)` media queries so animated dashes and node pulses halt cleanly when reduced motion is enabled.

## Known Accessibility Limitations (Design Phase)

Because NEXUS is currently a static/prototype design artifact rather than a compiled React web application, screen-reader ARIA tree navigation, focus trapping inside modals, roving tabindex across canvas nodes, and live `aria-live` execution status announcements remain engineering implementation deliverables for Phase 02.
