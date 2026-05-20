# Experiment Backlog

## Candidate lanes to investigate

1. Semantic/layer-wise vectorization
2. Differentiable vector rendering: DiffVG, LIVE-style optimization
3. SVG generation models: StarVector / VLM-to-SVG
4. Primitive and curve fitting: arcs, circles, symmetry, spline fairing
5. Segmentation-first pipelines: SAM/CLIP/edge confidence + tracing
6. Topology-safe layer assembly: seam-free adjacent regions, z-order, shared boundaries
7. Stroke/centerline extraction for line art, handwriting, diagrams, thin logos
8. Gradient-fill compression for smooth regions
9. Community evidence: Reddit/HN/GitHub issues on practical pipelines
10. Superpixel/region-merging simplification before tracing
11. Scored candidate-search and benchmark harness: render-back metrics, structure/editability metrics, golden-set regression
12. Layer decomposition / peeling front-end: isolate object layers, preserve z-order, vectorize simpler transparent layers locally
13. Planar BRep / half-edge intermediate and verified SVG normalization: watertight shared-edge graph, junction snapping, Scour/SVGO cleanup after render-back checks
14. Text-aware semantic reconstruction: OCR text-region routing, font recognition/matching, SVG `<text>` or font-derived glyph paths instead of traced letter outlines
15. Junction/keypoint-aware stroke graph reconstruction for line drawings, diagrams, floorplans, and thin technical marks

## Ranked implementation experiments

1. **Scored candidate-search and benchmark harness**
   - Input: golden raster/SVG corpus and candidate SVG generators.
   - Steps: run multiple local candidates, render SVGs back to raster, compute visual/edge/topology/color/structure/runtime metrics, select best candidate by asset class, and write regression reports.
   - Source anchors: https://github.com/raphaelmansuy/edgesvg, https://raphaelmansuy.github.io/edgesvg/, https://arxiv.org/html/2604.08809, https://openaccess.thecvf.com/content/CVPR2025/papers/Rodriguez_StarVector_Generating_Scalable_Vector_Graphics_Code_from_Images_and_Text_CVPR_2025_paper.pdf
   - Why top priority: it is lightweight and turns every future architectural lane into a measurable candidate. Without this, we risk optimizing subjective examples or overfitting tracer parameters.

2. **Superpixel region-merging simplifier feeding topology-safe tracing**
   - Input: raster image; output: simplified region map and adjacency graph.
   - Steps: SLIC oversegmentation, region adjacency graph, merge-gain scoring using color error + boundary length + area/variance + edge-strength veto, save progressive LOD states, then trace shared boundaries.
   - Source anchors: https://arxiv.org/html/2409.15940v1, https://arxiv.org/html/2406.09794v1, https://github.com/sjtuplayer/SuperSVG, https://www.epfl.ch/labs/ivrl/research/slic-superpixels/
   - Why top priority: replaces blunt color quantization with controlled simplification; fully local and CPU-friendly if implemented with scikit-image/OpenCV; directly reduces tiny noisy regions before path fitting.

3. **Planar BRep + topology-safe segmentation-first pipeline with shared boundaries**
   - Input: quantized raster or segmentation masks.
   - Steps: connected components, adjacency graph, boundary following with opposing-label capture, unique shared-edge storage, junction snapping, simplify each shared edge once, seam-safe SVG assembly, z-order/layer validation, then verified SVG cleanup.
   - Source anchors: https://github.com/chiggum/mindthegap, http://chiggum.github.io/mindthegap/, https://github.com/mzucker/maptrace, https://mzucker.github.io/2018/05/14/maptrace.html, https://ma-xu.github.io/LIVE/, https://github.com/scour-project/scour, https://github.com/svg/svgo
   - Why top priority: eliminates cracks/overlaps and wrong topology, which are structural failures not fixable by VTracer parameter tweaks. The maptrace-style BRep gives a concrete CPU-friendly implementation form for shared boundaries and topology-safe simplification.

4. **Text-aware semantic reconstruction for logos/diagrams/wordmarks**
   - Input: raster image with likely text; output: text boxes reconstructed as SVG `<text>` or clean font-derived glyph paths, plus a mask for non-text tracing.
   - Steps: Tesseract OCR at one or more scales, word/line box extraction, text mask subtraction from segmentation, local font shortlist matching by render-back score, optional gated Lens font recognition for open-source font suggestions, then fallback to tracing when OCR/font confidence is weak.
   - Source anchors: https://github.com/mixfont/lens, https://tesseractocr.org/, https://github.com/tesseract-ocr/tesseract, https://github.com/PaddlePaddle/PaddleOCR, https://arxiv.org/abs/1507.03196, https://danmarshall.github.io/google-font-to-svg-path/
   - Why high priority: text-heavy logos, badges, diagrams, and UI assets are badly served by contour tracing. Reconstructing typography can cut thousands of noisy nodes while improving editability, and the first baseline can be fully local/CPU with Tesseract plus installed fonts.

