# MaiWoods — Brand Guidelines (v1)

This document defines the initial official visual identity of MaiWoods.

Its purpose is to establish a precise, reproducible and scalable visual system for the organization and its open-source projects.

## 1. Brand Overview

MaiWoods is an independent open-source organization focused on building and publishing Magento modules.

The visual identity is intended to communicate:

- technical precision
- clarity
- reliability
- modern software engineering
- open-source craftsmanship

The identity must remain recognizable as MaiWoods without relying on Magento's visual identity.

---

## 2. Logo System

The MaiWoods identity has three components:

1. **MW symbol**
2. **MAIWOODS wordmark**
3. Optional descriptor: **OPEN-SOURCE MAGENTO MODULES**

### 2.1 MW Symbol

The symbol is a geometric monogram formed by:

- a gray **M**
- a blue **W**
- an intentional interlocking relationship between both letters
- a **straight-cut junction** between the M and W

The M and W are visually distinct but belong to one construction.

The geometry is fixed.

Do not:

- redraw the symbol
- alter the M/W relationship
- replace the straight cut with a pointed junction
- stretch or compress the symbol
- round corners
- add outlines, shadows, gradients or 3D effects
- recreate the symbol from a raster image

### 2.2 Wordmark

The official wordmark is: **MAIWOODS**

Color relationship on a light background:

- `MAI` = same gray as the M
- `WOODS` = same blue as the W

The wordmark began from a Montserrat-based construction and was optically adjusted, including horizontal proportion adjustments.

Therefore the official wordmark must be treated as **custom vector artwork**.

Do not recreate the official wordmark by typing `MAIWOODS` in Montserrat and assuming it is equivalent.

The production SVG paths are authoritative.

### 2.3 Descriptor

Approved descriptor: **OPEN-SOURCE MAGENTO MODULES**

The descriptor is optional and contextual.

It:

- explains MaiWoods' current open-source focus
- is secondary to the organization name
- is not part of the organization name itself
- may be omitted when space or legibility requires it

The production descriptor artwork should be preserved as vector paths.

---

## 3. Official Color Palette

### 3.1 MaiWoods Gray

Used on light backgrounds.

- HEX: `#6A707C`
- RGB: `106, 112, 124`

Uses:

- M symbol
- `MAI`
- descriptor

### 3.2 MaiWoods Blue

Primary accent color.

- HEX: `#0FA1F7`
- RGB: `15, 161, 247`

Uses:

- W symbol
- `WOODS`

The blue remains identical in both light- and dark-background logo variants.

### 3.3 MaiWoods Light Gray

Used instead of MaiWoods Gray when the logo is displayed on a dark background.

- HEX: `#D2D4D7`
- RGB: `210, 212, 215`

Uses:

- M symbol
- `MAI`
- descriptor

### 3.4 Color consistency

Within every official logo file:

- M and `MAI` must use exactly the same color
- W and `WOODS` must use exactly the same color
- the descriptor must use the same neutral as M / `MAI`

Do not use visually similar substitute values.

---

## 4. Background Variants

MaiWoods does **not** currently define separate black, white or monochrome logos as official variants.

There are only two approved adaptations of the same two-color logo.

### 4.1 Light-background variant

For white and light surfaces:

- M / MAI / descriptor: `#6A707C`
- W / WOODS: `#0FA1F7`
- logo background: transparent

### 4.2 Dark-background variant

For black and dark surfaces:

- M / MAI / descriptor: `#D2D4D7`
- W / WOODS: `#0FA1F7`
- logo background: transparent

The dark surface belongs to the consuming website, application or document. It is **not embedded inside the logo file**.

A dark-background SVG must have the same geometry, proportions and dimensions as its light-background counterpart. Only the neutral gray changes.

---

## 5. Official Configurations

### 5.1 Symbol

MW symbol only.

Recommended for:

- GitHub organization avatar
- favicon
- compact profile image
- application icon
- constrained UI locations

Files:

- `maiwoods-symbol-light-bg.svg`
- `maiwoods-symbol-dark-bg.svg`

### 5.2 Logo

MW symbol + MAIWOODS wordmark.

Recommended for:

- website headers
- repository documentation
- navigation
- institutional layouts where the organization name should be explicit

Files:

- `maiwoods-horizontal-light-bg.svg`
- `maiwoods-horizontal-dark-bg.svg`

### 5.3 Logo with descriptor

