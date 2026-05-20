
## Resource constraints update
Sid allowed installs only if lightweight and useful. No GPU is available. Avoid GPU-centric methods, huge model downloads, heavy builds, or long high-CPU jobs on this server without separate approval. Prioritize CPU-friendly research, repo inspection, paper review, small proof spikes, and lightweight tools. Treat StarVector/LIVE/DiffVG as research/ranking candidates first; do not run heavy model installs overnight unless clearly lightweight/CPU-feasible.

## 2026-05-19 iteration: curve/primitive fitting as a post-trace quality jump

### Why this angle
Previous notes already identified layer-wise vectorization, differentiable refinement, semantic SVG generation, and segmentation-first workflows. This pass looked at a lower-level but still architectural gap: commercial vectorizers often look better because boundaries are converted into fewer, smoother, more intentional curves and geometric primitives, rather than just faithfully tracing pixel stair-steps. This is not another VTracer parameter tweak; it is a replacement/augmentation of the contour-to-path stage.

### Sources and exact notes
- https://github.com/vladamakaric/rasterToVector
  - Bachelor thesis project, “Comparison of Algorithms for Bezier Curve Fitting.” README describes a full contour-to-SVG pipeline: polygonal pixel contour extraction, contour simplification via a Floyd-Warshall modification, PCA edge optimization, corner/cusp detection, then G1-continuous Bezier fitting between cusps.
  - Explicitly inspired by Potrace plus Philip J. Schneider’s “An Algorithm for Automatically Fitting Digitized Curves” from Graphics Gems. The author warns the implementation is not robust/efficient, but the staged design is valuable as a local reference implementation.
- https://github.com/jankovicsandras/imagetracerjs
  - Public-domain JS raster vectorizer. Useful because its documented stages are simple and inspectable: color quantization, layer separation, edge detection, path scan, interpolation, tracing, SVG rendering.
  - Process overview: https://github.com/jankovicsandras/imagetracerjs/blob/master/process_overview.md
  - The tracing stage splits interpolated paths into direction sequences, fits straight lines first, then quadratic splines, recursively splitting if error exceeds thresholds. Its own “Ideas for improvement” calls out cubic splines, better split points, adding points across sequence boundaries, Potrace idea integration, and centerline tracing.
- https://github.com/JohnForster/fitcurves
  - Go implementation of Philip J. Schneider’s Graphics Gems algorithm for fitting one or more cubic Bezier curves to digitized points. This is a compact candidate for a standalone boundary-smoothing module.
- https://giters.com/gavincangan/fitCurves
  - Python implementation of the same Schneider algorithm. Search result confirms it fits one or more cubic Bezier curves to a polyline. Likely faster to prototype than porting from Go.
- https://openaccess.thecvf.com/content/CVPR2024/papers/Chen_Towards_High-fidelity_Artistic_Image_Vectorization_via_Texture-Encapsulated_Shape_Parameterization_CVPR_2024_paper.pdf
  - CVPR 2024 result surfaced while searching curve fitting. It is more about high-fidelity artistic vectorization via texture-encapsulated shape parameterization than clean logo SVG, but it reinforces the trend: modern quality jumps come from changing the shape representation/parameterization, not just tracing pixels.

### Concrete local experiments
1. Build a “contour refit” module after segmentation/VTracer:
   - Extract each SVG path/polyline as point sequences.
   - Detect hard corners/cusps using angle + local curvature thresholds.
   - Fit each segment between cusps with Schneider cubic Bezier fitting at multiple tolerances.
   - Score by rasterized visual error against the original region mask plus path complexity penalty.
   - Output the lowest-complexity path under an error budget.
2. Compare three boundary fitters on the same masks:
   - VTracer original output.
   - ImageTracerJS-style line/quadratic recursive fitting.
   - Schneider cubic fitting between detected corners.
   Metrics: SVG path command count, node count, Hausdorff/chamfer distance to mask boundary, and rendered SSIM/LPIPS-lite if available locally.
3. Add primitive recognition before Bezier fitting:
   - For near-circular/elliptical arcs, fit circle/ellipse parameters with RANSAC or least squares and emit SVG arc commands.
   - For long straight runs, force line commands.
   - For repeated/symmetric shapes, canonicalize matching paths where possible.
   This should help logos/icons disproportionately, where Vectorizer.AI-like output often means “recognizes intended geometry,” not merely “smooth curves.”
4. Use rasterToVector as a design reference, not as production code:
   - Recreate the stages in Python/OpenCV: contour extraction -> polygon simplification -> PCA/least-squares line refinement -> cusp detection -> cubic fitting.
   - Keep the implementation modular so it can consume masks from SAM/superpixels/color clustering/LIVE rather than only binary input.

### Recommendation change
Add a dedicated “path refitting and primitive recovery” lane between segmentation/layer extraction and differentiable refinement. It is cheap, fully local, and likely to reduce the amateur look of traced SVGs by cutting node count while preserving hard corners and true arcs.


## 2026-05-19 iteration: topology-safe layer assembly, seam removal, and stroke/centerline separation

### Why this angle
The previous iteration focused on contour-to-curve quality after a mask exists. This pass looked one level earlier/later: how to assemble adjacent colored regions so the SVG does not develop white seams, overlaps, bad z-order, or double-outline strokes. Vectorizer.AI-like output is not only smooth paths; it also preserves topology and distinguishes filled regions from actual strokes/line art. This suggests an architectural lane: build a planar-region/layer graph and choose fill-outline vs centerline-stroke representation per component.

