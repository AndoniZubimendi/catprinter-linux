# Inkscape templates for the MXW01

Two Inkscape templates matching the CUPS media sizes advertised by
`catprinterd`:

| File | Page | CUPS paper name |
|---|---|---|
| `MXW01 Tape 48x297mm.svg` | 48 × 297 mm | **Cat Tape short** (default) |
| `MXW01 Tape 48x500mm.svg` | 48 × 500 mm | **Cat Tape long** |

The printable width is 48 mm = 384 dots at 203 dpi. The page height is only a
canvas: the daemon trims blank space above and below the artwork, so a short
drawing on the 297 mm page prints as a short strip.

## Install as Inkscape templates

Copy both files to your Inkscape user templates directory:

```sh
mkdir -p ~/.config/inkscape/templates
cp "templates/inkscape/MXW01 Tape 48x297mm.svg" \
   "templates/inkscape/MXW01 Tape 48x500mm.svg" \
   ~/.config/inkscape/templates/
```

Then open Inkscape and use:

```
File → New from Template → MXW01 Tape 48x297mm
```

(or `48x500mm`). The templates include an empty, active **Artwork** layer and a
hidden, locked **Instructions** layer that does not print.

## Printing from Inkscape

1. Draw in the **Artwork** layer.
2. `File → Print`.
3. Select the `CatPrinter` queue.
4. Choose the paper size that matches the template:
   - `Cat Tape short` for 48×297 mm.
   - `Cat Tape long` for 48×500 mm.
5. Keep the scale at **1:1 / 100%**. If Inkscape offers a "Scale" tab, make sure
   it is not fitting the drawing to a different page size.
6. Print.

The template page already matches the selected media, so the printer daemon
should receive it without extra scaling. Blank space at the top and bottom is
trimmed automatically.

## Artwork guidelines

- **Black only.** The MXW01 is monochrome; grays and colors are converted to
  black/white (dithered or thresholded).
- **Keep important content inside the 1 mm side guides.** The full 48 mm is
  printable, but a small margin protects against edge clipping.
- **Minimum line width:** around 0.2–0.25 mm for reliable printing.
- **Minimum text size:** around 2.5 mm (≈ 7 pt) for readability on thermal
  paper.
- **Use vector shapes and text.** The daemon renders at 203 dpi; bitmap images
  should be at least 384 px wide.
- **The 48×297/500 mm page is a maximum.** For a short note, draw near the top;
  the rest is trimmed.
- **No cutting marks or page borders** unless you want them printed.

## Notes

- The queue default paper is `48x297mm` (`Cat Tape short`).
- The daemon's default maximum strip is 8000 lines (about 1 m); the 500 mm
  template is well inside that.
- If the printer is asleep, the job waits up to `CATPRINTER_PRINTER_WAIT`
  seconds (120 by default).
- Close the official phone app before printing: the MXW01 accepts only one BLE
  central at a time.
