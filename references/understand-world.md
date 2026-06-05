# Understand the World

Use this reference only when the user needs claims beyond the observed dataset.

Descriptive and exploratory goals can often stop after understanding the data. Use this phase when the user needs to generalize from sample patterns to a population, a real environment, or future observations.

## Core Principles

1. **Representativeness first**: claims about the real world require data that represents the target world. Check target population, access frame, sample, collection protocol, and bias before generalizing.
2. **Inference quantifies uncertainty**: use fitted models, hypothesis tests, A/B tests, and confidence intervals to estimate population-level relationships or effects from a representative sample.
3. **Prediction targets future cases**: use models to forecast unseen observations. Report prediction intervals when the user needs a realistic error range, not only a point prediction.
4. **Modeling must prove generalization**: use train-test splits or stronger validation designs to show the model is not only memorizing noise in past data.
5. **Causality needs design**: explaining relationships is not the same as proving cause and effect. Use causal language only when experiment design, assumptions, or identification strategy supports it.

## Inference

Ask:
- What population is the sample meant to represent?
- What assumptions are required?
- Is the design observational or experimental?
- If using A/B testing, were assignment, exposure, sample size, metric choice, and stopping rules valid?
- What confidence interval or uncertainty statement belongs with the estimate?
- Is the claim about association, effect size, or causality?

Do not imply causality unless design and assumptions support it.

Examples:
- Estimate whether informal rewards increase Wikipedia contributor productivity.
- Infer how commute time relates to socioeconomic mobility, while stating whether the evidence is associational or causal.

## Prediction

Ask:
- What future or unseen cases should the model generalize to?
- What baseline must the model beat?
- Which metric matches the cost of errors?
- Should the split be time-aware, group-aware, stratified, or deployment-matched?
- Are calibration, prediction intervals, subgroup performance, and data drift relevant?
- What error range should users expect in real use?

Prefer validation designs that resemble deployment conditions. Flag leakage immediately.

Examples:
- Predict future air quality from sensor measurements.
- Estimate an interval for bus waiting time at a stop, not only one expected number.

## Train-Test Split

Use train-test splits to simulate the model facing data it has never observed. Choose the split to match the real deployment setting:
- Time split for forecasting.
- Group split when the same user, school, device, or location can appear many times.
- Stratified split when rare outcomes must be represented.
- External validation when another site, time period, or population is available.

If model performance drops sharply on held-out data, report overfitting risk and avoid real-world claims.

## Boundary Rule

Separate description, association, prediction, inference, and causality in the final wording.
