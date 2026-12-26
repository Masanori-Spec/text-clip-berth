# TextClipBerth v1.0.1

[配布ZIPをダウンロード](./TextClipBerth-v1.0.1.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Explicit vector stencil clips, with the original text operators retained.**

A small offline paired-PDF authoring/preflight utility for geometric lettering,
signs, posters, masked stripes and patterned stencil cards. If a consumer treats
text-only clipping differently from an explicit path, compare the two files
before handoff. No input PDF is edited or overwritten. This is not a general
PDF flattener, font importer, redactor, or PDF compliance validator.

## Run
Python 3.12 and fontTools (tested 4.61.1). No network, service, keys or fees.
From this directory:

    python3 -B text_clip_berth.py examples/01-demo.json my-demo
    python3 -B review.py my-demo --report my-demo-review.json

The output directory must not exist. It contains:
- `source.pdf`: original text-based clipping and painting.
- `path-clip.pdf`: candidate with each clipping text object mapped to paint-only
  (Tr 4→0, 5→1, 6→2, 7→3) and one explicit nonzero path clip after ET.
- `stencil.ttf`: original, unhinted polygon font generated from the project.
- `trace.json`: exact decimal origins and post-ET contour vertices.

The review command additionally needs the installed Poppler commands
pdftoppm and pdftotext, Ghostscript gs (png16m/text extraction), and Python
PyMuPDF, NumPy, Pillow. It reads only the just-generated pair. Exit 0 means the
tested RGB raster pixels at 144 DPI and exact native extraction strings match
in all three engines. Exit 2 means REVIEW_REQUIRED (difference or consumer
unverified). This does not certify visual equivalence at other resolutions,
devices, print workflows or viewers. Keep the source and decide after inspecting
both. The default demo requires review; the no-clipping control passes.
Do not process untrusted PDFs with this review utility.

## Project JSON format (version 1)
Use examples/01-demo.json as a starting point. Decimal values must be integers
or base-10 strings, not JSON floats. PDF coordinates are points, lower-left
origin. All contours are closed automatically.
- glyphs: each uppercase ASCII letter and one space maps to
  {advance: integer, contours: list of vertex lists}. EM=1000. Advance 1..2000;
  coordinate integers -1000..2000; ≤16 contours×64 vertices, ≥3 distinct
  vertices and nonzero signed area per contour. Only space is outline-free.
  Clockwise outer contours and counter-clockwise holes are used in the sample.
  Different windings may cancel; never replace the complete path with even-odd
  or a separate clipping operation per glyph. No topology repair.
- pages: up to 20; each size [width,height] uses positive integer points ≤1200.
  ops is an ordered list (≤80). Supported records:
  - {"op":"save"} / {"op":"restore"}: balanced q/Q, at most 12 levels.
  - {"op":"clip","rect":[x,y,w,h]}: intersect a positive rectangular clip.
  - {"op":"paint","rect":[x,y,w,h],"rgb":[r,g,b]}: opaque DeviceRGB fill, 0..1.
  - {"op":"text","fill":[r,g,b],"stroke":[r,g,b],"line_width":"1.5","runs":[...]}:
    one BT/ET. Each run includes mode (0..7), matrix [a,b,c,d,e,f],
    size (font pt), scale (Tz percent 0<scale≤400), spacing (Tc pt),
    rise (Ts pt), items (TJ array of uppercase/space strings and integer
    thousandth-EM adjustments). Each run explicitly sets Tm; no inherited
    run position. Tw=0. Once a run uses clipping, subsequent runs in that
    BT cannot revert to nonclipping. Negative determinant is allowed and
    contour orientation follows it. Empty strings and spaces have advance
    according to their inputs but add no contours.
- Input ≤2 MB, ≤10000 described glyphs and ≤200000 contour vertices.
  Affine coefficient magnitude ≤16 and translation ≤10000 pt; singular
  matrices held; transformed vertices limited to ±1000000 pt.
  Unknown fields/glyphs, malformed JSON, duplicate keys, invalid save balance
  and pre-existing output directories are held without writing a candidate.

## Exact geometry and important limits
Each glyph pen advances by (advance/1000 × size + Tc) × Tz/100;
a numeric TJ entry shifts by -entry/1000 × size × Tz/100.
For each vertex (u,v), local x is pen + u/1000 × size × Tz/100,
local y is v/1000 × size + rise. The explicit path applies the full text
matrix to these coordinates. Fractions avoid floating rounding, and supported
inputs produce finite decimals. No outlined glyph: no new clip. Multiple
text objects intersect (rather than accumulate together); q/Q restores prior
state. Paint operators and actual text operands are otherwise retained.

The PDF spec's nonzero path semantics are the target, not a guarantee that
different native text engines implement all cases identically. Visible glyphs
and retained mode-3 text are still fonts, not converted to drawing outlines.
Hinting/raster-antialiasing can differ; search/copy behavior can differ and
hidden text is still present, so never use this as a redaction/security tool.
No arbitrary PDFs, imported fonts, curves, shaping, Unicode beyond A–Z+space,
Type 3, CTM changes other than run Tm, transparency, patterns, images,
annotations, tags, vertical writing, printing, physical devices,
accessibility, other PDF readers or arbitrary production files verified.
The supplied sample shapes are original synthetic geometry. No proprietary
font files or personal data included. All outputs private.

## Measured native findings
31 synthetic projects (28 generated / 3 input holds), with 33 rendered pages.
Per engine compared 3,244,032 RGB pixel positions.
| Engine | Exact pages / 33 | Changed RGB positions | Source safe sample error >2 | Path safe sample error >2 |
|---|---:|---:|---:|---:|
| Poppler 26.05.0 | 14 | 103658 | 85120 | 0 |
| Ghostscript 10.05.1 | 5 | 211107 | 170240 | 0 |
| MuPDF 1.26.6 | 5 | 288861 | 94180 | 0 |

An independent angle-sum winding oracle sampled 1,257,536 positions away from
edges on 16 stencil-only pages per engine. Candidate max absolute color error
was 0.5, 0.5, 0.7 respectively. Source mode-7 space-only page 05 produced a
blank clip on all three; the candidate followed the no-outline rule. Empty
string case 17 differed in GS alone. Reversed coincident contours in page 10
produced 9,060 source interior differences in MuPDF. These are observed cases,
not general claims about a renderer. Exact extraction strings can change too.
Only 4 of 28 generated projects pass the strict all-three-engine review;
24 require review. Negative mutations (even-odd, per-contour clipping, forcing
a degenerate clip for empty text) are detected by all engines.

See verification/oracle.json, verification/native/native.json, and
verification/review-*.json for measured reports, examples and results for
all authored fixtures, overview.pdf for a visual overview, SOURCES.md for
primary documentation. Independent matrix composition reads back font
contours and actual PDF content; signed angle-sum sampling checks coverage.
Run `bash tests/verify_release.sh /path/to/new/proof-directory` to regenerate all
examples, outputs, reports and the overview, checking byte identity with the
delivered package. Requires same versions (and ReportLab for overview).
No external code or font bundled. MIT applies to this implementation and
original synthetic examples, not installed external dependencies.

Independent exact-coordinate totals: 28 delivered projects (243 contours,
1,048 vertices, 151 glyph origins) and 671 seeded generated projects
(7,777 contours, 33,320 vertices, 4,755 glyph origins). Read-back tests check
embedded glyph outline vertices/advance, exact transformed output paths,
placement after ET, preservation of all other content-stream lines, and
14 additional malformed cases plus the existing destination guard. Random
tests invoke the same CLI entry in-process for speed.