### Sources and exact notes
- https://github.com/chiggum/mindthegap
  - Open-source GSoC 2014 tracer specifically framed as: “Vectorize bitmaps without introducing gaps or overlaps between adjacent regions.” Search snippets show it supports PNG, builds with `make -f makefile`, and includes noisy-color handling via `-z`.
  - Useful algorithmic components called out in the indexed README: popping out boundaries between different colored regions, DFS search, connected-component labelling, dangerous-connections removal, dissolving regions, and Bezier curve fitting over digitized curves using Schneider’s Graphics Gems algorithm.
  - This is directly relevant to the common artifact where adjacent SVG shapes render hairline cracks due to antialiasing or independent contour fitting. Even if the old C/C++ code is not production-ready, the design target is exactly the “seam-free adjacent regions” problem.
- http://chiggum.github.io/mindthegap/
  - Project page mirrors the core claim: vectorizes bitmaps without gaps or overlaps between adjacent areas. Worth reading alongside the repo documentation before implementation.
- https://arxiv.org/abs/2408.15741 and https://arxiv.org/html/2408.15741v1
  - “Segmentation-guided Layer-wise Image Vectorization with Gradient Fills,” ECCV 2024. The abstract says it converts raster images into concise vector graphics with radial gradient fills. Search snippets identify two important mechanisms: gradient-aware segmentation that evaluates pixel-wise contribution to both geometric and gradient parameters, and a segmentation-guided loss / initialization.
  - Relevance: this paper points to a practical middle ground between flat color tracing and heavy neural SVG generation: use segmentation to initialize layers, then allow radial/linear gradients where solid fills would require many tiny regions. That can reduce path count for illustrations while staying SVG-native.
- https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/01546.pdf
  - Official ECCV PDF for the gradient-fill layer-wise paper. Add to paper review queue; no code found in search results during this pass.
- https://ma-xu.github.io/LIVE/
  - LIVE project page. Search result emphasizes maintaining image topology through layer-wise hierarchy and geometric primitive order. This supports treating z-order/layer graph as a first-class output, not a byproduct of tracing.
- https://github.com/autotrace/autotrace
  - Open-source bitmap-to-vector converter with both outline and centerline tracing, color reduction, and despeckling. Search results explicitly mention `--centerline` and SVG output.
- https://github.com/fablabnbg/inkscape-centerline-trace
  - Inkscape extension that wraps `autotrace -centerline` with optimal thresholding. README snippet notes Inkscape’s built-in trace bitmap only traces edges, yielding double lines for many use cases.
- https://stackoverflow.com/questions/68210415/how-to-get-straight-lines-svg-from-potrace
  - Practical community evidence: Potrace does not support centerline tracing; suggested workaround is AutoTrace centerline with options like `-corner-threshold`. This matters for sketches, handwriting, diagrams, thin logos, and engraving/plotter-like SVGs where double-outline filled shapes are semantically wrong.

### Concrete local experiments
1. **Planar adjacency graph / seam-free region assembly prototype**
   - Start from a quantized image or segmentation mask. Build connected components per color, then an adjacency graph over shared pixel boundaries.
   - Trace shared boundaries once, not independently per region. Reuse the same boundary curve in opposite directions for neighboring regions, or deliberately overlap by a controlled epsilon only at render time.
   - Compare against independent VTracer/ImageTracer paths by rasterizing at multiple scales and measuring hairline seam pixels after compositing on contrasting backgrounds.
   - CPU feasibility: high. Implement with OpenCV/scikit-image contours plus shapely if available, or pure mask-boundary extraction first.
2. **mindthegap inspection/build spike**
   - Clone and try a local build in a throwaway directory. Do not treat it as final output; inspect its region-processing code and docs for “dangerous connections,” “dissolving regions,” and boundary popping.
   - Run only on tiny PNG fixtures if it builds quickly. Extract algorithm ideas even if binary output is dated.
3. **Stroke-vs-fill classifier before tracing**
   - For each binary/colored component, compute skeleton length, average distance-transform radius, area-to-perimeter ratio, and width variance.
   - If component is long/thin with stable width, route to centerline tracing and emit SVG strokes with width/color instead of filled outline paths.
   - Test AutoTrace centerline as a baseline if lightweight package/install is available; otherwise prototype skeleton-to-polyline via `skimage.morphology.skeletonize` plus spline fitting.
4. **Gradient-fill compression lane**
   - For regions with smooth color variation, fit a solid fill vs linear gradient vs radial gradient and choose the simplest representation under color-error budget.
   - This can be a CPU-friendly approximation of the ECCV 2024 gradient-fill idea without implementing full differentiable optimization. Fit gradients by least squares over pixels inside a mask, then emit SVG `<linearGradient>` or `<radialGradient>`.

### Recommendation change
Add a “topology and representation selection” lane ahead of path refitting: decide whether each component should be a filled region, shared-boundary planar region, stroked centerline, or gradient-filled shape. This is likely to remove entire classes of artifacts that curve fitting alone cannot fix: cracks between adjacent colors, wrong z-order, and double outlines for line art.


## 2026-05-19 iteration: superpixel/region-merging simplification before SVG tracing

### Why this angle
The last two passes focused on shared-boundary topology and curve fitting after regions exist. This pass looked at how to create better regions in the first place. The emerging architectural jump is to treat vectorization as controlled image simplification: start oversegmented, then merge/smooth regions using explicit cost functions, instead of committing early to global color quantization. This is CPU-friendly and directly attacks noisy SVG outputs with too many tiny blobs.

