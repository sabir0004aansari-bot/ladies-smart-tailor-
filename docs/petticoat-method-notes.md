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


## Side-by-side reference check (not app formulas)

Two public course texts give materially different six-piece constructions. The following arithmetic is only a transcription/check of their stated steps, using the same sample inputs to make the difference visible. It must not be combined into one hybrid pattern.

### Method A — Usha Cutting & Tailoring Course, Chapter 22, pp. 79–80

The chapter calls for waist, hip and total length; it states a 36-inch fabric-width assumption and 2.25 m fabric requirement. Its listed draft steps include:

- O–A = full petticoat length − 2-inch belt
- O–B = hip ÷ 2
- B–E = hip ÷ 12 + 1 inch
- A–D = hip ÷ 6
- B–F = 1/2 inch, joined to E–F
- Waist belt: 2 inches on fold; I–L = waist ÷ 2 + 3 inches on fold

**Arithmetic check only:** for waist 28 in, hip 36 in and full length 40 in, these become O–A = 38 in, O–B = 18 in, B–E = 4 in, A–D = 6 in, B–F = 0.5 in, and belt I–L = 17 in. This is not a complete cut-ready layout; grain, fold, seam/hem allowances and actual fabric layout still need to be reconciled against the book diagram and a sample.

Source: https://zippfield.com/cutting-and-tailoring-course-book.pdf (Chapter 22, pp. 79–80).

### Method B — Level-4 Apparel, Made-ups and Home Furnishing, “Six Piece Petticoat,” pp. 181–182

This text describes six pieces, with two centre pieces and four side pieces. It separately states its own example: waist 28 in, hip 36 in, full length 40 in, and 1.5- or 2-inch casing. Its draft instructions include:

- 0–1 and 2–3 = full length + 2 inches
- 0–2 and 3–1 = half round waist + 4 inches
- 0–4 = hip ÷ 12
- 3–5 = hip ÷ 6
- 4–6 and 5–7 = 1/2 inch; join the specified points with slight curves

**Arithmetic check only:** with the stated example, these become 42 in, 18 in, 3 in, 6 in and 0.5 in respectively. The same text says the top girth is 4–5 inches more than the waist and the bottom round is about twice the full length. Those are construction-specific statements, not universal ease rules.

Source: https://rajshaladarpan.rajasthan.gov.in/SD1/Home/Public2/VocationalSchool/Textbook/12th_Apparel.pdf (pp. 181–182).

### Implementation decision

Do not use either method to drive the current Straight/Flared controls yet. They are separately documented six-piece constructions with different drafting steps and assumptions. Before implementing either one, a tailor must confirm the selected method, interpret its diagram, specify usable fabric width/fold/grain and allowances, and validate a sewn sample. The current app's measurement-responsive silhouette remains an illustrative diagram only.
