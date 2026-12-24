# c75525 visual system

- **Ground and type:** Black background, white Helvetica/sans-serif text, restrained gray borders and secondary labels. Splash text and controls scale from 16px at 900px viewport width to 24px at 1440px and wider; quote and surrounding text are the same size. Narrower/mobile layouts retain 16px.
- **Splash composition:** At desktop widths (900px and above), a centered four-column grid uses its outer columns as margins. The logo spans the two inner columns; the blurb occupies the left inner column and the elliptical tube map occupies the right. Enter and the coordinate field share the next row, aligned under their respective columns. The coordinate input is inset 6.25% of the SVG width to align with the visible outer rim (x=50 within its 800-unit viewBox), not the SVG boundary.
- **Responsive layout:** Below 900px the splash stacks naturally, with Enter and coordinate controls sharing a row below the diagram. Images scale within their containing columns.
- **Navigation and motion:** Enter chooses a random tube destination and plays the wishing-well transition unless reduced motion is requested. Coordinates offer direct lookup. Tube objects are visual markers, not clickable controls.
- **Content:** Optional post titles, black/white tube posts, authored spatial navigation. The social-sharing image remains separate from the studio app icon.