### Sources and exact notes
- https://arxiv.org/html/2409.15940v1
  - “A Formalization of Image Vectorization by Region Merging” frames vectorization as image segmentation plus curve smoothing. The abstract explicitly says typical methods group colors first then approximate boundaries, and proposes alternating operations on the dual graph of regions and primal graph of boundary curves.
  - Important implementation detail: it formalizes region merging via gain functionals, including Beaulieu-Goldberg and Mumford-Shah-style criteria, then smooths the induced boundary network with shape-preserving affine scale space while preserving segmentation topology under a sufficient condition.
  - Why it matters locally: this gives us a non-neural, explainable CPU route to produce fewer, more meaningful regions before Bezier fitting. It also gives better knobs than “number of colors”: region count, scale, area, internal standard deviation, boundary smoothness, and termination condition.
- https://arxiv.org/html/2406.09794v1
  - “SuperSVG: Superpixel-based Scalable Vector Graphics Synthesis,” CVPR 2024. Abstract: decomposes raster images into superpixels so the model focuses on areas with similar colors/textures, then uses a two-stage self-training framework: coarse reconstruction of main structure and refinement for details.
  - The useful idea for our constraints is not the neural model itself; it is the decomposition strategy. Superpixels localize complexity and let a later stage decide how much detail each region deserves.
- https://github.com/sjtuplayer/SuperSVG
  - README says the practical pipeline is: coarse superpixel decoding (`decode_by_id_map`), global SLIC-based refinement (`global_slic_refine_once`), optional gradient-based fine-tuning (`fine_tune`), with `inference.py` as entry point.
  - Also confirms this repo is not a lightweight overnight run: Python 3.7 + PyTorch, diffvg build, checkpoints from Hugging Face, OpenCV pin, scikit-fmm, etc. Rank as research/reference unless Sid approves heavier installs.
- https://www.epfl.ch/labs/ivrl/research/slic-superpixels/
  - SLIC superpixels are described as simple, low-complexity clustering in combined color and image-plane space, producing compact, nearly uniform superpixels. This is a good local primitive: `skimage.segmentation.slic` can be used without model downloads.
- https://arxiv.org/html/2406.05404v2
  - “Layered Image Vectorization via Semantic Simplification,” CVPR 2025. It builds vectors progressively from macro structures to fine details, guided by a sequence of simplified images. The paper’s implementation uses SDS-style simplification and is likely GPU/model-heavy, but the macro-to-detail principle supports a local approximation: generate an image pyramid or sequence of region-merging states, then vectorize coarse-to-fine.

### Concrete local experiments
1. **Region-merging vectorization prototype, no neural dependencies**
   - Start with SLIC oversegmentation using `skimage.segmentation.slic` or OpenCV fallback.
   - Build region adjacency graph: nodes = superpixels, edges = shared boundaries.
   - For each adjacent pair, compute merge gain: color SSE reduction/increase, boundary length removed, area penalty, internal variance, and edge-strength penalty from Sobel/Canny along the boundary.
   - Agglomeratively merge lowest-cost pairs until an error/region-count budget is reached.
   - Trace only the final merged regions, then pass boundaries through the existing planned cusp-aware Bezier/primitive refit.
2. **Progressive LOD SVG generator**
   - Save intermediate merge states at e.g. 32, 64, 128, 256 regions.
   - Render each as SVG and score visual error vs complexity. This gives an automatic “quality slider” and mirrors the semantic-simplification papers without running SDS.
3. **Boundary-aware merge veto**
   - Prevent merging across strong image edges even if colors are close. Compute mean gradient magnitude along the shared border and veto above a threshold.
   - This should keep object boundaries crisp while removing texture/noise regions inside objects.
4. **SuperSVG repo inspection only**
   - Do not install/run now. Inspect `global_slic_refine_once`, `decode_by_id_map`, and output SVG format to borrow decomposition/refinement ideas. The dependency stack makes it unsuitable as the first local baseline.

### Recommendation change
Add a “superpixel region-merging simplifier” before topology-safe assembly. This is the most promising CPU-friendly replacement for blunt color quantization: it can create semantically cleaner, lower-count regions while preserving important edges, then feed the existing shared-boundary and Bezier-refitting lanes.


## 2026-05-19 iteration: scored candidate search and benchmark harness as the control plane

### Why this angle
Prior entries identified better generation lanes: superpixel merging, topology-safe assembly, centerline strokes, gradient fills, and primitive refitting. This pass looked at the missing control plane: how to choose among candidate SVGs and prevent regressions. Vectorizer.AI-like quality is partly algorithmic, but also operational: generate multiple representations, render them back, score visual fidelity plus structural editability, and pick the best output per image class. This is an architectural jump because it lets several local CPU-friendly modules compete instead of betting on one tracer.

### Sources and exact notes
- https://github.com/raphaelmansuy/edgesvg
  - Open-source Rust raster-to-SVG engine positioned for production automation. README says the pipeline performs raster analysis, mode selection, preprocessing, tracing, SVG optimization, rasterized verification, and candidate scoring.
  - The repo exposes CLI/Rust/Python/Node/WASM surfaces and has benchmark/golden-data commands. This is relevant less as a final vectorizer and more as a concrete example of a scored-search architecture around tracing.
  - Local repo inspection found `docs/algorithm.md` listing metrics: SSIM, perceptual SSIM, edge similarity/precision/recall/F1, foreground IoU, color similarity, Delta E, topology score, PSNR, MAE, file size, path count, primitive count, weighted path count, and gradient detection.
  - `src/pipeline.rs` confirms candidate generation is not one pass: it builds multiple trace candidates such as transparency handling, sparse monochrome masks, diagram candidates, transparent flat-graphic candidates, photo gradient candidates, and smooth illustration candidates, then computes metrics and chooses by a candidate score.
  - `src/metrics.rs` renders SVG back to raster with `resvg`, computes SSIM/local SSIM, gradient similarity, edge metrics, foreground IoU, topology component/hole score, Delta E-derived color similarity, and structural counts.
