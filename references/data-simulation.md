# Data Simulation

Use this reference when probability, sampling, uncertainty, or real-world stochastic processes are too complex to solve cleanly with formulas.

## Urn Model Foundation

Frame simulation as drawing balls from an urn:
- What does each ball represent?
- What labels or values are on the balls?
- How many balls are in the urn?
- How many draws happen?
- Are draws with replacement or without replacement?
- What statistic is recorded after each run?

State the real-world process the urn represents before writing code.

## Sampling Bias and Variance

Use repeated sampling to show how results vary across possible samples.

Ask:
- What happens under random sampling?
- What happens if coverage, selection, or nonresponse bias is introduced?
- Does increasing sample size reduce random variation but leave bias intact?

Use this for survey reliability, election polling, and P-A-S gaps. Large samples do not fix biased access frames.

## Hypothesis Testing and A/B Testing

Use simulation under the null hypothesis to ask whether the observed difference is surprising.

Procedure:
1. Define the null hypothesis: no effect, no difference, or random assignment only.
2. Simulate random assignment or label shuffling many times.
3. Compute the test statistic for each simulation.
4. Compare the observed statistic to the simulated null distribution.
5. Report the p-value as the probability of a result at least this extreme under the null.

Examples:
- Vaccine trial: simulate random disease outcomes under no vaccine effect.
- Wikipedia awards: shuffle productivity outcomes across treatment/control groups.

## Bootstrapping

Use bootstrapping when only one sample is available and the population distribution is unknown.

Procedure:
1. Treat the observed sample as the bootstrap population.
2. Draw new samples with replacement, same size as the original sample.
3. Recompute the statistic or model coefficient for each bootstrap sample.
4. Use the bootstrap distribution for standard errors or confidence intervals.

Use for means, medians, differences, regression coefficients, and model uncertainty. For a career-opportunity project, bootstrap logistic or linear regression coefficients to report 95% confidence intervals for skill effects.

## Monte Carlo Simulation

Use Monte Carlo when the data-generating process or probability distribution can be specified.

Procedure:
1. Define the random variables and distributions.
2. Generate many synthetic trials.
3. Compute the statistic or outcome in each trial.
4. Increase repetitions until estimates stabilize.

Monte Carlo is for estimating quantities from a specified process. Bootstrapping resamples from observed data.

## Real-World Process Simulation

Combine observed data with random behavior to answer experience-level questions.

Example: bus waiting time.
- Use observed bus arrival delays.
- Simulate passenger arrivals at random times.
- Match each simulated passenger to the next bus.
- Estimate the waiting-time distribution, not only the average wait.

## Reporting Requirements

Report:
- The process being simulated.
- Assumptions and distributions.
- Number of repetitions.
- Replacement rule.
- Statistic recorded.
- Random seed if code is provided.
- Uncertainty interval or simulated distribution.
- Why simulation is more appropriate than a closed-form calculation.