MW symbol + MAIWOODS + OPEN-SOURCE MAGENTO MODULES.

Recommended when the audience benefits from immediate context about what MaiWoods currently publishes.

Files:

- `maiwoods-horizontal-descriptor-light-bg.svg`
- `maiwoods-horizontal-descriptor-dark-bg.svg`

Do not use the descriptor variant at a size where the descriptor becomes difficult to read.

---

## 6. Typography

### 6.1 Brand Typeface

Primary supporting brand typeface: **Montserrat**

Montserrat may be used for:

- headings
- documentation
- supporting brand communication
- brand-adjacent web content

### 6.2 Official Wordmark

The official MAIWOODS wordmark is not live typography.

Its final proportions were optically adjusted from a Montserrat-based construction.

Production logo assets must use the approved vector paths.

### 6.3 Descriptor

The descriptor is also preserved as approved vector artwork in production logo assets.

### 6.4 Font Files

Font binaries are not stored in this repository.

Montserrat should be obtained from an authorized distributor such as Google Fonts or the official Montserrat project.

---

## 7. Proportions and Alignment

The approved master defines:

- symbol aspect ratio
- M/W relationship
- wordmark proportions
- symbol-to-wordmark scale
- horizontal gap between symbol and wordmark
- wordmark-to-descriptor spacing
- descriptor tracking

These relationships must not be independently adjusted when producing color variants.

Light- and dark-background variants of the same configuration must have:

- identical geometry
- identical viewBox
- identical width and height
- identical object positions

Only the approved neutral gray may differ.

---

## 8. Clear Space

Production SVG assets may use a tight viewBox around the artwork.

Clear space is a layout requirement and is not required to be embedded as transparent padding inside the SVG asset.

Layouts using the MaiWoods identity must preserve sufficient clear space around the logo.

Define **X** as the width of the left vertical stem of the M.

Recommended external clear space:

- top: at least `1X`
- bottom: at least `1X`
- left: at least `1X`
- right: at least `1X`

No text, border, image or UI element should intrude into this area.

---

## 9. Minimum Digital Sizes

Initial recommendations:

- symbol only: minimum `24 px` high
- logo without descriptor: minimum `160 px` wide
- logo with descriptor: minimum `320 px` wide

If the descriptor is not comfortably readable, use the logo without descriptor.

These limits may be refined after practical usage testing.

---

## 10. Incorrect Usage

Do not:

- alter the M/W geometry
- change the straight-cut junction
- stretch or compress an official production asset
- change relative proportions
- change wordmark spacing
- substitute other grays or blues
- use different colors for M and `MAI`
- use different colors for W and `WOODS`
- add gradients, shadows, bevels or effects
- add an embedded white, black or dark rectangular background
- create independent black or white versions without an explicit brand decision
- recreate the wordmark with live text
- redraw the logo from PNG
- regenerate variants using image-generation tools

---

## 11. Canonical Source and Production Formats

### Editable source

`source/maiwoods-brand-master.svg`

Format: **Inkscape SVG**

Purpose:

- editable source of truth
- preserve layers and object organization
- support intentional future brand changes

### Production assets

All files inside `logo/` are: **Plain SVG**

Production assets:

- contain only required artwork
- use transparent backgrounds
- contain final wordmark and descriptor as vector paths
- do not depend on Montserrat being installed
- do not contain reference PNGs
- do not contain unused construction objects

### Raster exports

Raster assets, when required, must be generated on demand from the official production SVG files.

Raster exports are not part of the canonical brand repository and must never be used as the source for another official logo asset.

---

## 12. Open-Source Usage

### GitHub organization avatar

Use the MW symbol.

Choose the light- or dark-background variant according to the actual surface when the platform allows it.

If a raster file is required, export it from the official symbol SVG.

### Repository README

Use either:

- the logo without descriptor, or
- the logo with descriptor when contextual explanation is useful

### Websites

Use SVG whenever possible.

Do not embed background rectangles inside the logo simply to force a light or dark presentation.

### Package Registries / Marketplaces

Use the approved symbol or logo configuration according to the platform's format and available space.

---

## 13. Governance

This document defines the MaiWoods visual identity baseline.

Any intentional change to:

- MW geometry
- wordmark geometry
- descriptor
- palette
- background variants
- proportions
- spacing
- typography
- naming conventions

must be reflected in the canonical source, production assets and this documentation.