- https://raphaelmansuy.github.io/edgesvg/
  - Project page search snippet claims production raster-to-SVG vectorization scored with SSIM, edge similarity, IoU, and topology, across Python/Node/CLI/Rust/WASM.
- https://arxiv.org/html/2604.08809
  - “Structural Evaluation Metrics for SVG Generation via Leave-One-Out...” Search result says the paper extends SVG evaluation from image similarity to code structure, enabling element-level diagnosis and comparison of how visual concepts are represented, partitioned, and organized. Although newer and not necessarily raster-vectorizer-specific, it supports evaluating SVG structure, not just rendered pixel similarity.
- https://openaccess.thecvf.com/content/CVPR2025/papers/Rodriguez_StarVector_Generating_Scalable_Vector_Graphics_Code_from_Images_and_Text_CVPR_2025_paper.pdf
  - StarVector paper search result notes SVG-Bench across 10 datasets and image-to-SVG/text-to-SVG/diagram-generation tasks. Relevant as evidence that current SVG work uses benchmark suites, not only qualitative examples. Heavy model remains research/ranking only under Sid's constraints.
- https://arxiv.org/html/2506.03139v1
  - SVGenius benchmark for SVG understanding/editing/generation. Mostly VLM-oriented, but reinforces the need to test editability/structure separately from raster similarity.

### Concrete local experiments
1. **Build a local vectorization tournament harness**
   - Inputs: golden raster set of logos/icons/diagrams/illustrations.
   - Candidate generators: current VTracer, ImageTracerJS, Autotrace centerline for stroke-like components, SLIC-region prototype, gradient-fill prototype, and later primitive-refit variants.
   - Render each SVG back to PNG with `resvg`/`cairosvg` and score on identical dimensions. Pick winners by a weighted objective, not by a fixed pipeline.
   - CPU feasibility: high; dependency-light if using existing renderers or installing one small renderer.
2. **Adopt a multi-axis scorecard before more algorithm work**
   - Visual: SSIM, local SSIM p10/min, PSNR/MAE.
   - Edge/topology: edge F1, foreground IoU, connected-component count difference, hole count difference, seam-pixel count on contrasting backgrounds.
   - Color: mean Delta E or Lab distance, palette drift.
   - Structure/editability: path count, node/command count, primitive count, weighted complexity, file size, number of colors/gradients, duplicate/near-duplicate paths.
   - Runtime: wall time and peak memory.
3. **Use scorecard to tune architecture, not just parameters**
   - Run ablations: with/without superpixel merging, with/without shared boundaries, with/without centerline routing, with/without primitive refit.
   - Require each new lane to improve either fidelity at equal complexity or complexity at equal fidelity on at least one asset class.
4. **Borrow EdgeSVG ideas selectively rather than adopting it wholesale**
   - Inspect and possibly reuse its metric definitions/golden-data organization.
   - Do not assume its vectorizer itself is the breakthrough; local inspection suggests it still wraps conventional tracing candidates plus preprocessing/scoring. The durable value is the orchestration and regression harness.
5. **Create failure buckets from metrics**
   - Low edge F1: boundary/curve/refit problem.
   - Low topology score/foreground IoU: segmentation/shared-boundary problem.
   - High path count with good SSIM: simplification/primitive recovery opportunity.
   - Good global SSIM but poor local SSIM p10: localized collapse; send to candidate-specific triage.

### Recommendation change
Add a scored candidate-search and benchmark layer above all vectorization lanes. This should become the first implementation scaffold because it lets Sid compare architectural jumps objectively and safely: every future experiment plugs in as a candidate generator or postprocessor, then earns its place by metrics plus qualitative review.


## 2026-05-19 iteration: layer peeling / raster-layer decomposition as a front-end

### Why this angle
Prior passes covered region simplification, topology, curve quality, representation choice, and scoring. This pass looked at a more semantic front-end: decomposing a raster design into editable layers before vectorizing each layer. The useful insight is not to adopt a paid API or huge model stack; it is the "peel top objects, reconstruct background, then vectorize deltas/layers" architecture. This can turn one tangled global trace into several simpler local traces with cleaner z-order and object grouping.

### Sources and exact notes
- https://github.com/kingnobro/LayerPeeler
  - SIGGRAPH Asia 2025 code for “LayerPeeler: Autoregressive Peeling for Layer-wise Image Vectorization.” README says it uses a VLM to identify topmost visual elements, builds a hierarchical layer graph, then uses a fine-tuned image diffusion model to remove specified elements and generate clean backgrounds.
  - Local repo inspection: setup pins CUDA PyTorch (`torch==2.5.1` cu124), needs LoRA/base model merging, and inference depends on Gemini 2.5 Pro or a Gemini-compatible API. This violates the no-paid-API/no-heavy-overnight constraints as a runnable method.
  - Important practical detail from `inference/vectorize.py`: after generating consecutive layer PNGs, it computes absolute image differences, thresholds them, applies morphological close/open cleanup, saves transparent PNGs for each removed layer, vectorizes those per-layer PNGs, then merges SVGs in reverse order so earlier/top layers draw last.
  - README explicitly says their vectorization step uses Recraft API because it was more accurate/stable, and requires a paid API key. So LayerPeeler is a research reference, not a core local solution.
- https://layerpeeler.github.io/
  - Project page for the same method. Use for visual examples and layer-graph intuition, not as an implementation dependency.
