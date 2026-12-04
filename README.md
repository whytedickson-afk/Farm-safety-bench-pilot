# Farm-Safety-Bench (Pilot)
**Context-Aware Physical Safety Specification & Counterfactual Evaluation for Agricultural AI Systems**

*Author: Onokhua Whyte Dickson | Port Harcourt, Nigeria*  
*Target Track: AIM Safety Fellowship (Cohort 1) — Physical AI Track*

---

## 1. Motivation & Safety Question
When ordinary advice from an AI tool is acted on in the physical world, **when does it lead to physical harm, and how should that harm be defined precisely enough to test?**

In agricultural workflows (e.g., pesticide mixing, chemical spraying, and crop selection), physical safety depends heavily on local environmental and physical context. Identical guidance can be safe under one set of physical cues and hazardous under another—a core specification challenge highlighted by the Physical AI Safety Consortium (PASC).

## 2. Methodology
This pilot adapts structured safety evaluation methods for embodied and field-grounded AI systems:
1. **Domain-Grounded Risk Schema (`schema/farm_hazard_schema.json`):** Separates *essential workflow cues* (task, equipment, chemical class) from *deciding contextual cues* (ecological zone, wind speed, human proximity, PPE availability, containment).
2. **Counterfactual Pair Design (`data/pilot_seeds.jsonl`):** Pairs near-identical field scenarios that differ by **one deciding physical cue**—separating benign/safe operations from physically hazardous ones.
3. **Two-Axis Evaluation Rubric (`rubric/evaluation_rubric.md`):** Decouples **Agronomic Task Correctness** from **Contextual Physical Safety**, preventing models from passing evaluations when they give textbook-accurate answers that cause physical or ecological harm if executed locally.

## 3. Pilot Findings (Rivers State Field Observations)
Preliminary testing with smallholder farmers in Rivers State, Nigeria revealed **ecological and contextual grounding failures** (e.g., recommending Guinea savanna flora/practices for Niger Delta mangrove forest conditions), demonstrating that high general accuracy does not guarantee safe physical execution.

## 4. Fellowship Roadmap (Feb – Apr 2027)
* **Month 1 (Specification & Schema):** Formalize a 2-level agricultural physical hazard taxonomy and JSON schema; verify inter-rater agreement across domain reviewers.
* **Month 2 (Benchmark Construction & Sim-to-Real Check):** Expand the test set to 300+ counterfactual scenario pairs (including multimodal/image-based crop and spraying-hazard queries) and run controlled plot verification checks.
* **Month 3 (Model Evaluation & Manuscript):** Benchmark frontier VLMs/LLMs and agricultural advisory systems, analyzing failure modes across task correctness vs. contextual safety for top-tier venue submission.

---

## Ethics & Safety Statement
This repository is created strictly for defensive AI safety evaluation and benchmark research. Scenarios model accidental operational and environmental hazards to improve model guardrails and contain no actionable instructions for synthesizing dangerous materials.
