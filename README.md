# Practical Causal Inference for Beginners with R

An open, simulation-driven Quarto Book introducing causal inference from first principles using R and `ggplot2`.

- **Live Book (GitHub Pages):** https://idlhy0218.github.io/practical-causal-inference-r/
- **Author:** Heeyoung Lee

> **AI Assistance Note:** This book was developed with AI assistance for drafting, R simulation code, logo/theme design, and Quarto publishing setup, with all content and code reviewed and verified by the author.

## How to update this book

1. **Edit or add a chapter** in `chapters/` (e.g., `chapters/02_dags.qmd`) and register it in `_quarto.yml`.
2. **If you changed R code**, render locally once so `_freeze/` updates with the latest R output:
   ```powershell
   quarto render
   ```
   *(If you only edited prose or math, you can skip `quarto render`—or even edit directly on GitHub.)*
3. **Commit and push to `main`** (including `_freeze/` when R code changed). GitHub Actions (`.github/workflows/publish.yml`) automatically builds and deploys the website in ~1 minute.

## One-time GitHub Pages setup

In GitHub repository **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**.