- https://arxiv.org/abs/2505.23740 and https://arxiv.org/html/2505.23740v1
  - Paper entry for LayerPeeler. The architectural signal is autoregressive layer peeling and progressive simplification: produce intermediate backgrounds and isolated foreground layers, then vectorize simpler components.
- https://github.com/CyberAgentAILab/LayerD
  - ICCV 2025 “LayerD: Decomposing Raster Graphic Designs into Layers.” README positions it as extracting editable layers from raster graphic design images, with SVG/PSD export and element classification.
  - Local repo inspection found a more directly reusable two-stage loop in `src/layerd/models/layerd.py`: BiRefNet matting extracts the top foreground alpha, LaMa inpainting reconstructs the background, optional unblending estimates foreground color, then the loop repeats up to `max_iterations`.
  - README claims CPU use is supported in the quick start (`LayerDPipeline(device="cpu")`) and low-level API (`LayerD(...).to("cpu")`), but it still depends on model weights (`cyberagent/layerd-birefnet`) and inpainting. Do not install/run overnight unless Sid approves model downloads and CPU runtime testing.
  - `src/layerd/export/svg.py` currently exports raster layers as embedded/external PNG `<image>` elements with metadata, not fully vector paths. Therefore its value for us is decomposition/masks/object grouping, not final SVG geometry.
- https://arxiv.org/abs/2509.25134
  - LayerD paper entry. Useful as a design-layer decomposition reference and possible benchmark source for graphic-design raster layers.
- https://cyberagentailab.github.io/LayerD/
  - Project page for LayerD. Use to understand expected layer outputs and compare with our local object/layer decomposition attempts.
- https://arxiv.org/html/2604.10940v1
  - “Amodal Image Vectorization via Semantic Layer Peeling” search result. The title indicates a related next frontier: recover semantically complete objects behind occluders, not only visible masks. This is likely too new/heavy, but it reinforces that layer order and occlusion reasoning are central to editable vectorization.
- https://openreview.net/forum?id=4lEZLpXKkq
  - LayerSVG / semantic editable layer-wise SVG synthesis search result. Again likely model-heavy, but supports the same thesis: editability comes from semantic layer organization, not just a good contour tracer.

### Concrete local experiments
1. **CPU-friendly pseudo-peeling without neural inpainting**
   - For flat logos/icons/designs, detect top-layer candidates using connected components, saliency heuristics, enclosed/overlapping bounding boxes, alpha/transparency if present, and contrast against local background.
   - Remove one candidate at a time and fill its region with a simple local model: nearest boundary color, Telea/Navier-Stokes OpenCV inpaint, or planar/gradient fit. This is much lighter than diffusion/LaMa.
   - Difference original vs reconstructed background to isolate the peeled layer, then feed that single transparent layer to the existing candidate vectorizers.
2. **LayerPeeler-style delta vectorization adapter**
   - Implement the non-API portion from `inference/vectorize.py`: pairwise image diff, threshold, morphological close/open cleanup, transparent PNG extraction, per-layer vectorization, and reverse-order SVG merge.
   - Replace Recraft with local candidates: VTracer/ImageTracerJS for filled regions, centerline route for thin layers, gradient-fill compression for soft layers.
   - Score each layer and the merged SVG in the tournament harness.
3. **Use LayerD as a future gated baseline, not an overnight install**
   - If approved later, test `LayerDPipeline(device="cpu", matting_process_size=(512,512), max_iterations=3)` on 3 small graphic-design assets only.
   - Accept it only if CPU runtime and model size are reasonable, and only use its RGBA layers/masks as input to local vectorization. Do not accept embedded PNG SVGs as the final answer.
4. **Amodal/occlusion-aware evaluation fixtures**
   - Add a few logos/illustrations with overlapping shapes where normal tracing loses the hidden geometry or produces fragmented visible masks.
   - Metric: can the output represent a complete underlying circle/rectangle/object behind an occluder, or only the visible crescent/fragments? This is qualitative at first, then structural if primitive recovery is added.

### Recommendation change
Add “layer decomposition / peeling front-end” as a medium-priority research lane. Do not run LayerPeeler locally because it depends on paid VLM/vectorizer APIs and heavy diffusion. Do not treat LayerD’s SVG export as final because it embeds PNG layers. The useful local path is to borrow the peeling abstraction: isolate simpler object layers, vectorize each with local methods, preserve z-order, then let the benchmark harness decide when this beats region-merging/tracing.


## 2026-05-19 iteration: watertight planar graph extraction and SVG normalization/cleanup

### Why this angle
Previous passes already covered shared boundaries in general, region merging, curve fitting, and layer peeling. This pass narrowed in on a practical engineering bridge between research ideas and a usable local system: represent the vector result as an explicit planar boundary graph before emitting SVG, then run an evidence-based cleanup/canonicalization pass. The architectural jump is to stop treating SVG as the primary intermediate. Instead, use a BRep/half-edge-like graph where shared edges, junctions, holes, and labels are first-class; only at the end serialize to SVG paths, then apply safe optimizers. This matters for diagrams, maps, floorplans, icon sets, and flat logos where editability and watertight topology are more important than photorealism.

