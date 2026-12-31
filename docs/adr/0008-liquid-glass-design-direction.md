# 0008: Liquid Glass design direction

Date: 2026-12-30 · Status: Proposed

Supersedes [ADR 0007](0007-hortus-design-direction.md), which was Proposed and never accepted. Supersedes [ADR 0004](0004-voxel-art-direction-and-generated-graphics.md) in its place. The token-naming and class-stability decisions of [ADR 0002](0002-adopt-willow-bend-design-system.md) still stand.

## Context

ADR 0007 proposed HORTUS, a neumorphic look in greens and browns, for the agentic rebuild. On 2026-12-30 Lawrence supplied a different design brief, Liquid Glass, and asked for this ADR.

The brief sets four colors (`#1A1A1A`, `#4A4A4A`, `#0066FF`, `#FFFFFF`), a system UI type stack, a 12px base radius, translucent blurred panels, iridescent gradients, chromatic aberration, morphing shapes and 400 to 600ms transitions. It rates density 5 of 10, variance 4 of 10 and motion 6 of 10, with full light and dark themes.

Three project constraints shape how the brief can land here:

- The app has to run with the network off (ADR 0005). Nothing on a page may be fetched from another host.
- WCAG 2.2 AA is a gate. Every control needs a visible edge of at least 3:1, and color is always paired with text or an icon.
- The rebuild adds three dense admin surfaces: approval queue, agent activity and visit metrics. Staff read tables and diffs there and approve changes from what they read.

Glass has a known weakness. A translucent panel has no single background color, so text contrast depends on whatever sits behind it. The brief gives no contrast figures. This ADR fixes that in the tokens, the same way ADR 0007 fixed neumorphism's missing edges.

The brief's "Shapes" section points to rounded tokens in its front matter. The front matter has none. Its "Colors" section says the palette is "derived from style keywords" and lists no status or gradient colors. Both gaps are filled below and marked as additions.

## Decision

We will re-skin the site as Liquid Glass through the existing token names in `src/styles.css`. No page gets restyled one by one.

**Base palette.** Four colors from the brief: `#1A1A1A`, `#4A4A4A`, `#0066FF`, `#FFFFFF`. Light is the default theme. The theme toggle stays. No pure black anywhere.

**Type.** The system UI stack for headings, body and labels: hero `clamp(2.5rem, 5vw, 4rem)`, h1 2.25rem at 700, h2 1.5rem, body 1rem at 400 with 1.6 line height and a 72ch measure, labels 0.875rem at 500. Monospace is the system stack (`ui-monospace`, Cascadia Mono, Consolas, Menlo, `monospace`) for IDs, times and trace data. The brief names JetBrains Mono, which no target system ships, so it is left out. See the alternatives.

**Shape and space.** Radius 8, 12 and 20px, with 12px as the base for buttons, cards and fields. The 8 and 20 steps are additions. Spacing uses a 0.5rem base unit. Content sits in a 1280px centered container with 1.5rem side padding. Multi-column layouts collapse below 768px. The `borderRadius` override in `tailwind.config.ts` that forces 0px is removed. Layers follow the brief's z-index contract: base 0, sticky nav 100, overlay 200, modal 300, toast 500.

**Glass rule.** A glass panel is the theme's surface color at 72% opacity with a backdrop blur, a 1px edge and a soft shadow. The only things allowed behind a glass panel are the page color and the four wash colors below. Blur averages what is behind it, so the panel's color always falls between the measured extremes. Text never sits directly on a wash.

**Derived tokens.** Each was measured with the WCAG 2.x contrast formula on 2026-12-30.

| Token | Light theme | Dark theme | Use |
|---|---|---|---|
| Page | `#f5f7fb` | `#1a1a1a` | Page background |
| Solid surface | `#ffffff` | `#242424` | Tables, forms, diffs, fallback for glass |
| Glass tint | `#ffffff` at 72% | `#1a1a1a` at 72% | Nav, cards, dialogs, toasts |
| Wash blue | `#99c2ff` | `#1f4fb3` | Iridescent gradient, decoration only |
| Wash violet | `#c4b0ff` | `#5a3fb0` | Iridescent gradient, decoration only |
| Wash aqua | `#9fe3d9` | `#1c7a70` | Iridescent gradient, decoration only |
| Wash rose | `#ffb3d1` | `#a33a6e` | Iridescent gradient, decoration only |
| Text | `#1a1a1a` | `#ffffff` | Any text |
| Muted text | `#4a4a4a` | `#b8b8b8` | Secondary text |
| Control edge | `#6b6b6b` | `#8f8f8f` | Borders of buttons, fields, cards |
| Accent fill | `#0066ff` | `#6ba6ff` | Primary button, active indicator |
| Accent text | `#0052cc` | `#6ba6ff` | Links and text in the accent color |

Measured ratios. "Worst glass" is the lowest ratio across the glass tint laid over the page and each of the four washes.

| Pair | On solid surface | On page | Worst glass | Passes |
|---|---|---|---|---|
| Light text `#1a1a1a` | 17.40 | 16.23 | 14.70 | Any text |
| Light muted `#4a4a4a` | 8.86 | 8.26 | 7.48 | Any text |
| Light edge `#6b6b6b` | 5.33 | 4.97 | 4.50 | Control edge (needs 3:1) |
| Light accent text `#0052cc` | 6.82 | 6.36 | 5.76 | Any text |
| Light accent fill `#0066ff` | 4.83 | 4.51 | 4.08 | Fills and indicators only |
| Dark text `#ffffff` | 15.52 | 17.40 | 13.11 | Any text |
| Dark muted `#b8b8b8` | 7.83 | 8.77 | 6.61 | Any text |
| Dark edge `#8f8f8f` | 4.80 | 5.38 | 4.05 | Control edge |
| Dark accent `#6ba6ff` | 6.30 | 7.06 | 5.32 | Any text |

