# Practical Causal Inference for Beginners with R

**A Guide for Applied Research** (*실전 연구를 위한 지침서*) — a bilingual (English / Korean) Quarto Book introducing causal inference for economics and the quantitative social sciences using R and `ggplot2`.

- **Live Book (English):** https://idlhy0218.github.io/practical-causal-inference-r/
- **Live Book (한국어):** https://idlhy0218.github.io/practical-causal-inference-r/ko/
- **Author:** Heeyoung Lee
- **Authoring & Style Playbook:** See [`AGENTS.md`](AGENTS.md) for the complete 4-Part / 15-Chapter syllabus, writing rules, mathematical notation, Dancheong color standards, and QA checklist.

> **AI Assistance Note:** This book was developed with AI assistance for drafting, R simulation code, logo/theme design, and Quarto publishing setup, with all content and code reviewed and verified by the author.

## Current Progress (4 Parts, 15 Chapters)

- **Part I. Foundations of Causal Inference (Complete):**
  - Chapter 1 — Causal Questions and Selection Bias (`01_causal_questions_and_selection_bias.qmd`)
  - Chapter 2 — Potential Outcomes and Causal Estimands (`02_potential_outcomes_and_estimands.qmd`)
  - Chapter 3 — Causal Diagrams (DAGs) and Bad Controls (`03_causal_dags.qmd`)
- **Part II. Experiments and Conditioning on Observables (Planned):** Chapters 4–6 (RCTs, Regression & OVB/FWL, Matching/IPW)
- **Part III. Quasi-Experimental Designs (Planned):** Chapters 7–12 (IV/LATE, Panel & FE, DiD & Event Studies, Staggered DiD, Synthetic Control, RDD)
- **Part IV. Robustness, Extensions, and Applied Workflow (Planned):** Chapters 13–15 (Sensitivity & Inference, Heterogeneity/Mediation/Causal ML, Applied Workflow)

## Bilingual Structure

- **English edition (`/`):** `_quarto.yml`, `index.qmd`, `chapters/*.qmd`, `_freeze/`
- **Korean edition (`/ko/`):** `ko/_quarto.yml`, `ko/index.qmd`, `ko/chapters/*.qmd`, `ko/_freeze/`
- Every page includes a persistent top-right **English | 한글** toggle (`assets/lang-switch.html`) that jumps directly to the matching chapter in the other language.

## How to Update This Book

1. **Edit or add matching chapters** in `chapters/` (English) and `ko/chapters/` (Korean) following `AGENTS.md`, and register them in `_quarto.yml` and `ko/_quarto.yml`.
2. **Render locally** so `_freeze/` and `ko/_freeze/` update with the latest R output:
   ```powershell
   quarto render
   quarto render ko
   ```
3. **Commit and push to `main`** (including `_freeze/` and `ko/_freeze/`). GitHub Actions automatically builds and publishes both English and Korean editions to GitHub Pages.