### Sources and exact notes
- https://github.com/mzucker/maptrace
  - MIT Python tool whose README describes the target exactly: “Produce watertight polygonal vector maps by tracing raster images.” Dependencies are only Python, Pillow, NumPy, SciPy, and scikit-image, making it CPU/local-friendly for small fixtures.
  - README warns not to use it on multi-megapixel images because Python loops are slow, so this is not a drop-in production vectorizer. But it is a compact reference for planar graph extraction from labeled raster regions.
  - Local repo inspection of `maptrace.py` found `BoundaryRepresentation` with `node_list`, `node_edges`, `edge_list`, `edge_infolist`, `edge_lookup`, and `label_lookup`. That is precisely the intermediate we need before SVG emission.
  - Important implementation detail: `follow_contour` walks label boundaries and records the opposing label on each boundary sample; `split_contour` divides a contour into edge segments by neighboring label; `add_edges` stores each boundary once using `(label0,label1,node0,node1)` identity and reuses it in opposite orientation for adjacent regions. This is stronger than independent per-color contour tracing.
  - It also has `merge_nodes(tol)` to snap nearby junctions and a Douglas-Peucker-like `simplify(edge)` with `--edge-tol`; these are direct CPU-friendly experiments for seam-safe simplification.
- https://mzucker.github.io/2018/05/14/maptrace.html
  - Project article surfaced by search as “Watertight vector maps from raster images.” The relevant claim is not map-specific; it shows a raster-to-SVG workflow where the output is a watertight polygonal map, useful for any flat-color labeled design.
- https://github.com/neplextech/vectorizer
  - Fast Node.js wrapper/library around VTracer/visioncortex. README states it converts raster images to SVG using VTracer with O(n) complexity and exposes CLI/API options including `Hierarchical.Stacked`, `Hierarchical.Cutout`, and `PathSimplifyMode.Spline`.
  - Local inspection of `src/converter.rs` confirms it builds visioncortex color clusters, reverses cluster order for SVG output, and has two hierarchy modes: `Stacked` and `Cutout`. It also special-cases small circular clusters with `approximate_circle_with_spline`.
  - This is useful as a lightweight baseline/candidate generator in the harness, not an architectural breakthrough by itself. Its API is convenient for Node-side batch runs and for comparing stacked vs cutout outputs under identical scoring.
- https://github.com/scour-project/scour
  - Python SVG optimizer/cleaner. README states the goal is an SVG that renders identically at a fraction of the size by removing redundant information, with mostly lossless options and optional more aggressive cleanup.
  - It is not a vectorizer and will not fix bad topology or bad curves. Its role should be the final normalization stage in the tournament harness so file-size/path-format differences do not obscure algorithmic comparisons.
- https://github.com/svg/svgo
  - Widely used Node.js SVG optimizer. Source note from search/repo knowledge: relevant as a second cleanup baseline to compare against Scour, especially for path-data precision, ID/style cleanup, and minification. Use only after render-back verification, because aggressive plugins can change appearance.

### Concrete local experiments
1. **Planar BRep prototype from label images**
   - Input: quantized image, SLIC/merged-region label map, or hand-made flat-color fixture.
   - Implement/port the maptrace core ideas: boundary following with opposing-label capture, split contour by neighboring label, create unique shared edges keyed by `(min_label,max_label,endpoints)`, and store each region as ordered edge references.
   - Emit SVG by walking edge references for each region. Verify that adjacent regions share exactly the same geometry in opposite directions.
   - CPU feasibility: high for small/medium assets; avoid megapixel inputs initially.
2. **Junction snapping and shared-edge simplification**
   - Run node snapping before simplification, then simplify each shared edge once, not per region.
   - Score seam pixels on black/white/transparent checker backgrounds after rendering. This should directly test whether graph-level simplification prevents cracks that independent contour simplification creates.
3. **Maptrace as a baseline on flat diagrams/maps/icons**
   - Run maptrace only on tiny fixtures and generated label maps, not photos.
   - Compare against VTracer/Neplex stacked and cutout modes using the tournament harness: foreground IoU, topology component/hole delta, seam count, path count, and node count.
4. **Final SVG normalization stage**
   - Add Scour and optionally SVGO as postprocessors for every candidate SVG.
   - Accept cleanup only if render-back metrics remain within a strict tolerance and topology/path counts do not get worse.
   - Track raw vs cleaned SVG size, path precision, path command count, and visual delta.
5. **Use Neplex/vectorizer as a cheap VTracer access layer**
   - Add it as a candidate generator if Node package install is lightweight on this machine.
   - Run both `Hierarchical.Stacked` and `Hierarchical.Cutout`; route wins by asset class rather than assuming one hierarchy is globally better.

### Recommendation change
Add a “planar BRep intermediate + SVG normalization” lane just below the benchmark harness and topology-safe pipeline. This is the implementation form that can unify several prior ideas: superpixel labels feed the graph, shared-boundary topology is enforced inside the graph, curve/primitive fitting operates per shared edge, and Scour/SVGO cleanup happens only after render-back verification. It is local, CPU-friendly, and directly improves editability for flat graphics without depending on paid APIs or heavy models.


## 2026-05-20 iteration: text-aware vectorization and font reconstruction for logos/wordmarks

### Why this angle
Most earlier lanes treat every raster component as geometry. That is wrong for a large class of logos, badges, diagrams, UI screenshots, labels, and wordmarks: text should often become SVG `<text>` or font-derived paths, not thousands of traced outline nodes. This pass researched a semantic representation jump: detect text regions, recognize the string, infer or approximate the font, then reconstruct clean typography locally and reserve normal tracing for non-text artwork.

### Sources and exact notes
- https://github.com/mixfont/lens
  - Open-weight font recognition repo released 2026-03-16. README says Lens recognizes the closest matching open-source font for the largest word in an image, supports most Google Fonts plus other open-source fonts, and covers over 1000 font families / 5000 variants.
  - Local repo inspection confirmed it bundles `model/font_classifier.pt` and local inference code: `run_inference.py`, `lens_inference.py`, `ocr_word_detection.py`, and `font_metadata_mapper.py`.
  - Pipeline detail from README: download image -> run OCR to find largest word -> crop/preprocess word -> classify with ResNet18 model -> return JSON with `word`, `word_box`, and font match candidates including name, score, style, weight, and font URL.
  - Dependency note from `requirements.txt`: only Pillow, pytesseract, torch, torchvision, plus system Tesseract. It is CPU-feasible in principle, but Torch install/model inference is heavier than pure OpenCV, so treat as optional/gated for overnight runs. License is personal/academic/non-commercial only, so do not bake into commercial core without checking licensing.
