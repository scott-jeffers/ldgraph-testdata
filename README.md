# LDGraph test data

Real GraphPad Prism files (`.pzfx` and `.prism`) for testing LDGraph's import and export.
Every file comes from a public source with a license that allows redistribution
(MIT, BSD, Apache-2.0, CC0, Public Domain Mark, CC-BY, CC-BY-SA, GPL). Nothing under a NonCommercial or NoDerivatives
license, nothing without a license, none of GraphPad's own sample files, and no files that carry
GraphPad's tutorial sticky notes (see [Removed files](#removed-files)).

- `manifest.csv` / `manifest.json`: one row per file with source URL, license, copyright holder,
  table types, Prism version that created and last saved it, size and SHA-256.
- `ATTRIBUTION.md`: credit per source.
- `LICENSES/`: the license text of each source.
- `pzfx/github/<owner>__<repo>/`: files, unmodified, named after their original path.
- `pzfx/<figshare|zenodo>/<record id>/` and `prism/<figshare|zenodo>/<record id>/`: files, unmodified,
  with unsafe characters in the name replaced by `_`. The record id is the Figshare article or
  Zenodo record; its DOI is in the `repository` column of the manifest.

Manifest columns added for the Figshare and Zenodo batches: `source`, `record_title`, `published`,
`prism_format_version` (the `formatVersion` in a `.prism` bundle's `document.json`) and `md5`
(matches the repository's own checksum). For `.prism` files, `table_types` counts data tables by
the `format` field of each data sheet listed in `document.json`.

Files keep their original licenses; they are not relicensed under LDGraph's AGPL.
A file whose source license is GPL stays GPL.

## Coverage (pzfx, from GitHub)

177 files from 55 repositories, 11.8 MB. Created by Prism 5 through 10.5, plus ~10 written by
third-party tools (R `pzfx`, CSVtoPZFX, prismWriter). Table types: XY (80 files), Column (58),
Grouped (50), Contingency (7), Parts of whole (7), Survival (4); 4 files use `HugeTable`.

Multiple variables and Nested tables are not present: Prism does not seem to save those in
`.pzfx`, so they will come from `.prism` files.

## Coverage (Figshare and Zenodo)

Downloaded Dec 16, 2026. Each record's license was read from the live API at download time.

| Source | Format | Files | MB | Table types (files containing) | Prism versions |
|---|---|---|---|---|---|
| Figshare | `.prism` | 106 | 75 | Column 68, XY 43, Grouped 33, Nested 5, Multiple variables 4, Contingency 2, Survival 2, Parts of whole 1 | 10 (98), 11 (8) |
| Figshare | `.pzfx` | 183 | 43 | Column 78, Grouped 56, XY 42, Survival 6, Contingency 4, Parts of whole 1 | 7 to 11 |
| Zenodo | `.prism` | 147 | 38 | Column 84, Grouped 55, XY 54, Survival 6, Multiple variables 4, Nested 2, Contingency 2, Parts of whole 1 | 10 (118), 11 (29) |
| Zenodo | `.pzfx` | 100 | 22 | Column 47, XY 40, Grouped 32, Survival 8, Parts of whole 4, Contingency 1 | 6 to 10 |

Licenses: CC-BY-4.0 (461 files), CC0-1.0 (34), Public Domain Mark (27), CC-BY-4.0 + CC0-1.0
(10, Figshare's "CC BY + CC0"), CC-BY-SA-4.0 (2), MIT (2).

Things worth knowing when writing tests:

- **Multiple variables** tables: 8 `.prism` files. **Nested** tables: 7 `.prism` files.
  Search `table_types` in the manifest.
- 37 files named `.pzfx` are really the old binary Prism format (they start with `PCFFGRA4`).
  Their `format` column says so. Useful for testing a clear "unsupported file" error.
- `.prism` files are zip bundles of JSON (`document.json`, `data/sheets`, `data/sets`,
  `analyses`, `graphs`, `info`) written by Prism 10 and 11.
- Only Figshare is searched exhaustively here: ~1,800 records hold `.pzfx` or `.prism` files,
  but 1,353 have no license in Figshare's metadata and were skipped, as were NC and ND ones.
  We took at most 3 `.prism` per record, 1 `.pzfx` per record and the 200 newest `.pzfx`
  records, plus every remaining `.prism` with Multiple variables or Nested tables. About 40
  files hosted on university storage (Auckland, Monash, KTH) were not reachable and are left out.
- Zenodo blocks cloud networks, so its files were downloaded on a desktop and checked against
  Zenodo's md5. Three Zenodo `.prism` files turned out to be PRISM model-checker source, not
  GraphPad, and were dropped.

## Removed files

On Dec 16, 2026, 71 files (the list is in `REMOVED.txt`) were taken out of the collection and the
manifest because they contained sticky notes from Prism's built-in templates: GraphPad's own tutorial
text and help links, which the uploaders' open licenses don't cover. The coverage tables above count
files before this removal. The collection now holds 642 files.
