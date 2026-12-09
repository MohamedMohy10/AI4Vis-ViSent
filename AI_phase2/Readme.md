# Phase II — Inside DistilBERT: How Does It Process Negation and Contrast?

**AI-Aided Pair:**
 - Student A : Mohamed Mohyeldin Ibrahim (k12453151)
 - Student B : Benjamin Kattnig (k11735642)

## Research question

Phase I investigated the sentiment classifier as a black box. It found that sentences containing negation markers without contrast markers had a higher observed error rate than sentences containing neither marker. Phase II opens the model to investigate how token attributions, attention patterns, and hidden representations relate to these behaviors.

We investigate three questions:

1. Which tokens contribute to the model's positive-versus-negative prediction margin, particularly in sentences containing negation and contrast?
2. How do attention patterns around these markers differ across layers and between correct and incorrect predictions?
3. Are sentences grouped by linguistic condition or prediction correctness organized into distinguishable regions of DistilBERT's hidden representation space?

## Dataset and model

We use the 872 examples from the SST-2 validation split, together with the Phase I prediction and linguistic-category annotations. No synthetic examples are introduced (except in an exploratory counterfactual sensitivity check that minimally strips negation or neutralizes contrast markers on existing validation sentences to test behavioral reliance).

The classifier is `distilbert/distilbert-base-uncased-finetuned-sst-2-english`. It has six transformer layers, twelve attention heads, and a hidden dimension of 768.

## Analysis overview

Three complementary techniques are used:

- **Integrated Gradients:** token contributions to the difference between the positive and negative logits (cross-checked via both Captum and a standalone pure-PyTorch implementation).
- **Attention analysis:** attention-weight distributions around negation and contrast markers across the six transformer layers (supplemented by layer-by-head Shannon entropy comparisons and side-by-side content-token views).
- **Hidden representations:** PCA visualizations and cosine silhouette scores for sentence-level CLS representations (including an interactive layer-switching explorer and true-sentiment manifold mapping, see interactive notebook).

Integrated Gradients and attention are examined on a balanced subset of 48 examples. Hidden representations are extracted for all 872 examples. The notebook compares the methods to understand both individual predictions and broader representation patterns.

# Discussion and conclusions

## Main findings

**Integrated Gradients.** Token attributions show that individual words and linguistic markers can contribute substantially to the positive-versus-negative logit margin. In the selected high-confidence error, the model predicted POSITIVE for a sentence labelled NEGATIVE. The attribution for `but` was strongly positive, as were several tokens in the following clause. Orienting marker attributions toward the ground-truth label across the 48-example subset confirmed that markers in misclassified sentences frequently exhibit near-zero or negative attribution toward the true class, indicating a failure to propagate negation scope or down-weight pre-contrast clauses. Counterfactual edits further showed that removing negation words causes large shifts in predicted sentiment, whereas replacing contrast markers (`but` → `and`) produces smaller, noisier changes. These values describe contributions relative to the selected baseline; they do not establish that the model explicitly understands the linguistic function of each marker.

**Attention.** Attention distributions varied across layers, linguistic groups, and prediction outcomes. However, the patterns were not consistent enough to support a simple claim that incorrect predictions receive less attention to negation or contrast markers. Comparing correct vs. incorrect predictions and computing layer-by-head (`6 × 12`) attention entropy showed that early layers focus locally on adjacent tokens, middle layers pool heavily onto `[SEP]`, and late-layer errors reflect altered head dispersion and clause-level binding rather than simply ignoring markers. Attention weights describe token-to-token weighting, not causal importance or a complete explanation of the model's reasoning.

**Hidden representations.** PCA showed substantial overlap between linguistic groups. Silhouette scores were negative for linguistic categories across all six layers. Coloring the late-layer PCA by true sentiment revealed that the pronounced curved manifold in Layers 5–6 (`PC1` rising to `78.3%` variance) encodes the primary NEGATIVE-to-POSITIVE decision axis, with misclassified examples clustering along the central transition bridge between the two poles. In the balanced robustness analysis, prediction correctness showed modest positive scores in Layers 5 and 6 (0.0846 and 0.0746), while the scores in Layers 1–4 were close to zero. This suggests a weak tendency for correct and incorrect examples to be more distinguishable in later representations, not clean separation.

## Connecting Phase I and Phase II

Phase I found a higher error rate for negation-only sentences than for sentences containing neither marker. Phase II did not find clear clusters corresponding to these linguistic categories in the hidden representations.

These findings are not contradictory. Phase I measured differences in observed error rates, while Phase II investigated token-level contributions, attention distributions, and geometric organization of representations. A linguistic condition can be associated with an increased error rate without forming a distinct cluster in representation space (instead pushing examples toward the ambiguous bridge region of the sentiment manifold).

## Limitations

- Negation and contrast groups were identified using regular expressions. These identify lexical markers, not necessarily their linguistic function in context.
- Integrated Gradients results depend on the chosen baseline. The maximum absolute convergence delta was approximately 0.132, so some examples have less reliable numerical approximation than others.
- The Integrated Gradients and attention analyses used 48 selected examples rather than the full dataset.
- Attention heads were averaged (in the primary layer views), which may hide different behaviors among individual heads (partially addressed in the `6 × 12` head-entropy diagnostic).
- Attention direction was defined by token positions before and after a marker, not by syntactically parsed clauses.
- PCA is a two-dimensional projection and cannot preserve all information in the original 768-dimensional representations.
- Silhouette scores measure cluster separation under a chosen distance metric; they do not establish whether representations contain information useful for classification.
- The balanced silhouette results are based on repeated subsampling. Their minimum and maximum values are not confidence intervals or significance tests.

## Overall conclusion

The analyses do not support the idea that negation and contrast conditions form clearly separated representation clusters. Token-level attributions and attention patterns provide more localized views of how the model responds to particular examples, while the hidden-representation analysis suggests a modest correctness-related structure in the final layers as errors concentrate near the sentiment decision bridge. No single technique fully explains the model's errors. The strongest conclusions come from comparing the methods while respecting their different limitations.
