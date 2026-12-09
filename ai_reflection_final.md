# GenAI Usage Reflection Report (Phase I & Phase II)

## Pair Assignments by Phase
- **Phase I AI-Aided Pair:** Sahil Sahil (`k12541594`), Turgay Teymurov (`k12525931`)
- **Phase I Human-Only Pair:** Mohamed Mohyeldin Ibrahim (`k12453151`), Benjamin Kattnig (`k11735642`)
- **Phase II AI-Aided Pair:** Mohamed Mohyeldin Ibrahim (`k12453151`), Benjamin Kattnig (`k11735642`)
- **Phase II Human-Only Pair:** Turgay Teymurov (`k12525931`), Sahil Sahil (`k12541594`)

---

## 1. Phase I Comparison: Prototyping Speed vs. Statistical & Parsing Rigor
- **GenAI Acceleration & Failure Patterns:** In Phase I, GenAI enabled rapid pipeline setup and synthetic edge-case brainstorming, uncovering that DistilBERT fails with high confidence (91%–98%). However, relying on GenAI introduced two concrete flaws: (1) the analysis stopped prematurely at a single grouped bar chart over a 500-example subset, and (2) AI-generated whitespace splitting (`text.lower().split()`) missed markers attached to punctuation (e.g., `"bad,"` or `"good."`).
- **Human-Only Advantage:** Without GenAI, Mohamed and Benjamin analyzed all 872 SST-2 validation examples using word-boundary regexes and Fisher's exact tests with Bonferroni correction, proving statistically that `Negation only` sentences suffer a 14.40% error rate vs. 6.67% for `Neither` (adjusted p = 0.0187).

## 2. Phase II Comparison: Multi-Method Breadth vs. Targeted Hypothesis Resolution
- **AI-Aided Pair (`AI_phase2`):** Using GenAI allowed Mohamed and Benjamin to combine three white-box methods—Integrated Gradients, 6-layer averaged attention distributions, and `[CLS]` PCA/cosine silhouette analysis with balanced subsampling. They found negative silhouette scores for linguistic categories across all layers, with weak correctness separation emerging only in Layers 5 and 6 (0.0846 and 0.0746).
- **Verification Overhead in `AI_phase2`:** GenAI outputs required careful methodological critique: Integrated Gradients exhibited numerical approximation drift (max convergence delta ≈ 0.132), averaging all 12 attention heads obscured head-level specialization, and marker windows relied on token position rather than syntactic clause boundaries.
- **Human-Only Pair (`No-AI_phase2`):** Working without GenAI, Turgay and Sahil directly resolved two of `AI_phase2`'s limitations across all 872 examples:
  1. **Layer-Wise 10-NN Purity:** Rather than global PCA, 10-NN cosine purity in 768D showed that while correct predictions jump to 0.90–0.97 purity in Layers 5–6, misclassified negation/contrast sentences collapse to 0.25–0.38 purity in the exact same layers—crossing into the opposite sentiment neighborhood.
  2. **Per-Head Attention & Token Occlusion:** Inspecting individual Layer-6 heads revealed that `Head 5` (0.115 vs. 0.060), `Head 0` (0.105 vs. 0.062), `Head 3` (0.089 vs. 0.046), and `Head 8` (0.118 vs. 0.076) allocate nearly twice as much attention to negation/contrast markers in correct predictions—a pattern masked when averaging all 12 heads. Furthermore, marker occlusion flipped 12/38 (31.6%) marker-containing errors back to the true label (`Both` median `|ΔP|` = 0.7135), whereas `Negation only` errors showed minimal median shift (0.0625), confirming lexical shortcutting.

## 3. Emerging Best Practices for AI4Vis
1. **Never Delegate Data Hygiene to LLMs:** Regex word boundaries, full-dataset coverage, and significance tests must be human-verified before plotting.
2. **Use GenAI for Methodological Triangulation, Not Single Charts:** GenAI adds the most value when contrasting complementary interpretability methods rather than generating boilerplate plots.
3. **Audit Aggregation & Baseline Assumptions:** AI-generated interpretability pipelines often default to head averaging or uncalibrated baselines that hide specialized internal mechanisms.
