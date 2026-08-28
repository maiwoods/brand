# MaiWoods — Inkscape Export Workflow

This document defines the recommended workflow for creating official MaiWoods logo assets without introducing geometry, sizing or color inconsistencies.

## 1. Principle

Create the brand geometry once.

After the canonical master is approved:

- do not redraw variants
- do not regenerate them with AI
- do not create dark variants from PNGs
- do not resize one color variant independently from another

All variants must come from the same vector master.

---

## 2. Master File

Work in:

`source/maiwoods-brand-master.svg`

Save it as: **Inkscape SVG**

This file is editable and may contain Inkscape-specific metadata.

Recommended groups/layers:

```text
SYMBOL
  M
  W

WORDMARK
  MAI
  WOODS

DESCRIPTOR
  OPEN-SOURCE MAGENTO MODULES
```

Delete any imported raster reference before treating the master as final.

---

## 3. Finalize the Wordmark

Before producing distribution files:

1. Keep a safe editable copy of the master.
2. Confirm the final MAIWOODS geometry.
3. Confirm the final descriptor geometry.
4. Select the wordmark text.
5. Use **Path → Object to Path**.
6. Repeat for the descriptor.

This prevents production files from depending on locally installed fonts.

Do not change the horizontal scale after the official wordmark has been converted to paths.

---

## 4. Create the Light-Background Production Variant

For the required configuration:

1. Start from the canonical master.
2. Keep the approved geometry and composition.
3. Set:
   - M / MAI / descriptor: `#6A707C`
   - W / WOODS: `#0FA1F7`
4. Confirm **Stroke paint = None** for all logo shapes unless the master explicitly requires otherwise.
5. Confirm no background rectangle exists.
6. Use **File → Save a Copy…**
7. Choose **Plain SVG (*.svg)**.
8. Save using the name from `asset-manifest.md`.

Do not use `Save As` if doing so would replace the editable Inkscape master.

---

## 5. Create the Dark-Background Production Variant

Do not rebuild the file.

Create it from the corresponding approved light-background vector composition.

Change only:

- `#6A707C` → `#D2D4D7`

Do not change:

- blue (`#0FA1F7`)
- geometry
- position
- width
- height
- viewBox
- symbol/wordmark relationship
- descriptor spacing

Export using **File → Save a Copy… → Plain SVG**.

The resulting light- and dark-background files must have identical dimensions.

---

## 6. Creating the Three Configurations

Produce each configuration from the same master.

### Symbol

Keep only the MW symbol.

Export:

- `maiwoods-symbol-light-bg.svg`
- `maiwoods-symbol-dark-bg.svg`

### Logo

Keep:

- MW symbol
- MAIWOODS wordmark

Hide/remove the descriptor for the production copy.

Export:

- `maiwoods-horizontal-light-bg.svg`
- `maiwoods-horizontal-dark-bg.svg`

### Logo with descriptor

Keep all approved components.

Export:

- `maiwoods-horizontal-descriptor-light-bg.svg`
- `maiwoods-horizontal-descriptor-dark-bg.svg`

Within each light/dark pair, the page dimensions and viewBox must be identical.

---

## 7. Transparent Background

Standard logo assets must not contain:

- white background rectangles
- black background rectangles
- dark-gray background rectangles

In Inkscape, page color is a workspace/export setting; it is not a reason to add a background object.

If exporting a raster asset on demand, ensure the page background alpha is transparent unless the specific target format or platform requires otherwise.

---

## 8. Verify Colors

Before export, use **Object → Fill and Stroke** (`Shift + Ctrl + F`).

Approved values:

### Light background

- neutral: `#6A707C`
- blue: `#0FA1F7`

### Dark background

- neutral: `#D2D4D7`
- blue: `#0FA1F7`

For every configuration verify:

- M = MAI
- W = WOODS
- descriptor = neutral

There should be no strokes unless intentionally part of the canonical master.

---

## 9. Verify Dimensions

For every light/dark pair:

1. Open both files.
2. Check page width and height.
3. Confirm the same viewBox.
4. Confirm the same object coordinates.
5. Confirm only the neutral fill color differs.

Never resize the dark-background version separately.

---

## 10. On-Demand Raster Export

Raster files are not versioned as part of the canonical brand repository.

When a PNG or other raster format is required:

1. Open the appropriate official production SVG.
2. Use **File → Export** (`Shift + Ctrl + E`).
3. Select the export area required by the actual use case.
4. Set the required pixel dimensions.
5. Export the required raster format.

The raster file is a derivative asset only.

Never use a raster export to create, modify or reconstruct an official logo variant.

---

## 11. Release Checklist

Before committing a production asset:

- [ ] derived from canonical master
- [ ] correct file name
- [ ] Plain SVG
- [ ] transparent background
- [ ] official colors only
- [ ] no raster reference
- [ ] no unused construction objects
- [ ] wordmark converted to paths
- [ ] descriptor converted to paths
- [ ] no font dependency in production file
- [ ] no unintended stroke
- [ ] light/dark pair has identical dimensions
- [ ] blue is identical in both variants
- [ ] only neutral gray changes between light and dark variants
