# BC Ski Watch design notes

This site uses the shared ski design system with the light theme.
Set `<html data-theme="light">`. The theme is fixed and does not follow the operating system.

Token definitions come before component styles. Spacing, borders, radii, colors, and shadows use the shared tokens.

## Text

- Font family: Inter, system-ui, -apple-system, sans-serif.
- Font sizes: 12, 14, 16, 20, 24, and 28 px only.
- 12 px is for secondary labels. 14–16 px is for body text and controls. 20–28 px is for headings.
- Font weights: 400 for body, 600 for controls and labels, 700 for headings.
- Headings are plain.
- Filter rows and the header grow only as tall as the larger text needs.

## Icons

- Icons are the Lucide line set, inline SVG, `currentColor`, one stroke width.
- Default size is 16 px. Compact forecast and trip panels use 14 px.
- One icon has one meaning. Decorative icons are `aria-hidden`.
- An icon does not replace a visible label or an accessible name.
- Snow uses the snowflake icon. Flights use the plane icon. External links use the arrow-up-right icon. Peak uses the star icon. Validation uses the triangle-alert icon.
- Rows that open show one chevron-down icon. Rows with nothing inside stay plain.
- The Lucide licence is in `icons/LUCIDE-LICENSE.txt`.

## Layout kept from earlier requests

- Compact layout.
- Price-first tabs and the trip-length row.
- Horizontally scrolling filter pills.
- Maps aligned with their side panels: 1280 px container, 65/35 desktop grid, no gap, matching heights.
- No outer padding on `.wrap`.
- The phone schedule panel stays in two columns when the larger text fits without clipping.
- Trip prices are right-aligned in one column, including plain and expandable rows.

## Spacing

Use `--space-0`, `--space-2`, `--space-4`, `--space-8`, `--space-12`, `--space-16`, `--space-20`, `--space-24`, and `--space-32`.
`auto` remains valid for centering and alignment.

Header, coverage text, filter rows, and panel text use 8 px side padding.
On a phone, the header uses two rows with equal 8 px spacing when the larger text does not fit on one row.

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
- Hover: `--color-hover` on unselected controls. A selected filter stays selected on hover.
- Status: `--color-success`, `--color-warning`, `--color-warning-soft`, `--color-danger`, `--color-warm`.
- Heli, Cat, Midweek, Weekend, and mixed map categories use `--color-map-heli`, `--color-map-cat`, `--color-map-midweek`, `--color-map-weekend`, and `--color-map-mixed`.
- Inactive map categories use `--color-map-inactive`.
- Northeast state markers use `--color-state-vt`, `--color-state-nh`, `--color-state-me`, `--color-state-ny`, and `--color-state-other`. Closed resorts use `--color-map-inactive`.
- Legends use the same tokens as the markers they describe.
- Unselected filters stay neutral.
- Date controls use `--color-text`. Travel notes use `--color-text-secondary`.

## Controls

- All controls have a pointer cursor, a hover style on devices that support hover, and a visible focus outline.
- Focus is a 2 px solid outline with a 2 px offset, or a −2 px inset offset inside scrolling or clipped containers.
- Map markers draw the focus outline on the visible pin.
- Touch areas do not cover another control. They grow only into unused space.
- Date-range inputs and trip summaries use the row or control itself as the touch area when that area is already large enough.
- Nested website links expand only inside their own row.
- A filter-row edge fades only when more content is hidden on that side.

## Content behavior

- The browser title and the heading both use `BC Ski Watch`.
- The first map has a `Heli & Cat` heading, matching the schedule map heading.
- Trip rows with no extra detail are plain rows, not expandable controls.
- List website links use the accessible name `Open operator website`.
- Coverage text has side padding.
- The schedule panel wraps its content instead of scrolling sideways.
- Empty heli results show a message and a Clear filters action.
- A multiday load failure shows one error and a Retry button.

## Open items

- Overlapping map labels are unchanged.
- Map and list abbreviations are unchanged.
