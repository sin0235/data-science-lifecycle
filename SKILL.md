---
name: data-science-lifecycle
description: "Guide Claude through a data science lifecycle: ask better research questions, obtain and wrangle data, run EDA, evaluate data scope and bias, make inference, build prediction, assess models, and report findings. Use for data science projects, datasets, exploratory data analysis, A/B tests, surveys, experiments, dashboards, ML models, statistics, confidence intervals, train-test split, and model evaluation. Trigger phrases: data science workflow, EDA, ask a better question, understand data, thu thap du lieu, phan tich du lieu, hieu du lieu, suy luan, du doan, kiem tra bias."
---

# Data Science Lifecycle

IRON LAW: NEVER START WITH A MODEL OR CHART BEFORE STATING THE QUESTION, DATA SCOPE, AND LIMITS OF GENERALIZATION.

Keep `SKILL.md` as the router. Load only the reference needed for the user's current phase.

## Workflow

Copy this checklist and check off items as you complete them:

```markdown
Data Science Lifecycle Progress:

- [ ] Step 1: Ask a Question ⚠️ REQUIRED
  - Load `references/ask-question.md`
  - Classify: descriptive, exploratory, inferential, or predictive
  - Narrow the goal into a data-answerable question
- [ ] Step 2: Obtain Data ⛔ BLOCKING
  - Load `references/obtain-data.md`
  - Check source, data scope, quality, bias, leakage, and wrangling needs
- [ ] Step 3: Understand the Data ⚠️ REQUIRED
  - Load `references/understand-data.md`
  - Run EDA with visualization, transformation, summaries, iteration, and context checks
- [ ] Step 4: Understand the World (conditional)
  - Load `references/understand-world.md`
  - Use inference or prediction only when claims must generalize beyond observed data
- [ ] Step 5: Deliver Findings ⚠️ REQUIRED
  - Load `references/deliver-findings.md`
  - Report answer, evidence, uncertainty, assumptions, limits, and next action
```

For scientific rigor across all phases, load `references/scientific-integrity.md`. For simulation, load `references/data-simulation.md`. For modeling details, load `references/modeling-validation.md`. For charts, load `references/visualization.md`.

## Confirmation Gates

Ask before changing the research question, excluding data, imputing values, removing outliers, treating EDA as inference, running expensive model searches, scraping at scale, or making irreversible data changes.

## Anti-Patterns

Do NOT:
- Train a model before checking the question and data scope.
- Treat correlation, feature importance, or EDA patterns as causality.
- Hide missingness, outliers, leakage, or sampling bias behind generic cleaning language.
- Use random train-test splits for time-series or grouped data when leakage is possible.
- Overclaim from convenience samples, social media, scraped data, or incomplete logs.

## Pre-Delivery Checklist

- [ ] Question type and data scope are explicit.
- [ ] Data quality, bias, leakage, and representativeness are addressed.
- [ ] EDA findings are separated from inference, prediction, and causality.
- [ ] Uncertainty, validation, assumptions, limitations, and next step are stated.
