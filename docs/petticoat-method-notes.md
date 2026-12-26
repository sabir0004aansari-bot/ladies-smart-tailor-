# Petticoat pattern method notes

Status: research notes only — not a production cutting pattern.

## Why the app must not infer one universal panel formula

The available published methods describe different constructions:

- A six-panel Indian petticoat course describes a specific six-panel construction, its own waist/hip/length measurements, panel pieces and belt. It is not a universal rule for every straight or flared petticoat.
  Source: https://www.ushasew.com/wp-content/uploads/2025/09/Indian-Garment-Design-Course.pdf
- A separate Indian tailoring course gives another six-panel drafting method and a stated fabric-width/material assumption. Its dimensions and steps belong to that particular method.
  Source: https://zippfield.com/cutting-and-tailoring-course-book.pdf
- SewGuide describes a fitted upper section with six lower panels (three front and three back) and notes fabric quantity depends on the design.
  Source: https://sewguide.com/petticoat-skirt/
- Tailoring With Usha has a distinct A-line petticoat tutorial and separate four- and six-panel methods.
  Source: https://www.youtube.com/watch?v=vOfDNg1r53U

These constructions are not interchangeable. In particular, panel count, seam allowance, fold placement, waist shaping, closure/placket and hem fullness depend on the selected construction and fabric.

## Current app behavior

The petticoat screen records fabric width and seam allowance as optional planning notes. They do not currently calculate panel count or cutting layout. Keep that limitation explicit until a single construction method is selected and checked against a tailor-made sample.

## Requirements before implementing a cutting layout

1. Name the construction method (for example, a specified six-panel method), rather than silently applying it to every style.
2. Record usable fabric width, excluding unusable selvedge if applicable, and the intended fold/cut arrangement.
3. Define whether entered waist/hip/hem values are body measurements or finished garment circumferences, and define ease separately.
4. Account for seam and hem allowances without double-counting them.
5. Test the paper pattern and a sewn sample with an experienced tailor before describing the result as production-ready.

Until those checks are complete, label diagrams as illustrative drafts and tell users not to cut fabric by measuring the screen or printed drawing.
