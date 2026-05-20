# Morning Brief Draft

## Research consensus

The highest-promise direction is not more raw VTracer tuning. The likely jump is a hybrid, measured pipeline:

1. scored candidate-search / benchmark harness first,
2. segmentation / semantic simplification,
3. superpixel/region-merging simplification to avoid noisy color-quantization blobs,
4. topology-safe layer assembly with shared boundaries,
5. a planar BRep/half-edge intermediate so shared edges, junctions, holes, and labels are explicit before SVG emission,
6. representation selection: filled region vs centerline stroke vs gradient fill,
7. text-aware semantic reconstruction for OCR-detectable labels/wordmarks,
8. junction-aware stroke graph reconstruction for line art/diagrams/thin marks,
9. primitive/curve refitting,
10. verified SVG normalization/cleanup,
11. optional layer peeling/decomposition for overlapping graphic designs,
12. optional differentiable refinement.

## Immediate top candidates

- Scored candidate-search harness: run multiple local SVG candidates, render back, score visual fidelity plus editability/structure, and pick the best per asset class. EdgeSVG is the best concrete reference found for this orchestration pattern.
- Superpixel/region-merging simplification: SLIC oversegmentation plus graph-based merging before tracing, inspired by SuperSVG and the 2024 region-merging formalization paper.
- mindthegap/maptrace-style topology-safe vectorization: shared boundaries, no gaps/overlaps between adjacent colored regions, with a concrete planar graph/BRep intermediate before SVG emission.
- Text-aware semantic reconstruction: use OCR to detect text regions, reconstruct with SVG `<text>` or font-derived glyph paths, and trace only non-text artwork. Tesseract is the light local first baseline; Lens is a promising open-weight font-recognition reference but has Torch dependencies and a non-commercial license.
- Junction-aware stroke graph reconstruction: for line drawings, diagrams, floorplans, handwriting-like marks, and thin logos, build a graph of endpoints/branchpoints/crossings plus curve segments and stroke widths. Key references: End-to-End Line Drawing Vectorization, topology extraction for line drawings, Deep Line Drawing Vectorization via line subdivision/topology reconstruction, and PolyVector Flow. The PolyVector Flow repo is too dependency-heavy to run overnight because it needs Gurobi/Qt/Boost/PAAL, but its modules are useful to inspect.
- Path refitting and primitive recovery: Schneider Bezier fitting, arcs/circles/lines, cusp preservation.
- Stroke/centerline extraction: AutoTrace/centerline route remains a cheap baseline for line art where outline tracing creates double paths, but it should be superseded by the junction-aware graph lane when topology matters.
- Segmentation-guided gradient fills: ECCV 2024 direction for concise SVGs with radial/linear gradients.
- Layer decomposition / peeling: LayerPeeler and LayerD show a useful architecture for isolating foreground objects and preserving z-order before vectorization. Current repos are not core local solutions: LayerPeeler uses Gemini/Recraft plus diffusion, and LayerD exports embedded PNG layers unless we use its masks/layers as input to our own local vectorizers.
- SVG cleanup/normalization: Scour and SVGO are useful only as verified postprocessors. They can reduce redundant SVG structure, but should not be expected to fix bad topology or curves.
- Neplex/vectorizer: useful lightweight VTracer/visioncortex wrapper for harness candidates, especially stacked vs cutout comparison. Not a breakthrough lane by itself.
- LIVE layer-wise vectorization: important reference for topology-preserving layer hierarchy, but likely heavier.
- DiffVG / PyTorch-SVGRender: refinement backend after topology is already clean.
- StarVector: semantic SVG generation for logos/icons/diagrams, but hallucination risk and likely heavier.

## Updated best recommendation so far

Start by building a **local vectorization tournament harness**, then plug architectural lanes into it. This is now ranked above implementing any single generation method because it prevents subjective drift and makes every future experiment comparable.

Recommended first scaffold:

1. Create/curate a small golden set: logos, icons, diagrams/line art, flat illustrations, gradients, transparent assets.
2. Candidate generators: current VTracer, ImageTracerJS, AutoTrace/skeleton centerline where appropriate, SLIC-region prototype, gradient-fill prototype, and later primitive-refit variants.
3. Render every candidate SVG back to raster.
4. Score with SSIM/local SSIM, edge F1, foreground IoU, topology component/hole delta, Delta E/color similarity, seam-pixel count, path/node/primitive count, file size, runtime.
5. Pick winners by asset class and write regression reports.
6. Implement the topology lane as a planar BRep/half-edge graph: capture opposing labels along contours, store each boundary once, snap nearby junctions, simplify shared edges once, then serialize to SVG.
7. Add a text router before segmentation: OCR boxes are masked out of normal tracing and reconstructed separately as semantic text or clean glyph paths when render-back scoring validates the choice.
8. Add a line-art router: sparse/thin components go to skeleton-to-graph reconstruction with endpoint/branchpoint/crossing repair, stroke-width estimation, and line/curve fitting; compare against AutoTrace centerline and VTracer outlines.
9. Add Scour/SVGO cleanup only behind render-back verification so postprocessing cannot silently alter appearance.
10. Use failure buckets to route work: topology failures go to shared-boundary/segmentation; high-complexity good-fidelity cases go to simplification/refit; line-art double outlines or broken junctions go to stroke graph reconstruction; smooth color region explosions go to gradient fills; text-heavy failures go to OCR/font reconstruction.
11. Keep LayerPeeler/LayerD as research references and optional gated baselines. Borrow the delta-layer extraction and reverse-order merge idea locally, but avoid paid APIs, diffusion-heavy installs, and PNG-embedded SVG as the final answer.

## Best concrete next experiment

Implement a small CPU-only benchmark harness on the golden benchmark:

- Baseline A: current VTracer output.
- Baseline B: ImageTracerJS output.
- Candidate C: SLIC superpixels -> region-merging graph -> planar BRep/shared-boundary SVG assembly -> cusp-aware Bezier/primitive refit.
- Candidate D: same as C, but route long/thin components to centerline strokes.
- Candidate E: line-art graph candidate: threshold/skeletonize -> endpoints/branchpoints/crossings -> topology repair/pruning -> stroke-width estimation -> SVG strokes/curves.
- Candidate F: gradient-fill compression for smooth regions.
- Candidate G: pseudo-layer peeling for overlapping flat designs: connected-component/top-layer guess -> lightweight OpenCV/local-color inpaint -> layer diff extraction -> local vectorization -> reverse-order merge.
- Candidate H: maptrace-style BRep baseline for flat diagrams/maps/icons, plus Scour/SVGO verified cleanup.
- Candidate I: text-aware reconstruction: Tesseract OCR -> text mask removal -> local font rendering/matching -> SVG `<text>` or font-derived glyph paths, with Lens as an optional gated font-recognition assist.

Evaluation: rendered similarity to source, local failure metrics, seam pixels on contrasting backgrounds, topology deltas, node/path/primitive count, file size, runtime, and qualitative editability on logos/icons/diagrams.

Why this is ranked above more tracer tweaking: the research now points to structural gaps in normal open-source tracing: global color quantization creates noisy tiny regions, independent adjacent paths create seams, outline tracers mishandle true strokes and junctions, text-heavy assets should often be reconstructed as typography rather than traced outlines, solid-color-only tracing oversegments gradients, overlapping objects lose semantic layer order, and unmeasured pipelines regress silently.