5. **Path refitting + primitive recovery module**
   - Input: masks or traced SVG paths from VTracer/ImageTracerJS/segmentation-first pipeline.
   - Steps: cusp detection, split contours at corners, fit cubic Beziers with Schneider-style algorithm, detect straight lines/circles/ellipses/arcs, choose simplest path under raster error budget.
   - Source anchors: https://github.com/vladamakaric/rasterToVector, https://github.com/jankovicsandras/imagetracerjs, https://github.com/JohnForster/fitcurves, https://giters.com/gavincangan/fitCurves
   - Why high priority: fully local, complements every other lane, targets the visible “too many nodes / pixel-stair contour” quality gap.

6. **Junction-aware stroke graph reconstruction for line art/diagrams**
   - Input: likely line-art components; output: editable SVG strokes/paths with clean graph topology, not filled double outlines.
   - Steps: classify line-art components, binarize/skeletonize, extract endpoints/branchpoints/crossings/high-curvature nodes, trace edges, repair/prune topology, estimate stroke width from distance transform, fit lines/curves, and score graph connectivity plus render-back fidelity.
   - Source anchors: https://www.cse.cuhk.edu.hk/~ttwong/papers/linevector/linevector.html, https://ttwong12.github.io/papers/linevector/linevector.pdf, https://californiachen.github.io/files/2018TVC/paper.pdf, https://chuhan89.com/publication/guo-2019-deep/guo-2019-deep.pdf, https://github.com/ivanpuhachov/line-drawing-vectorization-polyvector-flow, https://arxiv.org/pdf/2003.05471, https://art-programmer.github.io/floorplan-transformation.html
   - Why high priority: simple centerline tracing catches the representation issue but fails at junctions. A stroke graph lane targets the editability/control-point gap that users notice in VTracer/Potrace-like outputs.

7. **Stroke-vs-fill representation selector / AutoTrace baseline**
   - Detect long/thin components using skeleton length, distance transform width, area/perimeter, and width variance.
   - Route likely strokes through AutoTrace centerline or the local skeleton graph candidate and emit SVG strokes instead of filled double outlines.
   - Source anchors: https://github.com/autotrace/autotrace, https://github.com/fablabnbg/inkscape-centerline-trace, https://stackoverflow.com/questions/68210415/how-to-get-straight-lines-svg-from-potrace
   - Why high priority: important for sketches, text-like marks, diagrams, icons, and plotter/engraving use cases; Potrace/VTracer-style outline tracing is semantically wrong here. Treat AutoTrace as baseline, not the final topology solution.

8. **Gradient-fill compression for smooth regions**
   - Fit solid, linear-gradient, and radial-gradient candidates inside each mask; select by color error plus SVG complexity.
   - Source anchors: https://arxiv.org/abs/2408.15741, https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/01546.pdf
   - Why medium-high priority: can reduce region explosion on illustrations without depending on huge neural models. Keep as CPU-friendly approximation first.

9. **LIVE or layer-wise vectorization baseline on golden set**
   - Establish whether open-source layer optimization already beats our current baseline on logos/illustrations. Research/rank first; avoid heavy install without approval.

10. **Layer decomposition / peeling front-end**
   - Input: raster design; output: ordered transparent layers/masks for local vectorizers.
   - Steps: start with CPU-friendly pseudo-peeling using connected components + local inpainting/gradient fill; implement LayerPeeler-style diff extraction and reverse-order SVG merge; optionally test LayerD CPU only after approval for model downloads/runtime.
   - Source anchors: https://github.com/kingnobro/LayerPeeler, https://layerpeeler.github.io/, https://arxiv.org/abs/2505.23740, https://github.com/CyberAgentAILab/LayerD, https://arxiv.org/abs/2509.25134, https://cyberagentailab.github.io/LayerD/
   - Why medium priority: can untangle overlapping designs and improve object grouping/z-order, but available repos are either paid-API/heavy (LayerPeeler) or export embedded PNG layers rather than final vector paths (LayerD). Treat as a front-end/mask provider, not a complete local vectorizer.

11. **VTracer/Neplex stacked-vs-cutout baseline candidate**
   - Add `@neplex/vectorizer` or equivalent visioncortex/VTracer access as a cheap candidate generator in the harness, not as the main research lane.
   - Run both `Hierarchical.Stacked` and `Hierarchical.Cutout`, plus `PathSimplifyMode.Spline`, then let metrics choose by asset class.
   - Source anchors: https://github.com/neplextech/vectorizer, https://github.com/visioncortex/vtracer
   - Why medium priority: useful operational baseline and fast local candidate, but not a breakthrough by itself because it largely wraps VTracer/visioncortex.

12. **DiffVG/PyTorch-SVGRender refinement after refitting**
   - Use only after paths are already structurally clean; otherwise differentiable optimization may preserve messy topology.

13. **StarVector/semantic SVG generation for constrained icon/logo mode**
   - Run as a separate candidate generator, not as trusted ground truth. Compare rendered similarity and SVG editability.
