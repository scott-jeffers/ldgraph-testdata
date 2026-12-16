# LDGraph test data

Real GraphPad Prism files (`.pzfx`, and `.prism` coming next) for testing LDGraph's import and export.
Every file comes from a public source with a license that allows redistribution
(MIT, BSD, Apache-2.0, CC0, CC-BY, GPL). Nothing under a NonCommercial or NoDerivatives
license, nothing without a license, and none of GraphPad's own sample files.

- `manifest.csv` / `manifest.json`: one row per file with source URL, license, copyright holder,
  table types, Prism version that created and last saved it, size and SHA-256.
- `ATTRIBUTION.md`: credit per source.
- `LICENSES/`: the license text of each source.
- `pzfx/github/<owner>__<repo>/`: files, unmodified, named after their original path.

Files keep their original licenses; they are not relicensed under LDGraph's AGPL.
A file whose source license is GPL stays GPL.

## Coverage (pzfx, from GitHub)

177 files from 55 repositories, 11.8 MB. Created by Prism 5 through 10.5, plus ~10 written by
third-party tools (R `pzfx`, CSVtoPZFX, prismWriter). Table types: XY (80 files), Column (58),
Grouped (50), Contingency (7), Parts of whole (7), Survival (4); 4 files use `HugeTable`.

Multiple variables and Nested tables are not present: Prism does not seem to save those in
`.pzfx`, so they will come from `.prism` files.

## Next batch

`candidates/zenodo.json` lists 150 `.prism` and 100 more `.pzfx` files on Zenodo under CC-BY 4.0,
CC0, MIT or GPL, with DOI, authors and license. They are not downloaded yet.
