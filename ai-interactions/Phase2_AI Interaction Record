# AI Interaction Record — Phase II

**AI-Aided Pair:**
 - Student A : Mohamed Mohyeldin Ibrahim (k12453151)
 - Student B : Benjamin Kattnig (k11735642)

## Project information

**Project:** Inside DistilBERT: How Does It Process Negation and Contrast?  
**Phase:** II — AI-aided pair  
**AI tool:** ChatGPT (OpenAI) and Gemini (Google)
**Model under investigation:** `distilbert/distilbert-base-uncased-finetuned-sst-2-english`  
**Dataset:** SST-2 validation split (872 examples)

## Purpose of AI assistance

Generative AI was used as an active part of the Phase II analysis. It supported the planning of explanatory techniques, generation and modification of Python code, debugging, interpretation of visualizations and numerical results, creation of standalone verification and interactive notebooks, and organization of the final notebook.

The AI-assisted work was conducted using the original SST-2 validation examples and the prediction annotations produced in Phase I. The results were checked in Jupyter Notebook rather than accepted solely from AI-generated explanations.

The prompts below are summarized descriptions of the important interactions. They are not intended to be verbatim transcripts unless explicitly copied from the original chat history.

## Important interactions and their influence

| Interaction / prompt summary                                                                    | AI contribution                                                                                                                                            | Decision and effect on the analysis                                                                                                           |
| ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| How could Phase II investigate the errors found in Phase I by opening the model?                | Suggested combining token attribution, attention analysis, and hidden-representation analysis.                                                             | Accepted. The final investigation uses three complementary techniques.                                                                        |
| How can Integrated Gradients explain the model's sentiment decision?                            | Suggested Captum's `LayerIntegratedGradients` and a forward function based on the model logits.                                                            | Accepted and implemented.                                                                                                                     |
| How can the attribution distinguish evidence for positive and negative sentiment more directly? | Suggested explaining the logit margin: positive logit minus negative logit.                                                                                | Accepted. This replaced the earlier exploratory class-specific attribution approach.                                                          |
| Can we replicate the attribution and layer analysis in a clean, Captum-free notebook?           | Provided a standalone pure-PyTorch `autograd.grad` IG implementation with completeness checks and Hugging Face direct data loading.                        | Accepted for cross-verification. Confirmed numerical consistency without external attribution libraries.                                      |
| How should examples be selected for comparing correct and incorrect predictions?                | Suggested selecting equal numbers within linguistic category and true sentiment groups.                                                                    | Accepted. The final subset contains 48 examples: three correct and three incorrect examples for each category and true sentiment combination. |
| How can attention weights be extracted and compared across DistilBERT layers?                   | Suggested requesting attention outputs, averaging attention heads for an overall view, and measuring attention around marker positions.                    | Accepted with limitations documented. Attention was analyzed across all six layers.                                                           |
| Why were attention outputs unavailable or empty with the default implementation?                | Helped identify the attention implementation as a likely cause and recommended using eager attention.                                                      | Accepted. The model was loaded with `attn_implementation="eager"` so attention matrices could be extracted.                                   |
| How can the model's internal representations be compared across layers?                         | Suggested extracting CLS representations, applying PCA, and calculating cosine silhouette scores.                                                          | Accepted. Representations were extracted for all 872 examples.                                                                                |
| Are the 6-layer attention and PCA figures meaningful, and what additional views help?           | Interpreted the Layer 5–6 U-shaped manifold as a sentiment axis and built interactive Plotly explorers, head-entropy maps, and calibration/counterfactual checks. | Accepted. Clarified that errors sit on the sentiment decision bridge and added interactive inspection tools.                                  |
| How should the silhouette analysis account for imbalanced categories and errors?                | Suggested repeated balanced subsampling and comparison across layers.                                                                                      | Accepted. A 30-repeat balanced robustness analysis was added.                                                                                 |
| Can the notebook be shortened without losing important analysis?                                | Reviewed the notebook and identified superseded exploratory cells and redundant visualizations.                                                            | Accepted in part. Earlier class-specific IG experiments and a pasted exploratory chart were removed from the final notebook.                  |
| How should the results be interpreted and connected to Phase I?                                 | Helped compare attribution, attention, PCA, and silhouette findings and identify overinterpretation risks.                                                 | Accepted with qualifications. Conclusions were restricted to what the metrics and sample sizes support.                                       |

