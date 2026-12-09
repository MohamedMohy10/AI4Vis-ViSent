# Phase II: White-Box Interpretability Analysis (Human-Only Pair)

**Human-Only Pair (Phase II):**
- Turgay Teymurov (`k12525931`)
- Sahil Sahil (`k12541594`)

## Overview
This directory contains the Phase II white-box investigation of `distilbert/distilbert-base-uncased-finetuned-sst-2-english` on the full SST-2 validation split (N = 872), conducted without Generative AI assistance. Building on Phase I behavioral findings, we analyze how negation and contrastive markers affect internal representations and decision mechanisms.

## Methods & Key Findings
1. **Layer-Wise 10-NN Representation Purity (Layers 0–6):** Computed cosine neighborhood purity of `[CLS]` embeddings across all layers. While correct predictions reach 0.90–0.97 purity in Layers 5–6, misclassified negation/contrast sentences collapse to 0.25–0.38 purity in the final layers, shifting into the opposite sentiment cluster.
2. **Marker Token Occlusion:** Removed negation and contrast markers (`not`, `n't`, `but`, etc.) from marker-containing sentences (N = 272) to measure probability shift (`|ΔP|`). Occlusion flipped 12/38 (31.6%) marker-containing errors back to their true label (`Both` median `|ΔP|` = 0.7135), whereas `Negation only` errors showed minimal shift (median `|ΔP|` = 0.0625), indicating reliance on lexical shortcuts.
3. **Individual Layer-6 Attention Head Analysis:** Inspecting separate heads rather than head averages revealed that `Head 5` (0.115 vs. 0.060), `Head 0` (0.105 vs. 0.062), `Head 3` (0.089 vs. 0.046), and `Head 8` (0.118 vs. 0.076) allocate nearly twice as much `[CLS]` attention to negation/contrast markers in correct predictions compared to errors.

## Files
- `No-AI_phase2.ipynb` — Complete Phase II analysis notebook.
- `results_phase2/` — Exported summary CSV tables and high-resolution figures (`layerwise_knn_purity.png`, `token_occlusion_shift.png`, `layer6_per_head_attention.png`).
