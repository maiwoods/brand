# MaiWoods — Asset Manifest

This document defines the canonical repository structure and production asset names for the MaiWoods brand.

## 1. Repository Structure

```text
brand/
├── README.md
├── docs/
│   ├── brand-guidelines.md
│   ├── asset-manifest.md
│   └── export-workflow.md
├── source/
│   └── maiwoods-brand-master.svg
└── logo/
    ├── symbol/
    │   ├── maiwoods-symbol-light-bg.svg
    │   └── maiwoods-symbol-dark-bg.svg
    ├── horizontal/
    │   ├── maiwoods-horizontal-light-bg.svg
    │   └── maiwoods-horizontal-dark-bg.svg
    └── horizontal-descriptor/
        ├── maiwoods-horizontal-descriptor-light-bg.svg
        └── maiwoods-horizontal-descriptor-dark-bg.svg
```

Only the files that are actually required should be created.

Raster or platform-specific export directories may be added later only if a permanent repository-level use case appears.

---

## 2. Canonical Source

### `source/maiwoods-brand-master.svg`

Format: **Inkscape SVG**

This is the only editable source of truth.

Recommended object/layer organization:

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

The master may retain live text if desired for intentional future editing, but all production assets must contain the approved wordmark and descriptor as vector paths.

The master must preserve:

- approved MW geometry
- straight M/W cut
- final proportions
- approved colors
- approved composition and spacing

---

## 3. Symbol Assets

### `logo/symbol/maiwoods-symbol-light-bg.svg`

Format: Plain SVG  
Background: transparent

Colors:

- M: `#6A707C`
- W: `#0FA1F7`

### `logo/symbol/maiwoods-symbol-dark-bg.svg`

Format: Plain SVG  
Background: transparent

Colors:

- M: `#D2D4D7`
- W: `#0FA1F7`

Both files must have identical:

- geometry
- width
- height
- viewBox

Only the M color changes.

---

## 4. Logo Assets

### `logo/horizontal/maiwoods-horizontal-light-bg.svg`

MW symbol + MAIWOODS.

Format: Plain SVG  
Background: transparent

Colors:

- M + MAI: `#6A707C`
- W + WOODS: `#0FA1F7`

### `logo/horizontal/maiwoods-horizontal-dark-bg.svg`

MW symbol + MAIWOODS.

Format: Plain SVG  
Background: transparent

Colors:

- M + MAI: `#D2D4D7`
- W + WOODS: `#0FA1F7`

Both files must have identical:

- geometry
- width
- height
- viewBox

Only the neutral gray changes.

---

## 5. Logo with Descriptor Assets

### `logo/horizontal-descriptor/maiwoods-horizontal-descriptor-light-bg.svg`

MW symbol + MAIWOODS + OPEN-SOURCE MAGENTO MODULES.

Format: Plain SVG  
Background: transparent

Colors:

- M + MAI + descriptor: `#6A707C`
- W + WOODS: `#0FA1F7`

### `logo/horizontal-descriptor/maiwoods-horizontal-descriptor-dark-bg.svg`

MW symbol + MAIWOODS + OPEN-SOURCE MAGENTO MODULES.

Format: Plain SVG  
Background: transparent

Colors:

- M + MAI + descriptor: `#D2D4D7`
- W + WOODS: `#0FA1F7`

Both files must have identical:

- geometry
- width
- height
- viewBox

Only the neutral gray changes.

---

## 6. No Official Black / White Variants

The initial MaiWoods identity does **not** define:

- black logo
- white logo
- black-and-blue logo
- white-and-blue logo
- logo with embedded black background

If a future real-world requirement needs a monochrome version, it must be defined as a new official brand decision rather than improvised locally.

---

## 7. File Naming Rules

Use lowercase kebab-case.

Background suffixes:

- `light-bg`
- `dark-bg`

Do not use `black`, `white`, `color`, or `dark` as ambiguous variant names in the initial system.

The suffix describes the **background the asset is designed to be placed on**, not a background embedded in the asset.

---

## 8. Future Assets

Do not create speculative variants merely for completeness.

Potential future additions, only when needed:

- favicon exports
- app-icon compositions
- social profile crops
- marketplace-specific exports
- print-specific formats
- vertical lockups
- monochrome variants

Raster exports required for one-off use should be generated on demand from the official SVG assets and do not need to be versioned in this repository.

Any future official asset must be derived from the canonical master and documented here.