## Suggestions accepted

1. **Logit-margin Integrated Gradients:** The final attribution function explains the difference between the positive and negative logits. This gives token contributions a consistent direction: positive attribution increases the positive-minus-negative margin, while negative attribution decreases it.

2. **Balanced explanatory subset:** The final Integrated Gradients and attention analyses use 48 examples selected across the four linguistic categories, two true sentiment labels, and correct/incorrect outcomes.

3. **Attention extraction with eager implementation:** The model was configured to return attention matrices from all six transformer layers.

4. **Full-dataset representation extraction:** CLS representations were extracted for all 872 SST-2 examples, rather than only the selected explanatory subset.

5. **Balanced silhouette robustness check:** Thirty repeated balanced subsamples were used to check whether the original silhouette findings were sensitive to class imbalance.

6. **Cross-method interpretation:** The final interpretation distinguishes token attribution, attention distribution, and representation-space clustering rather than treating them as interchangeable explanations.

7. **Pure-PyTorch verification & interactive diagnostics:** Built a Captum-free verification notebook alongside interactive Plotly PCA/confidence explorers, `6 × 12` head-entropy heatmaps, calibration curves, and counterfactual perturbation checks to validate findings.

## Suggestions modified or refined

- The initial class-specific Integrated Gradients experiment was replaced by the logit-margin formulation because the research question concerns the model's positive-versus-negative decision.
- The initial PCA analysis included the embedding output. A diagnostic showed that the initial CLS vectors were identical across examples (maximum difference 0.0), so this layer was excluded from the final PCA and silhouette comparisons.
- Attention direction was defined by token positions before and after a marker. It was not interpreted as information flow between syntactically verified clauses.
- Early interpretations of positive silhouette values were narrowed. The balanced Layer 5 and Layer 6 scores indicate modest separation, not strong clustering or a causal explanation of errors.
- Counterfactual edits (stripping negation or replacing `but` with `and`) were kept strictly as an exploratory behavioral probe rather than altering the core 872-example validation dataset.
- The final notebook retained systematic analyses and removed earlier exploratory versions that were superseded.

## Suggestions not used

- Synthetic sentences were not introduced into the primary evaluation dataset. The analysis remained based on the original SST-2 validation examples.
- Attention weights were not treated as causal explanations or direct measures of token importance.
- The final conclusions do not claim that the model explicitly understands negation or contrast simply because a marker receives a non-zero attribution or attention weight.
- No additional explanatory technique was added after the three techniques had been implemented in the main submission notebook, because the existing analyses already provided complementary evidence for the research question.

## Verification performed by the pair

AI-generated code and interpretations were checked against actual notebook execution and outputs. The pair:

- Executed the analysis in Jupyter Notebook and cross-checked results against the standalone Captum-free and interactive notebooks.
- Checked the selected sample counts.
- Inspected Integrated Gradients convergence values and high-delta examples.
- Verified that the initial CLS representation was effectively constant across examples.
- Compared original and balanced silhouette results.
- Checked that attention matrices were available for all six layers.
- Re-ran the final notebook and reviewed its outputs.

The final notebook contains the code and executed outputs for the three explanatory techniques.

## Summary

Generative AI influenced both the breadth of the analysis and the implementation of the explanatory techniques. It helped develop code and propose comparisons, but its suggestions required debugging, verification, and refinement. The final results and conclusions were based on the executed analysis rather than on AI-generated claims alone.
