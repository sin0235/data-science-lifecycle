# Modeling and Validation

Use this reference when fitting statistical or machine-learning models.

## Modeling Purpose

Models approximate signal while leaving noise behind. State whether the model is for explanation, prediction, classification, or uncertainty quantification.

Use common baselines:
- Linear regression for quantitative outcomes and interpretable relationships.
- Multiple linear regression when estimating a relationship while holding other variables fixed.
- Logistic regression for binary classification or probability of an event.

Interpret coefficients in context. For multiple regression, say what changes while other included variables are held constant.

## Optimization

State the loss function and why it fits the task:
- MSE emphasizes larger errors and is common for regression.
- MAE is more robust to large errors.
- Log loss is common for probabilistic classification.

Do not describe a model as "best" without naming the validation criterion.

## Train-Test Discipline

Do not fit and evaluate on the same data. Split data into training and test sets before model selection. Use the test set only once for final evaluation.

Choose the split to match deployment:
- Time split for forecasting.
- Group split when repeated entities can leak across rows.
- Stratified split for rare outcomes.
- External validation when another population, site, or time period exists.

## Cross-Validation

Use k-fold cross-validation on training data to choose model complexity, features, hyperparameters, and preprocessing. Do not use cross-validation results as final proof of deployment performance; final performance comes from held-out or external validation.

## Regularization

Use regularization to control complexity:
- L2/Ridge shrinks coefficients and stabilizes correlated features.
- L1/Lasso can shrink some coefficients to zero and perform feature selection.

State the penalty choice, tuning method, and validation result.

## Bias-Variance Tradeoff

Ask:
- Is the model too simple, causing underfitting or high model bias?
- Is the model too complex, causing overfitting or high variance?
- Does performance differ sharply between training and validation/test data?

Scientific modeling means finding a defensible balance, not maximizing training accuracy.

## Fit Diagnostics

Assess fit before trusting coefficients or predictions:
- Use residual plots for regression. Residuals should look patternless around zero.
- If residuals show curves, funnels, clusters, or time patterns, the model likely missed signal or violated assumptions.
- Use R-squared or multiple R-squared as the share of variation explained, but do not treat it as proof of causality or real-world performance.
- Compare predictions against actual values by subgroup to detect systematic errors.

## Metrics

Choose metrics that match the cost of errors. Accuracy alone is weak for imbalanced data, ranking tasks, calibrated risk, safety decisions, or subgroup-sensitive outcomes.

## Inference Evaluation

For statistical claims, define the null model before reporting p-values.

Ask:
- What would the data look like if there were no effect or no difference?
- What statistic measures the observed difference?
- How surprising is the observed statistic under the null model?
- Was this hypothesis chosen before looking, or discovered during EDA?

Use p-values as a measure of surprise under the null, not as the probability that the null hypothesis is true. Treat post-EDA p-values cautiously unless validated or corrected.

## Iteration

Evaluation can send the project backward:
- A residual pattern may suggest a missing feature, transformation, or data issue.
- A subgroup error may reveal bias or a collection problem.
- A weak validation result may require a simpler model, better features, or a narrower question.
