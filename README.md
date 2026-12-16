# Practical Causal Inference for Beginners with R

**A Guide for Applied Research** (*실전 연구를 위한 지침서*) — a bilingual (English / Korean) Quarto Book introducing causal inference from first principles using R and `ggplot2`.

- **Live Book (English):** https://idlhy0218.github.io/practical-causal-inference-r/
- **Live Book (한국어):** https://idlhy0218.github.io/practical-causal-inference-r/ko/
- **Author:** Heeyoung Lee

> **AI Assistance Note:** This book was developed with AI assistance for drafting, R simulation code, logo/theme design, and Quarto publishing setup, with all content and code reviewed and verified by the author.

## Bilingual Structure

- **English edition (`/`):** `_quarto.yml`, `index.qmd`, `chapters/*.qmd`, `_freeze/`
- **Korean edition (`/ko/`):** `ko/_quarto.yml`, `ko/index.qmd`, `ko/chapters/*.qmd`, `ko/_freeze/`
- Every page includes a persistent top-right **English | 한글** toggle (`assets/lang-switch.html`) that jumps directly to the matching chapter in the other language.

## How to update this book

1. **Edit or add matching chapters** in `chapters/` (English) and `ko/chapters/` (Korean), and register them in `_quarto.yml` and `ko/_quarto.yml`.
2. **If you changed R code**, render locally once so `_freeze/` and `ko/_freeze/` update with the latest R output:
   ```powershell
   quarto render
   quarto render ko
   ```
3. **Commit and push to `main`** (including `_freeze/` and `ko/_freeze/`). GitHub Actions automatically builds and publishes both English and Korean editions in ~1 minute.
