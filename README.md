# ViSent: Sentiment Analysis under Contextual Negations & Contrastive Modifiers

## Project Overview
This project investigates how `distilbert/distilbert-base-uncased-finetuned-sst-2-english` processes negation markers (e.g., `"not"`, `"never"`, `"n't"`) and contrastive modifiers (e.g., `"but"`, `"however"`, `"although"`) using the Stanford Sentiment Treebank (`stanfordnlp/sst2`, validation split, N = 872).

- **Phase I (Behavioral / Black-Box):** Investigated error rates and confidence calibration across four linguistic categories (`Neither`, `Negation only`, `Contrast only`, `Both`).
- **Phase II (Interpretability / White-Box):** Examined internal representations, token-level attributions, and attention patterns to explain Phase I failure modes.

## Team & Role Rotation
| Student Name | Student ID | GitHub | Phase I Role | Phase II Role |
| :--- | :--- | :--- | :--- | :--- |
| Turgay Teymurov | `k12525931` | `turqayt` | AI-Aided | Human-Only |
| Sahil Sahil | `k12541594` | `sahilljangra` | AI-Aided | Human-Only |
| Mohamed Mohyeldin Ibrahim | `k12453151` | `MohamedMohy10` | Human-Only | AI-Aided |
| Benjamin Kattnig | `k11735642` | `quazyray` | Human-Only | AI-Aided |

## Repository Structure
- `Ai_aided_Phase1/` — Phase I code and figures by the AI-aided pair (Turgay & Sahil).
- `No-AI_phase1/` — Phase I statistical error analysis and figures by the Human-only pair (Mohamed & Benjamin).
- `AI_phase2/` — Phase II white-box analysis (Integrated Gradients, Attention, PCA/Silhouette) by the AI-aided pair (Mohamed & Benjamin).
- `No-AI_phase2/` — Phase II white-box analysis (Layer-wise 10-NN Purity, Marker Occlusion, Per-Head Attention) by the Human-only pair (Turgay & Sahil).
- `ai-interactions/` — Prompt logs and GenAI interaction records separated by Phase I and Phase II.
- `ai_reflection_final.md` — Critical reflection comparing AI-aided and Human-only workflows across both phases.
- `team-info.json` & `workload.json` — Team metadata and contribution split.
