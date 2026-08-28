# MaiWoods — Brand

MaiWoods is an independent open-source organization focused on building and publishing Magento modules.

This repository is the **single source of truth for the MaiWoods visual identity**. It contains the approved brand rules, canonical source artwork, and production SVG assets.

## Purpose

This repository exists to keep the MaiWoods identity consistent across:

- GitHub organization and repositories
- README files and technical documentation
- Websites and landing pages
- Package registries and distribution channels
- Marketplace listings
- Profile images, favicons and application icons
- Presentations and institutional communication

## Brand source of truth

The canonical editable source is:

`source/maiwoods-brand-master.svg`

It must be maintained as an **Inkscape SVG**.

All production logo files must be derived from that master. Production SVG files must be exported as **Plain SVG**.

The master is authoritative for:

- MW symbol geometry
- straight-cut M/W junction
- relative proportions
- wordmark geometry
- descriptor geometry
- approved colors
- spacing

Do not redraw or regenerate the logo from PNG files or generative-image outputs.

## Official logo system

MaiWoods uses one two-color identity with two background adaptations:

- **Light-background variant**
  - M / MAI / descriptor: MaiWoods Gray
  - W / WOODS: MaiWoods Blue
- **Dark-background variant**
  - M / MAI / descriptor: MaiWoods Light Gray
  - W / WOODS: MaiWoods Blue

The blue does not change between variants.

Standard SVG logo assets always have a **transparent background**. A dark or black rectangle is never part of the logo.

## Documentation

- [`docs/brand-guidelines.md`](docs/brand-guidelines.md) — visual identity rules
- [`docs/asset-manifest.md`](docs/asset-manifest.md) — canonical file names and repository structure
- [`docs/export-workflow.md`](docs/export-workflow.md) — Inkscape workflow for producing consistent variants

## Scope

This repository includes:

- official MaiWoods brand guidelines
- canonical editable logo source
- official Plain SVG logo variants

This repository does **not** include:

- Magento module source code
- product-specific UI design systems
- marketing campaign artwork
- independently recreated logo variants

## Governance

Any intentional change to symbol geometry, wordmark geometry, descriptor, palette, proportions, spacing, or approved variants must be reflected in this repository.

Once a production asset is approved, downstream projects should use the official file from this repository rather than recreate it locally.
