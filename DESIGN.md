---
name: glbify-design-system
version: 1.0.0
description: Dark, viewport-first design tokens and component rules for the Glbify 3D converter UI.
theme:
  mode: dark
  palette:
    canvas: "#121212"
    canvasDeep: "#0b0b0f"
    viewportCore: "#1a1a1a"
    surface: "#141414"
    surfaceGlass: "rgba(20, 20, 20, 0.85)"
    surfaceHover: "rgba(255, 255, 255, 0.05)"
    borderSubtle: "#262626"
    borderHairline: "rgba(255, 255, 255, 0.08)"
    primaryAccent: "#22c55e"
    accentBright: "#4ade80"
    accentDeep: "#16a34a"
    textMain: "#ffffff"
    textMuted: "#9ca3af"
    textFaint: "#6b7280"
    success: "#22c55e"
    danger: "#ef4444"
  gradients:
    brand: "linear-gradient(90deg, #4ade80 0%, #22c55e 100%)"
    action: "linear-gradient(135deg, #22c55e 0%, #16a34a 100%)"
    viewport: "radial-gradient(circle at center, #1a1a1a 0%, #000000 100%)"
typography:
  family: 'Inter, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif'
  mono: 'ui-monospace, SFMono-Regular, Menlo, Consolas, monospace'
  sizes:
    micro: 10px
    xs: 11px
    sm: 12px
    base: 14px
    md: 16px
    lg: 20px
    xl: 28px
  weights:
    regular: 400
    medium: 500
    bold: 700
  numbers: tabular-nums
spacing:
  unit: 4px
  scale: [0, 4, 8, 12, 16, 24, 32, 48, 64]
radii:
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
elevation:
  panel: "0 10px 40px rgba(0, 0, 0, 0.5)"
  accentGlow: "0 20px 50px rgba(74, 222, 128, 0.10)"
motion:
  fast: 150ms
  base: 200ms
  slow: 300ms
  panel: 500ms
  easing: "cubic-bezier(0.4, 0, 0.2, 1)"
---

# Design Specification — Glbify

## 1. Visual Atmosphere & Philosophy

Glbify is a tool, not a landing page. The 3D model owns the screen; the interface is a
quiet instrument panel floating over it. Every surface is dark, every control is compact,
and the single green accent means "this is the action" — nothing else competes with it.

- **Viewport first.** The canvas fills the screen. Panels are translucent overlays, never
  opaque frames that shrink the model.
- **One accent, earned.** `#22c55e` marks primary actions, active state, and success.
  Never use it for decoration, borders on idle controls, or body text.
- **Depth through glass, not shadows.** Overlays use `surfaceGlass` + `backdrop-filter: blur(20px)`
  + a 1px hairline border. Shadows only separate the panel from the viewport.
- **Density with air.** Controls are small (10–14px) but grouped in 8/16px rhythm; labels are
  uppercase, 10px, `tracking-widest`, `textFaint` so the eye skips them on a second pass.
- **Numbers are data.** Dimensions, triangle counts, file sizes, timestamps, and versions use
  the mono stack with `font-variant-numeric: tabular-nums` so values never shift while updating.
- **No motion for show.** Transitions confirm state (panel reveal, toast, hover). 150–300ms,
  `cubic-bezier(0.4, 0, 0.2, 1)`. Nothing loops except the loading spinner and the live-status ping.

The palette is derived from the shipped CSS: `#121212` canvas, `#141414` glass, green accent
ramp, neutral grays. Do not introduce blue, purple, or warm-gray surfaces.

## 2. Component Guidelines

**Glass panel** — `background: rgba(20,20,20,0.85)`, `backdrop-filter: blur(20px)`,
`border: 1px solid rgba(255,255,255,0.08)`, `border-radius: 16px`,
`box-shadow: 0 10px 40px rgba(0,0,0,0.5)`. Padding 12–16px. Never nest a panel in a panel.

**Drop zone** — Centered, max-width `min(360px, 100vw - 32px)`, 40px padding, radius 20px,
2px dashed `#333`. Hover: border `#4ade80` + faint green glow. Drag-active: border `#22c55e`,
background `rgba(34,197,94,0.12)`. Keyboard focus: 2px `#4ade80` outline, 4px offset.

**Primary button** — `action` gradient, white 700 text, radius 12px, generous 16×32px padding.
Hover: brightness up + accent glow. Active: 98% scale. Disabled: 40% opacity, no gradient.
One primary button per visible region.

**Secondary / icon button** — Transparent background, `textMuted` text, `borderSubtle` border.
Hover: `textMain` + `surfaceHover`. Icon-only buttons require `aria-label` and a 32px hit target.

**Inputs & selects** — `#141414` fill, `borderSubtle` border, 12px radius, 11–12px text,
mono for numeric fields. Focus ring is the only place the accent appears on an idle form.
Labels sit above, never as placeholder-only.

**Sliders** — 4px track (`borderSubtle`), 12px accent thumb, value shown in mono beside the
label. Always paired with a numeric readout so the user does not have to aim precisely.

**HUD chips** — 10px uppercase labels with mono values, separated by 1px `borderSubtle` dividers.
Group by concern: geometry, materials, animation. Never more than three rows.

**Toasts** — Bottom-center glass panel, 12px text, 1px left border in `success` or `danger`.
Auto-dismiss in 4s; errors persist until dismissed. Never stack more than two.

**Loading state** — 40px spinner, 3px track, `accentBright` leading edge, 0.8s linear loop,
plus a cancellable action for long parses. Pair with a determinate progress bar when bytes are known.

**Focus & accessibility** — Visible focus on every interactive element, minimum 32×32px targets,
`prefers-reduced-motion` disables panel slides and ping animations. Text contrast ≥ 4.5:1;
`textFaint` is for labels and meta only, never for actionable copy.

## 3. Do's & Don'ts

| Do | Don't |
| --- | --- |
| Keep the canvas full-bleed behind floating panels | Wrap the viewer in a card or add page margins |
| Use `#22c55e` for one primary action per region | Paint every border, icon, and heading green |
| Group controls by task: import → inspect → adjust → export | Scatter settings across unrelated panels |
| Show live numbers in mono, tabular figures | Let counters jitter or reflow while updating |
| Use 4px spacing increments and the 4/8/12/16 radius ramp | Mix arbitrary 7px, 13px, 18px values |
| Label icon-only controls with `aria-label` + tooltip | Ship mystery meat icons |
| Confirm success with a toast and a state change | Rely on a toast alone for destructive results |
| Respect `prefers-reduced-motion` | Animate panels, spinners, or glows indefinitely |
| Keep body copy at 14px, meta at 10–11px | Set 9px paragraphs or 18px control labels |
| Test at 320px width and 200% zoom | Assume a desktop-only pointer and viewport |

**Rejected directions:** light mode as default (the viewport is a dark stage), blue/indigo
accents (collides with model previews and the brand), neumorphism (soft shadows hide state),
and opaque chrome (blocks the asset the user came to inspect).