Button labels: white on `#0066ff` is 4.83 in the light theme, and white on the hover fill `#0052cc` is 6.82. `#1a1a1a` on `#6ba6ff` is 7.06 in the dark theme.

`#0066ff` reaches only 4.08 as text on light glass, below the 4.5 that body text needs. That is why links use `#0052cc`. In the dark theme `#0066ff` on `#1a1a1a` is 3.60, so the dark accent is the lighter `#6ba6ff`.

**Status colors.** The brief has none. We add four, each always paired with a text label or an icon:

| Status | Light theme | On `#ffffff` | Worst glass | Dark theme | On `#1a1a1a` | Worst glass |
|---|---|---|---|---|---|---|
| Error | `#b3261e` | 6.54 | 5.52 | `#ffb4ab` | 10.25 | 7.72 |
| Warning | `#7a4f00` | 7.13 | 6.02 | `#f2c661` | 10.80 | 8.13 |
| Success | `#1b6b2f` | 6.58 | 5.56 | `#8fd9a0` | 10.44 | 7.87 |
| Info | `#0052cc` | 6.82 | 5.76 | `#9cc4ff` | 9.74 | 7.34 |

**Control rule.** Every button, field and card has a 1px or thicker edge in the control-edge token. Ghost buttons use a 1.5px edge. Focus adds a 2px outline in the accent color, offset by 2px. Blur or shadow is never the only thing that marks a control. Labels sit above inputs, and error text sits below in the error color with an icon.

**Where glass goes.** Glass is for chrome: the navigation bar, public-page cards, dialogs and toasts. Tables, forms, the approval diff, the agent activity list and the metrics tables sit on the solid surface. Staff decide from those screens, and a fixed background keeps them readable.

**Fallbacks.** A glass panel becomes the solid surface in three cases: the browser lacks `backdrop-filter`, the user sets `prefers-reduced-transparency: reduce`, or forced-colors mode is on.

**Motion.** Entry is a fade with a 16px rise over 480ms. Lists stagger by 100ms. Hover is a 1.03 scale with a shadow lift over 200ms. Morphing shapes run on 400 to 600ms curves. Only `transform` and `opacity` animate. Every animation is wrapped so `prefers-reduced-motion: reduce` turns it off. Loading uses shimmer skeletons, which also stop under reduced motion.

**Decoration.** Iridescent gradients, morphing shapes and chromatic aberration are drawn in CSS or inline SVG, behind content or in hero art. None of them is applied to text or to a control.

**Layout.** The hero is a split screen with text on the left. Feature sections alternate text and visual rows. No three equal columns. Full-height sections use `min-h-[100dvh]`.

**Icons and copy.** Icons come from one inline SVG set. No emoji in the UI. The brief suggests Lucide or Heroicons. Either is a new dependency the accepted spec doesn't name, so the choice goes to Lawrence with the spec change below.

**Artwork.** The voxel renderer in `src/graphics/` and the voxel OG image don't fit this look. The accepted spec replaces them with code-drawn botanical SVGs, which were chosen for HORTUS. What replaces them under Liquid Glass is open.

## Alternatives considered

- **Keep HORTUS (ADR 0007).** It already has a full measured contrast table, system fonts, lower motion and opaque surfaces that suit dense admin tables. Rejected because Lawrence chose Liquid Glass on 2026-12-30. Revisit if glass fails an accessibility or performance check we can't fix in tokens.
- **Glass on every surface, admin tables included.** Closest to the brief. Rejected because staff approve changes from those tables, and blur behind dense text costs legibility for no gain. Revisit if a usability pass shows the mixed treatment looks broken.
- **Self-host JetBrains Mono.** Matches the brief exactly and still works offline. Rejected for now because it adds a font file and a license notice (license unverified, next check) for IDs and timestamps that read fine in a system monospace. Revisit if Lawrence wants the named face.
- **Use `#0066ff` for links.** One accent, as the brief lists it. Rejected because it measures 4.08 on light glass and 3.60 on the dark page, both under 4.5. No revisit unless the surfaces change.
- **A white veil for dark glass.** White at 12% over the dark washes was measured first. Muted text fell to 3.64 and the edge to 2.23. Rejected for the dark tint above.

## Consequences

- One change in `src/styles.css` and `tailwind.config.ts` re-skins every page, as ADR 0002 intended.
- The page makes no font request, so it renders the same with the network off.
- The contrast figures hold only while the glass rule holds. A photo, a video or a new gradient color behind a glass panel voids them. A test should fail when a wash token changes without a new measurement.
- The ratios are computed from token values. They are not yet measured in a browser, where blur radius and shadow can shift the result slightly. Next check: sample rendered pixels in Phase 4.
- `backdrop-filter` has a rendering cost. The target laptop has integrated graphics only. Performance is unmeasured. Next check: a frame-time budget for the busiest glass page in Phase 4, with the solid fallback as the fix if it misses.
- Motion sits at 6 of 10, higher than HORTUS. More animation means more reduced-motion paths to test.
- The system UI stack differs by operating system. That is accepted.
- The accepted intent and spec name HORTUS and botanical SVG artwork. Accepting this ADR means a spec change that only Lawrence can accept, a new line in `DECISIONS.md`, and ADR 0007 marked "Superseded by 0008".
- Undoing this is cheap: the token block is one file.

## Related

- ADR 0002: token names and shared classes.
- ADR 0004: superseded.
- ADR 0005: the self-contained stack, which is why webfonts stay out.
- ADR 0007: HORTUS, superseded by this ADR before it was accepted.