- https://tesseractocr.org/ and https://github.com/tesseract-ocr/tesseract
  - Tesseract is a free/open-source offline OCR engine. Good candidate for the first CPU-local text detector/recognizer, especially for clean logo/diagram text. It can provide text strings and bounding boxes via `pytesseract.image_to_data` without paid APIs.
- https://github.com/PaddlePaddle/PaddleOCR
  - Search result positions PaddleOCR as a powerful open-source OCR toolkit for images/PDFs. Likely more accurate than Tesseract on scene text, but dependency stack is heavier. Rank as a possible future benchmark, not first overnight install.
- https://arxiv.org/abs/1507.03196
  - DeepFont: “Identify Your Font from An Image.” The abstract frames visual font recognition as a designer need and reports >80% top-5 accuracy on its collected dataset, plus font similarity for suggestions. This validates font recognition as a real subproblem rather than a convenience hack.
- https://arxiv.org/html/2312.11556v4
  - StarVector paper/version surfaced again because it explicitly evaluates image-to-SVG and text-to-SVG/SVG-font-like cases. The relevant signal for our local stack: semantic SVG generation research treats text/code structure separately from curve tracing, reinforcing that text should be represented semantically when possible.
- https://danmarshall.github.io/google-font-to-svg-path/
  - Browser tool for converting Google Font text to SVG paths. Useful as evidence of a simple reconstruction strategy: once OCR text and font candidate are known, render text through a real font engine and either keep `<text>` with font metadata or convert glyphs to paths for portability.

### Concrete local experiments
1. **Text-region router before normal tracing**
   - Run Tesseract OCR on input at original and upscaled resolutions.
   - Extract word/line boxes, confidence, recognized string, orientation, and approximate baseline.
   - Mask text boxes out of the raster before region-merging/vector tracing so letters do not pollute color segmentation.
   - Route non-text areas through the existing harness candidates.
2. **Typography reconstruction candidate**
   - For high-confidence OCR boxes, create an SVG candidate using `<text>` with estimated font size, fill color sampled from the text mask, letter spacing if needed, and transform for rotation/skew.
   - Render back and score against the original crop. If font is unknown, test a small local font shortlist first: system sans/serif/mono plus common installed Google-font-like alternatives.
   - Optional gated upgrade: run Lens on the crop to propose open-source font family/weight/style, then download/use that font only if licensing and runtime are acceptable.
3. **Font-to-path fallback for portability**
   - Use a local font renderer/converter such as fonttools/freetype/pango/cairo path extraction to convert reconstructed text to SVG paths only after layout is chosen.
   - This yields clean glyph outlines with far fewer, more intentional curves than tracing antialiased text pixels.
4. **Decision rule: text vs traced shape**
   - Accept semantic text reconstruction only when render-back crop metrics beat traced text at lower complexity or similar fidelity.
   - Fallback to path tracing for decorative custom lettering, severely distorted text, very low OCR confidence, or logos where the wordmark is intentionally hand-drawn and no font match scores well.
5. **Golden fixtures to add**
   - Wordmark logo, badge with curved/rotated text, icon with a short label, diagram labels, UI screenshot text, and a custom lettering logo.
   - Metrics: OCR correctness, crop SSIM/edge F1, path/node count reduction, editability score, and whether text remains selectable/editable where allowed.

### Recommendation change
Add a “text-aware semantic reconstruction” lane. It should sit before segmentation/tracing in the pipeline and feed the tournament harness as another candidate generator. This is a high-leverage architectural jump for logos and diagrams because clean font reconstruction can outperform any contour tracer on text-heavy assets, while still staying local/no-paid-API with Tesseract and system fonts as the first baseline.


## 2026-05-20 iteration: junction/keypoint-driven vectorization for line drawings, diagrams, and technical marks

### Why this angle
The earlier stroke/centerline lane identified that outline tracing is wrong for line art, but it did not solve the hard part: junction ambiguity. Skeletonization and AutoTrace centerline can produce broken spurs, wrong T/Y/X junctions, and poor graph topology. This pass looked at research that treats line drawings as a graph of keypoints, junctions, endpoints, widths, and curve segments. The architectural jump is to reconstruct a stroke graph first, then emit strokes/paths, rather than tracing contours or skeleton pixels directly.

### Sources and exact notes
- https://www.cse.cuhk.edu.hk/~ttwong/papers/linevector/linevector.html
  - Project page for “End-to-End Line Drawing Vectorization,” AAAI 2022. The page states the method directly generates vectorized stroke primitives from raster line drawing in one step. This is exactly the representation gap for sketches/diagrams: output strokes/primitives, not filled outlines.
- https://ttwong12.github.io/papers/linevector/linevector.pdf
  - Paper search snippet says it generates vectorized stroke primitives from raster line drawing in a topology-aware manner, using a CNN to identify junctions and reconstruct pixel-level topology before splitting line drawings into individual curves. The model itself is not an overnight CPU candidate, but the decomposition is useful: detect junctions/endpoints first, then trace curve segments between them.
