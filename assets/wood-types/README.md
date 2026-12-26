# Approved wood texture sets

These are the selected runtime exports for four variants, copied without
recompression from the local working archive. They are tracked in Git.
Gameplay selects from these four variants using `src/woodCatalog.js`. Each log
keeps its matching material bundle through repeated splits and saved best shapes.
See [the integration checklist](../../docs/wood-integration.md) for save migration,
unlock behavior, pile batching, validation, and remaining release checks.

| Variant | Bark exports | Shared top and inner grain |
| --- | --- | --- |
| Red maple 01, Log 2 | `red-maple/log2/bark_color.jpg`; existing `assets/bark_scan_normal.png`, `assets/bark_scan_ao.png`, and `src/generated/barkReliefData.js` | Existing `assets/top.jpg`, `top_n.jpg`, `insidegrain.jpg`, `insidegrain_n.jpg` |
| Red maple 02, Log 1 | `red-maple/log1/bark_*` | Same existing maple top and inner grain |
| Ash 01, full bark | `ash/full-bark/bark_*` | `ash/shared/` |
| Ash 02, exposed wood | `ash/exposed/bark_*` | `ash/shared/` |

Each `bark_*` set includes color JPEG, tangent normal PNG, AO PNG, and signed
CPU relief JSON. Shared ash files contain top/inner color JPEGs and normal PNGs.
The ash inner normal is the approved stronger version. No source PSDs, scans,
intermediate bakes, raw comparisons, or duplicate shared maple maps are copied.

`manifest.json` records source paths, dimensions, byte counts, SHA-256 hashes,
shared dependencies, and the preview material settings. Maps must stay matched
to their variant. Color maps use sRGB; normal and AO maps are linear data. Bark
wraps horizontally and clamps vertically. Ash cap/inner maps clamp both axes.
The relief grid uses periodic U and clamped V, including the bark's random U
offset; gameplay and the preview use 10 mm relief on the existing mesh.

Run `npm run dev`, then open `/tools/bark-bake/ash-preview.html` for all four
tracked sets, or `?wood=ash-full-bark&view=inner` for the ash split face. It does
not require `future_assets/`. Optional historical comparisons require the local
archive and `&diagnostics=1` (or `?diagnostics=1` without other parameters).

Gameplay loads the 20 GPU-compressed exports in `ktx2/`, sharing top/inner maps
within each species. Run `python tools/bark-bake/export_ktx2.py` with KTX-Software
on PATH to regenerate them. The KTX2 manifest records source/output hashes and
encoder settings. Color is sRGB; normal/AO are linear, with full mip chains.
Normals must remain RGB XYZ (`--normal_mode --input_swizzle rgb1`): the encoder's
default RRRG normal packing is incompatible with the game's standard shader.

Vite excludes the manifest-listed JPEG/PNG source images from runtime builds;
they remain available in the repository and development preview. Matching CPU
relief JSON and KTX2 files are included. Editable masters remain in the
separately backed-up working archive.

To deliberately replace these approved exports after new review, run
`python tools/bark-bake/promote_wood_assets.py` with the working archive present.
This copies the selected files and regenerates the manifest; it does not bake
or grade images. Regenerate KTX2 exports afterward. Review the Git diff before
committing a new promotion.

Relief now covers the full height, including matching bark/cap rims. The CPU
grids have no end fade; `relief-generation.json` records their source scans and
recipes. This supersedes the faded relief in the original working exports.
Color, normal, AO and KTX2 textures are unchanged.
