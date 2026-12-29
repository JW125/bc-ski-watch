# BC Ski Watch design notes

This site uses the shared ski design system with the light theme.
Set `<html data-theme="light">`. The theme is fixed and does not follow the operating system.

Token definitions come before component styles. Spacing, borders, radii, colors, and shadows use the shared tokens. Typography and icons are unchanged: font sizes, weights, families, line heights, letter spacing, and every emoji and text symbol stay as they were.

## Layout kept from earlier requests

- Compact layout.
- Price-first tabs and the trip-length row.
- Horizontally scrolling filter pills. Rows stay 34 px high.
- Maps aligned with their side panels: 1280 px container, 65/35 desktop grid, no gap, matching heights.
- No outer padding on `.wrap`.

## Spacing

Use `--space-0`, `--space-2`, `--space-4`, `--space-8`, `--space-12`, `--space-16`, `--space-20`, `--space-24`, and `--space-32`.
`auto` remains valid for centering and alignment.

| Previous px | Token |
|---|---|
| 0, 1 | `--space-0` |
| 2, 3 | `--space-2` |
| 4, 5, 6 | `--space-4` |
| 7, 8, 9, 10 | `--space-8` |
| 12, 14 | `--space-12` |
| 16, 18 | `--space-16` |
| 20, 22 | `--space-20` |
| 24 | `--space-24` |
| 28, 32 | `--space-32` |

Header, coverage text, filter rows, and panel text use 8 px side padding.
On the phone header, side padding is 4 px so the controls stay usable.
The phone header keeps the site name visible.

## Borders, radius, and shadows

- 1 px borders for cards, rows, dividers, and controls.
- 2 px only for map pin outlines and strong selected outlines.
- `--radius-none` for joined map panels and divided rows.
- `--radius-sm` for badges.
- `--radius-md` for buttons and inputs.
- `--radius-lg` for cards and standalone panels.
- `--radius-pill` for filters, segmented controls, and map labels.
- `--radius-round` for circular dots.
- Cards and panels have no shadow.
- Map labels use `--shadow-map`, and `--shadow-raised` on hover.

## Color roles

- Page and surfaces: `--color-bg`, `--color-surface`, `--color-subtle`.
- Text: `--color-text`, `--color-text-secondary`, `--color-text-muted`.
- Links: `--color-accent`.
- Selected controls: `--color-selected` and `--color-on-selected`.
- Hover: `--color-hover` on unselected controls. Hover looks different from selection.
- Status: `--color-success`, `--color-warning`, `--color-warning-soft`, `--color-danger`, `--color-warm`.
- Heli, Cat, Midweek, Weekend, and mixed map categories use `--color-map-heli`, `--color-map-cat`, `--color-map-midweek`, `--color-map-weekend`, and `--color-map-mixed`.
- Inactive map categories use `--color-map-inactive`.
- Northeast state markers use `--color-state-vt`, `--color-state-nh`, `--color-state-me`, `--color-state-ny`, and `--color-state-other`. Closed resorts use `--color-map-inactive`.
- Legends use the same tokens as the markers they describe.
- Unselected filters stay neutral.

Muted text that previously used `#64748b` now uses `--color-text-muted`. `#64748b` remains only as `--color-map-inactive`.

## Controls

- All controls have a pointer cursor, a hover style on devices that support hover, and a visible focus outline.
- Focus is a 2 px solid outline with a 2 px offset, or a −2 px inset offset inside scrolling or clipped containers.
- Map markers draw the focus outline on the visible pin.
- Leaflet zoom and attribution controls stay as supplied by Leaflet.
- Touch areas grow with CSS where that is enough. A small click fallback covers the native date select.
- Nested website links expand only inside their own row.
- Filter rows keep their 34 px height.

## Content behavior

- The browser title and the heading both use `BC Ski Watch`.
- The first map has a `Heli & Cat` heading, matching the schedule map heading.
- Trip rows with no extra detail are plain rows, not expandable controls.
- List website links use the accessible name `Open operator website`.
- Filter rows show a CSS edge fade on a phone.
- Coverage text has side padding.
- The schedule panel wraps its content instead of scrolling sideways.
- Empty heli results show a message and a Clear filters action.
- A multiday load failure shows one error and a Retry button.

## Open items

- Overlapping map labels are unchanged.
- Map and list abbreviations are unchanged.
- Typography and icons are unchanged pending a separate decision.
