# Open Vectorization Research

A public research handoff on why open-source raster-to-SVG vectorization still feels behind commercial tools like Vectorizer.AI, and what directions seem worth exploring next.

This repo is not a finished vectorizer. It is a research map, set of hypotheses, and implementation direction for future contributors.

## Short conclusion

The best path is probably **not** another raw Potrace/VTracer parameter tweak.

The promising direction is a hybrid pipeline:

1. build a benchmark/tournament harness,
2. generate multiple candidate SVGs per image,
3. render candidates back to raster,
4. score fidelity, seams, topology, path count, file size, and editability,
5. choose or improve methods by asset type.

Architectural lanes worth exploring:

- segmentation-first vectorization,
- SLIC/superpixel region merging,
- topology-safe shared-boundary SVG assembly,
- text-aware reconstruction instead of tracing wordmarks,
- line-art centerline/stroke reconstruction,
- curve and primitive refitting,
- SVG gradient compression,
- layer peeling/decomposition,
- verified SVG cleanup with render-back checks.

## Why this exists

Open-source tools are useful, but many outputs still show:

- jagged or overfit curves,
- thousands of tiny noisy paths,
- white seams between adjacent color regions,
- broken transparency handling,
- text traced as ugly outlines,
- line art converted into double outlines,
- poor editability despite visually acceptable renderings.

Commercial tools appear better because they likely combine segmentation, semantic simplification, topology handling, curve fitting, primitive recognition, and verification. This repo documents research directions for reproducing parts of that locally and openly.

## Constraints assumed

- CPU-friendly preferred.
- No paid APIs as the core solution.
- No GPU-heavy model dependency as the default path.
- No manual Illustrator/Figma cleanup as the main answer.
- Prefer reproducible, open, local methods.

## Repo structure

- `research/morning_brief.md` - ranked synthesis and recommended next experiment.
- `research/research_log.md` - detailed iterative research notes with sources.
- `research/experiment_backlog.md` - candidate implementation backlog.
- `research/resource_constraints.md` - constraints used during research.
- `docs/implementation_directions.md` - practical roadmap for future contributors.

## Recommended next step

Build a small CPU-only benchmark harness before implementing another one-off vectorizer:

- golden input set: logos, icons, line art, flat illustrations, gradients, transparent assets;
- baseline candidates: VTracer, ImageTracerJS, Potrace/AutoTrace where appropriate;
- candidate lanes: SLIC region merging, shared-boundary topology, text router, line-art router, curve/primitive refit;
- render-back verification: compare SVG render to source;
- report winners by asset type.

The harness is not bureaucracy. It is the ruler that prevents subjective drift.

## Status

Archived research handoff. Contributions welcome if someone wants to continue.
