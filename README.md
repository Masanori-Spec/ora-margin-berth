# OraMarginBerth 1.0

[配布ZIPをダウンロード](./OraMarginBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Trim empty layer margins in a flat **OpenRaster (.ora)** project, with explicit bounds protection and an exact shared-image byte planner. Preserve pixels, including RGB stored under alpha zero, visibility, opacity, layer order, and global placement. Same PNG used by several layers? Different protected editing regions may need different minimum bounds. The planner decides whether those instances should share a larger crop, have separate crops, or keep the original PNG.

## Start

Python 3.10+ and Pillow (tested Pillow 13.0.0):

    python -m pip install -r requirements.txt
    python ora_margin_berth.py inspect examples/case01/source.ora
    python ora_margin_berth.py trim examples/case01/plan.json demo-output

Open demo-output/trimmed.ora in GIMP or another ORA-capable editor. The report lists input/output SHA-256, old/new offsets and bounds, original/new layer PNG payload and stored pixel counts. Use a new output directory; original remains untouched. Exit 0 is a candidate. Exit 2 holds and writes a reason-only report if a new directory can be created.

### Your own drawing

The inspector prints a template; copy it into plan.json beside the trusted local ORA. Example:

    {
      "file": "source.ora",
      "source_sha256": "<exact inspected SHA-256>",
      "locked": [4],
      "protected": {"1":[[0,12,4,18]]},
      "strip_exif": false
    }

Layer indices are one-based, top-to-bottom. locked keeps that layer's original full image, original PNG bytes and offset; internal ZIP member names may change. protected lists pixel rectangles **in global image coordinates** [left,top,right,bottom), including off-canvas parts if within the original layer. These must remain inside the layer's new bounds, even if all their pixels are zero. An all-zero layer without protection can use canonical top-left 1×1. No nonzero RGBA sample is removed.

### Metadata and GIMP-exported files

RGB under alpha zero counts as data; alpha-only trimming is not performed. PNG pre-IDAT sRGB, gAMA, cHRM, iCCP, bKGD, pHYs, tIME and sBIT chunks are supported and copied verbatim to cropped variants. Other metadata types or unsupported placement hold. The original PNG can be retained byte-for-byte.

GIMP 3.0.4's own ORA export includes eXIf layer data. **Default strip_exif=false holds all EXIF-bearing layer extents at their full original bounds**, because cropped pixels would otherwise leave potentially stale dimension metadata. A plan may explicitly set strip_exif=true to allow EXIF removal from cropped variants (identity orientation only); other recognized PNG chunks remain unchanged. Orientation other than 1 is held when strip mode is requested. If the optimizer retains the full original PNG, its EXIF remains. Source data and cached previews may contain other metadata. This is not a metadata sanitizer, privacy tool or a guarantee of removing EXIF from the whole archive. Decide deliberately whether editing bounds can change and whether layer EXIF must be retained.

## Exact objective

Compute each layer's minimal required source rectangle containing any nonzero channel value and protected editing rectangles. For each shared source PNG enumerate every union of nonempty subsets of those required rectangles, plus the full source. Each candidate's payload is encoded with Pillow PNG level 9 (or the original byte payload for the full image). A candidate covers every layer whose required rectangle it contains. Solve the finite weighted set cover by dynamic programming on the mask of covered layer indices. Objective: minimum sum of distinct layer PNG member payload bytes, then fewest variants, then lexicographically smallest sorted rectangle sequence. This is exact for the bounded candidate family, not an exhaustive search over arbitrary larger rectangles or alternative PNG encoders. Full source is always available, so payload objective never worsens.

Assign each layer to the first chosen covering rectangle, correct x/y by crop origin, and verify reconstruction over its original extent. Data are remapped to deterministic internal member names. Layer image payloads can shrink while the archive's total ZIP footprint changes differently; ZIP overhead, XML and cached previews are not in the optimization objective. Existing mergedimage and thumbnail bytes are copied unchanged because pixels are retained; their pre-existing correctness is not independently certified by the production tool.

## Existing feature comparison and evidence

[OpenRaster FileLayout](https://wiki.freedesktop.org/Specifications/OpenRaster/Draft/FileLayout/) and [LayersStack](https://wiki.freedesktop.org/Specifications/OpenRaster/Draft/LayersStack/) define member paths, layer offsets, opacity and source-over. [GIMP Crop Layers to Content](https://docs.gimp.org/3.0/en/gimp-layer-crop-to-content.html) already crops individual selected layers. This workbench adds global protected editing regions, preservation of all nonzero RGBA samples, sharing decisions optimized over real PNG payload bytes, and package-level reconstruction checks. It is not a claim no other optimizer can crop margins.

- Twelve CLI synthetic ORAs / sixty layers: independent pixel-by-pixel reconstruction of 229,536 stored pixel positions, including 492 nonzero invisible-RGB positions; byte-identical cached previews and protected/locked regions. Independent partition and set-combination enumeration checked 1,536 candidates.
- Another 180 seeded optimizer cases: 1,208,686 independent candidate combinations; every objective and deterministic tie selection agreed. Four malformed/stale/unsupported plans held; an additional EXIF orientation strip hold was checked.
- Synthetic original layer PNG payloads total 174,579 bytes, outputs total 7,027 bytes. Some inputs deliberately use uncompressed PNG DEFLATE level 0; this is an example-specific result, not an expected percentage for realistic artwork.
- GIMP 3.0.4 console loaded all twelve source/output ORA pairs. Actual GIMP visible-layer composition matched at 144,000 RGBA positions; its imported layer buffers, expanded to original bounds, matched at 229,536 positions; 60 name/visibility/opacity checks agreed.
- Additional actual GIMP export generated a new five-layer ORA with eXIf and six other ancillary chunks per layer. Default mode kept all original PNGs. Explicit strip mode retained 30 other ancillary chunks exactly and removed EXIF from five cropped layer images. Observed layer payload 14,226→2,509 bytes (includes EXIF removal); both modes reopened in GIMP with 24,000 matching composite pixel positions and 38,256 layer pixel positions. Native-generated metadata-bearing fixtures are temporary and regenerated by tests, not included in the ZIP.
- No Krita, Photoshop, Windows/mobile, group layer/mask, arbitrary ORA artwork or demand validation is claimed.

## Scope and replay

Trusted local ZIP: ≤32 MiB compressed, ≤64 MiB uncompressed member bytes, 3–64 members; first mimetype stored, simple data/*.png names, flat normal source-over stack with 1–16 layers, max eight uses of one image, ≤2048×2048 noninterlaced RGBA8 layers, ≤8 million distinct decoded pixels, canvas ≤4096². Reject unsupported layer attributes, blend modes, group stacks, DTD/entities, unknown ZIP members, unknown PNG chunks and orientations requiring EXIF change. No mask, vector/text, nested groups, generic image scaling, color conversion or content-aware fill. This is a narrow editor for trusted inputs, not a PNG/ZIP sanitizer. Future painting on trimmed transparent margins may require extending layer boundaries; protect intentional editing areas in the plan.

Replay into a fresh directory. Core needs Pillow; native checks use actual GIMP 3.0.4 console (GIMP's Python-Fu batch interpreter):

    python -B tests/test_oracle.py replay
    ABS="$(pwd)/replay"
    SCRIPT="$(pwd)/tests/native_gimp.py"
    gimp-console -n -i -d -f --batch-interpreter=python-fu-eval -b "from pathlib import Path; exec(Path(r'$SCRIPT').read_text()); run(Path(r'$ABS'))" --quit
    python -B tests/test_gimp_export.py replay

GIMP may emit unrelated headless display warnings from other plugins; use the test summary and exit status to assess the actual run. The extra GIMP-export test creates and deletes its own temporary synthetic data. License MIT for code, documentation and originals; external tools separately licensed.
