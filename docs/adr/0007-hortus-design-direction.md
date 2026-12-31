# 0007: HORTUS design direction

Date: 2026-12-28 · Status: Superseded by [ADR 0008](0008-liquid-glass-design-direction.md) on 2026-12-30, before acceptance

Supersedes [ADR 0004](0004-voxel-art-direction-and-generated-graphics.md). The token-naming and class-stability decisions of [ADR 0002](0002-adopt-willow-bend-design-system.md) still stand.

## Context

The site wears the Voxel Art look from ADR 0004: a bright palette, hard offset shadows, square corners forced in `tailwind.config.ts`, and three webfonts loaded from Google Fonts.

The agentic rebuild has to run with the network off, so webfonts fetched at page load can't stay. It also adds three dense admin surfaces (approval queue, agent activity, visit metrics) where a pixel display face reads poorly.

Lawrence set the new direction on 2026-12-26: HORTUS, a closed world. Neumorphism with a terrarium mood, at density 5 of 10, variance 6 of 10 and motion 4 of 10.

Neumorphism has a known weakness. Soft shadows alone don't mark where a control starts and ends, and low-contrast surfaces fail WCAG. This ADR fixes that in the tokens.

## Decision

We will re-skin the site as HORTUS through the existing token names in `src/styles.css`. No page gets restyled one by one.

**Base palette.** Five colors: `#1c2418`, `#10160c`, `#c9d8b8`, `#6a5a3a`, `#4a3e28`. Light is the default theme: `#c9d8b8` surface with `#1c2418` text. Dark reverses the pair. The theme toggle stays.

**Type.** Georgia for headings (h1 2.5rem, 700) and body (1rem, 400). `system-ui` for dense controls. Courier New for IDs, times and trace data. All three are system fonts, so the Google Fonts links leave `index.html`.

**Shape and space.** Radius 4, 8 and 16px. Spacing steps 1, 2 and 4rem. The `borderRadius` override in `tailwind.config.ts` that forces 0px is removed.

**Effects.** Soft paired shadows, gradients, hover states, short transitions and transforms. Every animation is wrapped so `prefers-reduced-motion: reduce` turns it off.

**Derived tokens.** Five colors can't carry shadows, edges and status by themselves. We add tints derived from the base, each measured with the WCAG 2.x contrast formula on 2026-12-28:

| Token | Light theme | Dark theme | Use |
|---|---|---|---|
| Surface | `#c9d8b8` | `#1c2418` | Page and cards |
| Raised surface | `#d6e2c8` | `#243020` | Cards and buttons |
| Sunk surface | `#b9c9a7` | `#10160c` | Fields and wells |
| Shadow highlight | `#e3edd8` | `#2c3a26` | Top-left shadow, decoration only |
| Shadow shade | `#a3b392` | `#090d06` | Bottom-right shadow, decoration only |
| Text | `#1c2418` | `#c9d8b8` | Any text |
| Muted text | `#4a3e28` | `#a9b99a` | Secondary text |
| Control edge | `#6a5a3a` | `#8a9c7a` | Borders of buttons, fields, cards |

Measured ratios that matter:

| Pair | Ratio | Passes |
|---|---|---|
| `#1c2418` on raised `#d6e2c8` | 11.84 | Any text |
| `#1c2418` on sunk `#b9c9a7` | 9.11 | Any text |
| `#4a3e28` on sunk `#b9c9a7` | 5.96 | Any text |
| Edge `#6a5a3a` on `#c9d8b8` | 4.46 | Control edge (needs 3:1) |
| Edge `#6a5a3a` on sunk `#b9c9a7` | 3.82 | Control edge |
| `#c9d8b8` on raised dark `#243020` | 9.22 | Any text |
| `#a9b99a` on `#1c2418` | 7.68 | Any text |
| Edge `#8a9c7a` on `#1c2418` | 5.41 | Control edge |
| Edge `#8a9c7a` on raised dark `#243020` | 4.69 | Control edge |

The two browns fall between 1.53 and 2.75 on the dark greens. In the dark theme they are decoration only, which is why the dark edge is a green tint.

**Control rule.** Every button, field and focus state has a 1px or thicker edge in the control-edge token. Focus adds a 2px outline in the text color, offset by 2px. A shadow is never the only thing that marks a control.

**Status colors.** The base palette has none. We add four, each always paired with a text label or an icon:

| Status | Light theme | On `#c9d8b8` | On sunk `#b9c9a7` | Dark theme | On `#1c2418` |
|---|---|---|---|---|---|
| Error | `#7a1c12` | 6.99 | 5.98 | `#f2a89b` | 8.25 |
| Warning | `#5c4300` | 6.20 | 5.30 | `#e6c66e` | 9.63 |
| Success | `#1d4f24` | 6.37 | 5.45 | `#a3d99b` | 9.85 |
| Info | `#1f4a5c` | 6.39 | not measured | `#9fcfe0` | 9.49 |

**Artwork.** The voxel renderer in `src/graphics/` and the voxel OG image don't fit HORTUS. The spec decides what replaces them. Until then they stay in the tree and off the pages that are re-skinned.

## Alternatives considered

- **Keep Voxel Art.** It works and is tested. Rejected because it depends on webfonts from the network and reads poorly in dense admin tables. Revisit only if HORTUS fails an accessibility check we can't fix in tokens.
- **Pure neumorphism with no edges.** Closest to the mood. Rejected because borderless controls fail WCAG 1.4.11 (3:1 for control boundaries). No revisit.
- **A component library with its own theme.** Faster for the admin surfaces. Rejected because ADR 0002 already gives a token layer that re-skins every page, and a library is a new dependency. Revisit if the admin surfaces need complex widgets such as a data grid.

## Consequences

- One change in `src/styles.css` and `tailwind.config.ts` re-skins every page, as ADR 0002 intended.
- The page makes no font request, so it renders the same with the network off.
- Georgia and Courier New differ slightly by operating system. That is accepted.
- The derived tints are an addition to the five-color brief. Lawrence can reject any of them; the ratios above then need to be measured again.
- Text on the sunk surface must use the text or muted-text token. `#6a5a3a` reaches only 3.82 there and is for edges and large text.
- Undoing this is cheap: the token block is one file.

## Related

- ADR 0002: token names and shared classes.
- ADR 0004: superseded by this ADR.
- ADR 0005: the self-contained stack, which is why webfonts go.
