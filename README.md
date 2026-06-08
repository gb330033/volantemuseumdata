Disclosure: This README file was generated with the help of Claude Code. I have personally reviewed it and approved it.

# Volante Design Museum — Data Contribution Guide

This repository holds the product and colorway data for the Volante Design Museum. All data is stored as plain JSON files — no programming experience is required to contribute. This guide explains what every field means and how the two types of files relate to each other.

---

## How Products and Colors Work Together

Every **product** (a jacket, hoodie, vest, etc.) has a list of **colorways** — the color variants it was made in. These two things live in separate files and are linked by ID.

- A **product file** describes what the garment is: its name, fit, materials, features, and which colorways it comes in.
- A **colorway file** describes what a color looks like: its name, the hex color values for the fabric, thread, and hardware, and the texture of the material.

One colorway can be shared across many products. For example, if ten different garments were all made in "Lunar Dust," they all reference the same `lunar-dust` colorway file rather than each defining the color from scratch.

---

## Product Files

A product file is a single JSON file named after the product's ID (e.g. `vanguard-jacket.json`). Here is what each field means:

| Field | What it means |
|-------|---------------|
| `id` | A short, unique identifier for this product. Use lowercase letters and hyphens only (e.g. `vanguard-jacket`). This must be unique across the entire archive. |
| `name` | The full display name shown on the site (e.g. `Vanguard Jacket`). |
| `code` | A 3 letter product code (e.g. `VJK`). Used to match this product to color variants. |
| `type` | The garment category. Known values: `Accessory`, `Cape`, `Dress`, `Gear`, `Hoodie`, `Jacket`, `Knitwear`, `Long Coat`, `Mask`, `Mid-Length`, `Pants`, `Pet`, `Shirt`, `Short Jacket`, `Sweater`, `Sweatshirt`, `T-Shirt`, `Vest`. |
| `fit` | How the garment fits. Use `Flex` for stretch or athletic garments. Leave blank (`""`) for bags, accessories, and gear. |
| `cut` | The available cuts for this garment. Known values: `Straight`, `Curvy`, `Unifit`. Use a list even if there is only one (e.g. `["Curvy"]`). |
| `releaseYear` | The year the product was first released, as a four-digit number (e.g. `2023`). |
| `description` | A one to two sentence description of the garment. |
| `features` | A list of notable features (e.g. `"Zippered pockets"`, `"Weather resistant"`). Each feature is a separate item in the array. |
| `materials` | The material composition (e.g. `98% cotton, 2% spandex`). |
| `care-instructions` | How to care for the garment (e.g. `Machine wash cold`, `Dry clean only`). |
| `colorwayIds` | The IDs of every colorway this product was offered in. These must exactly match the `id` fields of existing colorway files (e.g. `["midnight-fog", "mercenary"]`). |
| `additionalCollections` | Optional. If this product should also appear in a second collection page beyond its primary one, list those collection IDs here. The product's URL and breadcrumbs always point to its primary collection. Sub-collections use a slash (e.g. `"licensed/tmnt"`). |

### Product Template

See [`product_template.json`](product_template.json) for a fully filled-out example.

---

## Colorway Files

A colorway file describes a single color option. It is named after the colorway's ID (e.g. `midnight-fog.json`). Here is what each field means:

### Identity

| Field | What it means |
|-------|---------------|
| `id` | A short, unique identifier for this colorway. Use lowercase letters and hyphens only (e.g. `lunar-dust`). Must match the filename exactly. |
| `name` | The full display name shown on the site (e.g. `Lunar Dust`). |
| `abbreviation` | A 3 character short code unique to the colorway, shown in the page subtitle (e.g. `LND`). |
| `description` | A one-line description of the colorway, generally following the pattern of PRIMARY with SECONDARY and THREAD. (e.g. `Light gray with orange accents and orange topstitching `). |

### Colors

Each colorway has up to five color slots: **primary**, **secondary**, **tertiary**, **thread**, and **hardware**. For each slot there are three fields:

| Field pattern | What it means |
|---------------|---------------|
| `primary` | The human-readable color name for the main fabric (e.g. `Navy`, `Charcoal`, `Port`). |
| `primaryHex` | A hex color code for the primary fabric (e.g. `#eb7611`). Must include the `#` symbol. |
| `primaryTexture` | The material or weave type for the primary fabric. Known values: `canvas`, `poly-knit`, `stretch-cotton`, `nylon`, `hex`, `paw`, `thread`, `metal`. Leave blank if unknown. |

The same pattern applies to `secondary`, `tertiary`, `thread`, and `hardware`.

### Variants

Sometimes the same colorway looks slightly different depending on which garment it was applied to — different materials, slightly different shades, different hardware, etc. The `variants` array handles this.

Each variant overrides only the fields that differ from the base colorway. Every field you leave out of a variant will fall back to the base value.

| Variant field | What it means |
|---------------|---------------|
| `code` | **Required.** Must exactly match the `code` field of the product this variant applies to (e.g. `SKO`). This is how the archive knows which variant to show on which product page. It is never shown to visitors. |
| `name` | The display name for this variant, shown on the colorway detail page (e.g. `Sekko Pants`). |
| `description` | Optional override for the colorway description for this specific product. (e.g. `Light gray with orange accents, black belt & hardware, and orange topstitching`). |
| All color fields | Any of the `primary`, `primaryHex`, `primaryTexture`, `secondary`, etc. fields. Only include the ones that actually differ from the base colorway. |

When a colorway has any variants defined, the base colorway swatch is not shown on the colorway detail page — only the named variants are displayed. This means ALL variants need to be defined for a colorway to be "complete"

### Colorway Template

See [`colorway-template.json`](colorway-template.json) for a fully filled-out example.

---

## Tips

- **IDs must be unique.** Product IDs must be unique across the entire archive. Colorway IDs must be unique across all colorways.
- **IDs must match filenames.** The `id` field in a file must exactly match the filename (without `.json`).
- **Colorway IDs in products must exist.** Every ID listed in a product's `colorwayIds` must correspond to a real colorway file.
- **Leave fields blank rather than deleting them.** Use `""` for empty strings and `[]` for empty arrays. This keeps the file structure consistent and easier to read.
- **Hex codes must include the `#` symbol** (e.g. `#ffffff`, not `ffffff`).
