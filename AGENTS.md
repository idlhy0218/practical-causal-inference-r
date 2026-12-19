# AGENTS.md — Authoring & Publishing Guide for *Practical Causal Inference for Beginners with R*

This file defines the canonical structure, pedagogical writing style, visual standards, mathematical notation, and bilingual publishing workflow for **Practical Causal Inference for Beginners with R** (*R로 배우는 실전 인과추론 입문*). Follow these rules whenever drafting, revising, translating, or publishing any chapter.

---

## 1. Book Identity and Disciplinary Focus

- **English edition:** *Practical Causal Inference for Beginners with R: A Guide for Applied Research* (`/`).
- **Korean edition:** *R로 배우는 실전 인과추론 입문: 실전 연구를 위한 지침서* (`/ko/`).
- **Disciplinary center of gravity:** **Economics and quantitative social sciences** (labor economics, education policy, public finance, health policy, sociology, demography, and political science).
- **Target reader:** Advanced undergraduates, first-year graduate students, and applied researchers who know basic descriptive statistics and OLS regression, and want to move from correlation to credible causal estimation.
- **Pedagogical philosophy (adapted from the author's `statslab` tutorials):**
  - Keep **this book's own Dancheong visual design** (`assets/custom.scss`, Quarto Book layout, bilingual top-right switcher); do **not** import blog/iframe CSS from `statslab`.
  - Adopt the **`statslab` writing and teaching style**: concrete policy or social-science puzzles, controlled R simulations where the true causal effect is known, minimal equations paired immediately with plain-language intuition and hand-calculated mini examples, and abundant multi-panel `ggplot2` visualizations.

---

## 2. Repository Structure and Bilingual Parity

```text
practical-causal-inference-r/
├── AGENTS.md                       # This authoring and publishing guide
├── README.md                       # Repository overview and build steps
├── _quarto.yml                     # English Quarto Book config -> _book/
├── index.qmd                       # English Preface & Full Book Roadmap
├── chapters/
│   ├── 01_causal_questions_and_selection_bias.qmd
│   ├── 02_potential_outcomes_and_estimands.qmd
│   ├── 03_causal_dags.qmd
│   └── ... (04 through 15)
├── assets/
│   ├── custom.scss                 # Shared Dancheong editorial SCSS theme
│   ├── lang-switch.html            # Persistent top-right English | 한글 switcher
│   └── logo.png                    # Dancheong hexagonal counterfactual emblem
├── _freeze/                        # Frozen R execution outputs (EN) — MUST commit
├── ko/
│   ├── _quarto.yml                 # Korean Quarto Book config -> ../_book/ko/
│   ├── index.qmd                   # Korean Preface & Full Book Roadmap
│   ├── chapters/                   # 1-to-1 matching filenames with chapters/
│   ├── assets/logo.png
│   └── _freeze/                    # Frozen R execution outputs (KO) — MUST commit
└── .github/workflows/publish.yml   # Builds EN and KO from _freeze/ and deploys to Pages
```

### Non-Negotiable Bilingual Rules
1. **Exact 1-to-1 filename parity:** Every `chapters/NN_slug.qmd` must have a matching `ko/chapters/NN_slug.qmd` with the exact same filename so `assets/lang-switch.html` links directly between matching English and Korean chapters.
2. **Structural and numerical parity:** Matching EN and KO chapters must share the same section order, equation structure, figure labels (`fig-*`), table labels (`tbl-*`), random seeds (`set.seed(...)`), and simulated quantities.
3. **Natural prose in both languages:** Write idiomatic academic English in `/` and natural, crisp Korean in `/ko/` rather than stiff literal translation.
4. **Always update freeze caches before pushing:** GitHub Actions renders from `_freeze/` and `ko/_freeze/` without re-running R. After any R code change, run both:
   ```powershell
   quarto render
   quarto render ko
   ```
   and commit updated files in `_freeze/` and `ko/_freeze/`.

---

## 3. Standard Chapter Blueprint (8-Step Pedagogical Rhythm)

Every substantive chapter should follow this consistent rhythm so readers build intuition before formalism and see every concept visually verified in R:

1. **Opening Hook (Applied Economics / Social-Science Puzzle):** Open with a vivid, realistic policy or empirical paradox (e.g., tutoring scores, job-training wages, minimum-wage employment, Medicaid expansion, college earnings premium, scholarship cutoffs). Avoid opening with abstract definitions.
2. **Conceptual Picture Before Formulas:** Introduce the core distinction or causal structure visually (a small counterfactual table, DAG diagram, or conceptual panel) so the reader grasps the problem before meeting notation.
3. **Essential Math + Chunk-by-Chunk Meaning + Hand Calculation:**
   - Write clean, minimal equations (no unnecessary measure theory or dense matrix proofs).
   - Immediately follow **every** displayed equation—including DGP equations—with:
     - a **chunk-by-chunk substantive explanation** grounded in the chapter's running example, translating what each term or component *means* in applied terms (including clarifying statistical notation such as `E[·]`, `|`, `\perp`, `\mathbb{1}(\cdot)`, and `\text{logit}^{-1}` when first introduced),
     - **no patronizing elementary arithmetic** (never explain grade-school math like "negative times negative is positive," "multiplying by zero gives zero," or "adding zero changes nothing"; focus exclusively on substantive economic/statistical meaning),
     - an **Intuition callout** (`.callout-important` or `.callout-note`) summarizing the core mechanism, and
     - a **small numeric walkthrough** (plugging 4–6 concrete numbers into the formula by hand before opening R).
4. **Controlled Simulation in R (Known Ground Truth):**
   - Explicitly write down the Data Generating Process (DGP) equations first.
   - Fix `set.seed(2026)` (or a documented chapter seed) and simulate the counterfactuals (`y0`, `y1`) so the exact true parameter (`true_ate`, `true_att`, `true_late`) is known.
   - Compute numerical outputs dynamically and embed them in prose with inline R expressions (`` `r sprintf("%.2f", ...)` ``) rather than hardcoding simulated numbers.
5. **High-Density Visual Explanations (4 to 6 Figures per Chapter):**
   - Prefer multi-panel comparisons via `patchwork` (e.g., Naive vs. Corrected, Full Population vs. Conditioned Subsample, Pre- vs. Post-adjustment, Single Sample vs. 500-Study Monte Carlo).
   - Show the **true causal effect** explicitly with a dashed reference line or labeled vertical arrow.
   - Include informative titles, takeaway-focused subtitles, clean axes, and self-contained captions (`fig-cap`).
6. **Comparison Tables & Applied Reference:**
   - Present side-by-side estimator comparisons (Naive vs. Causal estimator vs. Truth) with `knitr::kable` or clean `tibble` summaries.
   - Where relevant (especially Parts II–IV), include a compact **R and Stata Equivalents** reference table for applied economics and social-science researchers.
7. **Assumption Violation / Failure Mode Simulation:**
   - Show *visually* what breaks when the chapter's identifying assumption fails (e.g., sorting on gains, SUTVA spillover, conditioning on a collider or mediator, weak instruments, non-parallel trends, cutoff manipulation).
8. **Chapter Summary + Practice Exercises:**
   - Bullet-point synthesis of the core logic and bridge to the next chapter.
   - `.callout-tip` block with 3–4 concrete R exercises asking readers to modify parameters, flip bias signs, or add/remove controls in the chapter's simulation.

---

## 4. Visual, Color, and R Coding Standards

### Dancheong Semantic Color Palette (Consistent Across All Chapters)
Define these four colors at the start of every chapter's setup chunk and keep their semantic meaning consistent across figures:

```r
col_indigo    <- "#1D4E78"  # Control / untreated / baseline / reference truth line
col_vermilion <- "#C94A38"  # Treated / biased naive estimate / open backdoor / warning
col_jade      <- "#24826A"  # True causal lift / unbiased causal estimate / valid design
col_gold      <- "#D0901A"  # Secondary contrast / counterfactual / mediator / spillover
```

- Always pair color with shape or line type (`linetype`, `shape`) so figures stay readable in grayscale and for colorblind readers.
- Use `theme_book` consistently across every chapter:

```r
# English edition
theme_book <- theme_minimal(base_size = 11) +
  theme(
    plot.background  = element_rect(fill = "#FFFBF7", color = NA),
    panel.background = element_rect(fill = "white", color = NA),
    panel.border     = element_rect(fill = NA, color = "#D8D0C5", linewidth = 0.5),
    panel.grid.minor = element_blank(),
    plot.title       = element_text(face = "bold", size = 11.5, color = "#262422"),
    plot.subtitle    = element_text(size = 9.5, color = "#5C5752"),
    legend.position  = "bottom",
    legend.title     = element_blank()
  )
```

- **Korean edition (`ko/`):** `ko/_quarto.yml` uses `dev: ragg_png`. Always pass `base_family = "Malgun Gothic"` to `theme_minimal(...)` and `family = "Malgun Gothic"` to any `geom_text()`, `geom_label()`, or `annotate("text" / "label", ...)` call so Korean text never renders as boxes.

### Package Policy
- **Part I (Chapters 1–3):** Keep dependencies minimal—use only `dplyr`, `tidyr`, `tibble`, `ggplot2`, `patchwork`, `scales`, and `knitr` (draw DAG diagrams directly in `ggplot2` rather than requiring heavy external graph libraries).
- **Parts II–IV (Chapters 4–15):** Introduce standard applied R packages only when the method requires them (`fixest`, `MatchIt`, `WeightIt`, `did`, `etwfe`, `did2s`, `rdrobust`, `rddensity`, `synthdid`, `sensemakr`, `grf`), and list newly introduced packages at the top of the relevant chapter and in `index.qmd`.
- **Code presentation:** Code chunks fold by default (`code-fold: true` in `_quarto.yml`). Give every chunk a descriptive `#| label:` (`sim-*`, `fig-*`, `tbl-*`), keep code concise and well-commented, and avoid printing raw diagnostic clutter. Never place both `kable()` and `ggplot()` inside the same `fig-*` chunk; keep tables in a preceding `sim-*` or `tbl-*` chunk so Quarto resolves every `@fig-*` cross-reference without warnings.

---

## 5. Unified Mathematical Notation and Bilingual Glossary

Use identical mathematical symbols across all 15 chapters:

| Symbol | Meaning (English) | 용어 (한국어) |
|---|---|---|
| $i \in \{1, \dots, N\}$ | Unit (person, worker, student, county, state) | 분석 단위(개인, 근로자, 학생, 지역 등) |
| $t \in \{1, \dots, T\}$ | Time period (year, quarter, month) | 시점(연도, 분기, 월 등) |
| $D_i \in \{0, 1\}$ | Binary treatment indicator | 이항 처치 지표 (1: 처치, 0: 비처치) |
| $Y_i(1), Y_i(0)$ | Potential outcomes under treatment and control | 처치 시·비처치 시 잠재적 결과 |
| $Y_i$ | Observed outcome: $D_i Y_i(1) + (1 - D_i) Y_i(0)$ | 관찰된 결과 (전환 방정식) |
| $\tau_i = Y_i(1) - Y_i(0)$ | Individual treatment effect | 개별 인과효과 (개별 처치효과) |
| $\text{ATE} = E[\tau_i]$ | Average Treatment Effect | 평균처치효과 (ATE) |
| $\text{ATT} = E[\tau_i \mid D_i = 1]$ | Average Treatment Effect on the Treated | 처치집단 평균처치효과 (ATT) |
| $\text{ATU} = E[\tau_i \mid D_i = 0]$ | Average Treatment Effect on the Untreated | 비처치집단 평균처치효과 (ATU) |
| $\text{CATE}(x) = E[\tau_i \mid X_i = x]$ | Conditional Average Treatment Effect | 조건부 평균처치효과 (CATE) |
| $\text{LATE}$ | Local Average Treatment Effect (compliers) | 국소평균처치효과 (LATE) |
| $X_i$ | Observed pre-treatment covariates / confounders | 관찰된 사전 공변량 / 교란변수 |
| $U_i$ | Unobserved confounder | 미관찰 교란변수 |
| $M_i$ | Mediator (post-treatment channel) | 매개변수 |
| $C_i$ | Collider (common effect) | 충돌변수 |
| $Z_i$ | Instrumental variable (Part III) or standardized pre-treatment baseline (Part I) | 도구변수 (3부) 또는 사전 기준 변수 |
| $e(X_i) = P(D_i = 1 \mid X_i)$ | Propensity score | 성향점수 |
| $\alpha_i, \lambda_t$ | Unit fixed effects and time fixed effects | 개체 고정효과, 시간 고정효과 |
| $\perp\!\!\!\perp$ | Statistical independence | 통계적 독립 |

### Prose Style Rules
- Write crisp, clear scholarly prose free of AI filler (`delve`, `tapestry`, `landscape`, `pivotal`, `underscores`, theatrical pivots, or aphoristic "mic-drop" closings).
- **Korean prose tone (`ko/`):** Write idiomatic, natural Korean academic prose (`~합니다`, `~해 봅시다`, `~보세요`, `~확인할 수 있습니다`). **Never use stiff `-시오` / `-십시오` imperative endings** (e.g., avoid `보십시오`, `눈여겨보십시오`, `비교해 보십시오`, `확인하십시오`), avoid awkward callout headers like `핵심 직관:` (use crisp `핵심:` instead), and avoid literal English-to-Korean translationese (such as `"~교실 말로"`, `"커튼 뒤"`, `"~이야기로"`, `"가상 ~ 수업/연구/세계"`, `"후손"` for DAG *descendant*—use `"영향을 받는 변수(처치 후 변수)"` instead—or English-style em-dash splices `— ... —`).
- Distinguish **percent (`%`)** from **percentage points (`pp` / `%p`)**, and never describe a confounded correlation using causal verbs unless identification holds.
- Write each Markdown paragraph on one continuous line without mid-sentence hard line breaks.

---

## 6. Full 4-Part, 15-Chapter Master Syllabus

### Part I. Foundations of Causal Inference (*제1부. 인과추론의 기초와 언어*)
1. **`01_causal_questions_and_selection_bias.qmd`** — *Causal Questions and Selection Bias* (*인과적 질문과 선택편향*) **[Complete]**
   - Applied hook: Optional university statistics tutoring and exam scores.
   - Core topics: Description vs. prediction vs. causation; counterfactuals & potential outcomes; switching equation; Fundamental Problem of Causal Inference; naive comparison = ATT + selection bias; hand numeric walkthrough; positive vs. negative selection; randomization Monte Carlo.
2. **`02_potential_outcomes_and_estimands.qmd`** — *Potential Outcomes and Causal Estimands* (*잠재적 결과와 인과 모수*) **[Complete]**
   - Applied hook: Direct continuation of Chapter 1's university tutoring program—relaxing constant +8 effects so struggling students gain more than already-strong students.
   - Core topics: Heterogeneous treatment effects ($\tau_i$); visual 4-panel diagram of ATE, ATT, ATU, and CATE; complete three-term naive decomposition (ATE + baseline selection bias + heterogeneous treatment effect bias); 6-student hand calculation; sorting on prior struggle vs. sorting on learning-style gains; intuitive introduction to Consistency and SUTVA (tutoring consistency, note-sharing, and curved grading—deferring complex spillover simulations to Chapters 4 and 14); internal vs. external validity.
3. **`03_causal_dags.qmd`** — *Causal Diagrams (DAGs) and Bad Controls* (*인과그래프(DAG)와 나쁜 통제*) **[Complete]**
   - Applied hook: Estimating the return to a college degree on adult earnings.
   - Core topics: Nodes, edges, causal vs. backdoor paths; the three elemental structures (Fork/confounder, Chain/mediator, Collider/sample selection); visual simulations of all three; the Backdoor Criterion and path-tracing checklist; good controls, neutral precision controls, and bad controls (post-treatment bias, collider bias, kitchen-sink regression trap); unobserved confounding as bridge to Parts II–III.

### Part II. Experiments and Conditioning on Observables (*제2부. 실험과 관측변수 통제 전략*)
4. **`04_randomized_experiments.qmd`** — *Randomized Controlled Trials* (*무작위 대조 실험(RCT)*) **[Planned]**
   - Applied hook: Cash transfers / micro-grant or job-search assistance field experiment.
   - Core topics: Exchangeability, covariate balance checks, statistical power and MDE, stratified and cluster randomization, Fisher randomization inference vs. Neyman variance, real-world threats (non-compliance/ITT, attrition, spillovers).
5. **`05_regression_and_ovb.qmd`** — *Regression, Omitted Variable Bias, and the FWL Theorem* (*회귀분석, 누락변수 편향, 그리고 FWL 정리*) **[Planned]**
   - Applied hook: Education/experience and wages; county poverty and health outcomes.
   - Core topics: Conditional Independence Assumption (CIA), exact OVB formula ($\beta_2 \delta_{X,Z}$), Frisch-Waugh-Lovell residualization visual walkthrough, regression as a variance-weighted average of subgroup effects, functional-form misspecification and extrapolation risk.
6. **`06_matching_and_ipw.qmd`** — *Matching, Propensity Scores, and Weighting* (*매칭, 성향점수, 그리고 역확률 가중치*) **[Planned]**
   - Applied hook: Job training evaluation (LaLonde-style observational benchmark).
   - Core topics: Exact & nearest-neighbor matching, curse of dimensionality, propensity score balancing property, positivity/overlap diagnostics, Inverse Probability Weighting (IPW), Doubly Robust (AIPW) intuition, Love plots for covariate balance.

### Part III. Quasi-Experimental Designs (*제3부. 준실험 설계: 경제학·사회과학의 핵심 도구*)
7. **`07_instrumental_variables.qmd`** — *Instrumental Variables and Local Average Treatment Effects* (*도구변수(IV)와 국소평균처치효과(LATE)*) **[Planned]**
   - Applied hook: Compulsory schooling / college proximity and earnings; lottery encouragement in RCTs with non-compliance.
   - Core topics: Endogeneity, IV DAG, relevance, exclusion restriction, monotonicity, Wald estimator & 2SLS mechanics, compliers/always-takers/never-takers/defiers, LATE interpretation, weak instrument bias simulation ($F$-statistic).
8. **`08_panel_and_fixed_effects.qmd`** — *Panel Data and Fixed Effects* (*패널 데이터와 고정효과*) **[Planned]**
   - Applied hook: County-level income, Medicaid/policy changes, and mortality/uninsured rates.
   - Core topics: Pooled OLS vs. Between vs. Within (FE) vs. Random Effects, two-way fixed effects (TWFE) and double demeaning, clustered standard errors, time-varying confounders and reverse causality failure modes.
9. **`09_difference_in_differences.qmd`** — *Difference-in-Differences and Event Studies* (*이중차분법(DiD)과 사건연구*) **[Planned]**
   - Applied hook: Minimum wage policy (Card & Krueger style) and state Medicaid expansion.
   - Core topics: 2×2 DiD algebra and counterfactual diagram, parallel trends assumption, event-study leads/lags, why pre-trend tests are necessary but not sufficient (Roth 2022 intuition), covariates in DiD, serial correlation and state-level clustering.
10. **`10_staggered_did.qmd`** — *Staggered Difference-in-Differences and Modern Estimators* (*시차 도입 DiD와 현대적 추정량*) **[Planned]**
    - Applied hook: State-by-state staggered rollout of a social policy with dynamic, cohort-varying effects.
    - Core topics: Goodman-Bacon decomposition, forbidden comparisons (already-treated as controls) and negative weights, hands-on simulation comparing TWFE vs. Callaway & Sant'Anna, Sun & Abraham, Wooldridge ETWFE, and Gardner two-stage DiD.
11. **`11_synthetic_control.qmd`** — *Synthetic Control Methods* (*통제집단 합성법(SCM)*) **[Planned]**
    - Applied hook: Single-state policy shock (e.g., cigarette tax / Prop 99 or regional labor reform).
    - Core topics: Limits of DiD with one treated unit, convex donor-pool optimization weights, pre-treatment fit and post-treatment gap plot, in-space and in-time placebo inference, Synthetic Difference-in-Differences (SDID).
12. **`12_regression_discontinuity.qmd`** — *Regression Discontinuity Designs* (*회귀단절설계(RDD)*) **[Planned]**
    - Applied hook: Merit-scholarship GPA cutoff, poverty-index eligibility threshold, or close-election margin.
    - Core topics: Local randomization at the cutoff, Sharp RDD vs. Fuzzy RDD (connection to IV), local linear/polynomial estimation and bandwidth bias-variance tradeoff, manipulation density check (McCrary/Cattaneo) and covariate continuity diagnostics.

### Part IV. Robustness, Extensions, and Applied Workflow (*제4부. 견고성 검증, 확장, 그리고 실전 연구 설계*)
13. **`13_sensitivity_and_inference.qmd`** — *Sensitivity Analysis, Falsification, and Statistical Inference* (*민감도 분석, 반증 검정, 그리고 통계적 추론*) **[Planned]**
    - Applied hook: Auditing an observational policy finding against hidden bias and clustered errors.
    - Core topics: Why identifying assumptions are untestable; Oster and Cinelli–Hazlett sensitivity bounds; negative control outcomes and placebo treatments; clustered SEs, wild cluster bootstrap, and randomization inference.
14. **`14_heterogeneity_and_causal_ml.qmd`** — *Heterogeneous Effects, Mediation, and Causal Machine Learning* (*이질적 처치효과, 매개분석, 그리고 인과 머신러닝*) **[Planned]**
    - Applied hook: Targeting a labor-market or health intervention to subpopulations who benefit most.
    - Core topics: Subgroup CATE and interaction caveats, causal mediation (natural direct vs. indirect effects), meta-learners (S-, T-, X-learner), Causal Forests, and Double/Debiased Machine Learning (DML) intuition.
15. **`15_applied_workflow.qmd`** — *Designing a Credible Causal Study from Start to Finish* (*실전 인과추론 연구 설계 워크플로우*) **[Planned]**
    - Applied hook: Walking one policy question from raw idea to referee-ready empirical design.
    - Core topics: End-to-end research checklist (Estimand → DAG → Identification → Estimation → Diagnostics → Sensitivity → Reporting), method selection matrix across data structures, and top 10 empirical pitfalls.

---

## 7. Pre-Commit Quality Assurance Checklist

Before committing any new or revised chapter:

- [ ] Both `chapters/NN_slug.qmd` and `ko/chapters/NN_slug.qmd` exist with identical filenames and are registered under the matching `part:` in `_quarto.yml` and `ko/_quarto.yml`.
- [ ] `index.qmd` and `ko/index.qmd` reflect the updated completion status.
- [ ] Every core formula has symbol definitions, plain-language intuition, and a concrete numerical check.
- [ ] All simulated numbers cited in prose are computed dynamically via inline R code (no stale hardcoded values).
- [ ] Every chapter includes at least 4 high-clarity figures using the Dancheong palette and `theme_book` (with `Malgun Gothic` in Korean plots).
- [ ] Both `quarto render` and `quarto render ko` succeed with zero errors.
- [ ] Rendered PNG figures in `_freeze/` and `ko/_freeze/` have been visually inspected for clipped text, overlapping annotations, broken Korean fonts, or cramped legends.
- [ ] Updated `_freeze/` and `ko/_freeze/` directories are staged together with the `.qmd` edits.