- https://californiachen.github.io/files/2018TVC/paper.pdf
  - “An improved topology extraction approach for vectorization of line drawings.” Search result highlights endpoint and junction extraction, topology optimization by removing unexpected open curves, then final bitmap-to-vector conversion. Relevant because it suggests a local non-neural cleanup stage after skeletonization: validate graph topology and prune/repair implausible branches before curve fitting.
- https://chuhan89.com/publication/guo-2019-deep/guo-2019-deep.pdf
  - “Deep Line Drawing Vectorization via Line Subdivision and Topology Reconstruction,” PG/CGF 2019. Search result says ambiguity at junctions is the core challenge, and the method uses two phases: line subdivision and topology reconstruction. This reinforces that junction handling should be a separate module, not a side effect of thinning.
- https://diglib.eg.org/items/447958d5-c239-4214-b341-1cf1ad5b6994
  - Digital library entry for the same 2019 paper. The indexed abstract says existing methods either suffer low accuracy or cannot deal with high-resolution line drawings, and the proposed method addresses line subdivision plus topology reconstruction.
- https://github.com/ivanpuhachov/line-drawing-vectorization-polyvector-flow
  - Code for “Keypoint-Driven Line Drawing Vectorization via PolyVector Flow,” SIGGRAPH Asia 2021. Search result says the repo contains C++ vectorization algorithm code, Matlab debugging code for polyvector flow, and Python keypoint inference.
  - Local repo inspection found this is not a lightweight runnable dependency: `CMakeLists.txt` requires Qt5, OpenCV, Eigen, Boost, PAAL, and Gurobi at `/opt/gurobi911/linux64/`. So it is a research/code-reading reference, not an install candidate under Sid’s no-heavy/no-paid constraints.
  - Useful implementation clues from filenames: `findSingularities`, `greedyTrace`, `TopologyOptimizer`, `WidthSolver`, `SplitEmUp`, `chopFakeEnds`, `intersections`, and SVG output code. These map cleanly to a local graph-reconstruction spike: keypoint/singularity detection, graph tracing, topology repair, width estimation, and final SVG stroke emission.
- https://github.com/ivanpuhachov/line-drawing-vectorization-polyvector-flow-dataset
  - Dataset generation repo for the PolyVector Flow work, based on vector drawings / Quick, Draw-style data according to search snippet. Useful for future fixtures if we want synthetic raster/vector pairs without manual labeling.
- https://arxiv.org/pdf/2003.05471
  - “Deep Vectorization of Technical Drawings.” Search result frames technical line drawings such as floor plans, architecture drawings, and 2D CAD images as a separate vectorization problem. Relevant as evidence that diagrams/floorplans should be routed to graph/primitive reconstruction, not general illustration tracing.
- https://art-programmer.github.io/floorplan-transformation.html
  - Floorplan transformation page. Search snippet says the neural architecture predicts junctions representing wall corners/door endpoints, then uses integer programming to aggregate them into simple primitives such as wall lines. Not a logo vectorizer, but the pattern is reusable locally: detect candidate junctions/segments, then solve a graph/primitive selection problem under constraints.
- https://news.ycombinator.com/item?id=46726269
  - Community evidence from HN search snippet: users complain that many “AI” vectorizers are just VTracer/Potrace and “don’t give nice control points.” This supports prioritizing graph/primitive control point quality and editability rather than only rendered similarity.

### Concrete local experiments
1. **Line-art graph router before fill tracing**
   - Detect likely line-art/diagram assets or components using foreground sparsity, distance-transform width statistics, skeleton length/area ratio, and limited fill area.
   - Route these components to stroke-graph reconstruction instead of filled-region tracing.
   - Keep normal segmentation/vector tracing for filled logos and illustrations.
2. **CPU skeleton-to-graph baseline with topology repair**
   - Binarize/adaptively threshold the component, skeletonize with `skimage.morphology.skeletonize` or OpenCV thinning if available.
   - Extract graph nodes: endpoints, branchpoints, high-curvature points, and crossings from skeleton pixel neighborhoods.
   - Trace edges between nodes; prune tiny spurs; merge nodes within a tolerance; split or classify X/T/Y junctions by local tangent directions.
   - Fit each edge with line/quadratic/cubic curves and emit SVG `<path>` strokes with estimated width from distance transform.
3. **Junction-aware candidate scoring**
   - Add line-art metrics to the tournament harness: endpoint count delta, branchpoint count delta, graph connectivity delta, spur count, stroke-width error, and number of editable stroke segments.
   - Compare against AutoTrace centerline, VTracer outline paths, and the local skeleton graph candidate.
4. **Primitive reconstruction for technical diagrams/floorplans**
   - After graph extraction, identify long straight wall/diagram segments with Hough/RANSAC line fitting and snap near-horizontal/vertical/parallel/perpendicular relationships when the image class supports it.
   - For circuit/floorplan/diagram-like fixtures, prefer line primitives and polylines over freeform Beziers.
5. **PolyVector Flow code-reading spike only**
   - Do not build the repo overnight because of Gurobi/Qt/Boost/PAAL requirements.
   - Inspect `TopologyOptimizer`, `WidthSolver`, `findSingularities`, and `greedyTrace` for algorithmic ideas that can be reimplemented with NumPy/OpenCV/skimage.

### Recommendation change
Split the previous generic centerline lane into two levels: a cheap AutoTrace/skeleton centerline baseline, and a higher-value “junction-aware stroke graph reconstruction” lane. This is especially important for line art, floorplans, diagrams, handwriting-like marks, and thin logos where the desired SVG is an editable stroke graph. Keep neural/keypoint papers as architectural references, but implement the first local version with CPU skeletonization, graph cleanup, width estimation, and render-back scoring.
