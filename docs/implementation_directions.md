# Implementation Directions

## 1. Benchmark harness first

Create a small test rig that runs multiple candidate vectorizers against the same images.

For each candidate:

- write SVG,
- render SVG back to PNG,
- compute metrics,
- save comparison sheet,
- record failure bucket.

Suggested metrics:

- SSIM or MAE/PSNR,
- edge F1,
- foreground IoU,
- seam pixel count on dark/light backgrounds,
- connected component and hole count delta,
- path count,
- node/command count,
- file size,
- runtime.

## 2. Candidate lanes

### Baselines

- VTracer for color raster tracing.
- Potrace for monochrome masks.
- ImageTracerJS for lightweight JS tracing.
- AutoTrace centerline for stroke-like images.

### CPU-friendly research lanes

- SLIC superpixel segmentation + region merging.
- Shared-boundary planar graph / BRep SVG assembly.
- OCR/text-aware router for wordmarks and labels.
- Skeleton/centerline stroke reconstruction for line art.
- Bezier curve refitting and primitive recovery.
- SVG gradient fitting for smooth regions.

## 3. Avoid common traps

- Do not optimize for path count alone.
- Do not trust raster similarity alone if the SVG is uneditable.
- Do not trace text as final typography.
- Do not keep tuning VTracer after visible quality stalls.
- Do not use paid APIs or huge GPU models as the core open solution.

## 4. Suggested first milestone

Implement a tiny harness with:

1. 10 golden images,
2. VTracer baseline,
3. ImageTracerJS baseline,
4. SLIC region segmentation prototype,
5. render-back comparison sheets,
6. simple JSON score reports.

Only after this should new algorithms be added.
