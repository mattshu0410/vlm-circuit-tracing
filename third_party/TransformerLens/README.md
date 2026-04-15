# TransformerLens (VLM fork)

Fork of [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) bundled with `vlm-circuit-tracing` (Yang et al., CVPR 2026 Findings). Adds `HookedVLTransformer` and Gemma-3 VLM support not present in upstream.

Installed locally via `uv pip install -e .` in the parent project. The `pyproject.toml` here is taken verbatim from upstream `v2.16.0` (MIT licensed) to make this directory installable as an editable package. Version is set to `0.0.0+vlm-fork`.
