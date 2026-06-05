# Obtain Data

Use this reference when assessing whether the available data can answer the question.

## Source and Protocol

Ask:
- Where did the data come from: designed collection, survey, experiment, logs, public dataset, API, social media, or scraping?
- What was the collection protocol?
- Who or what could be excluded by the collection process?
- Are measurements direct, proxy-based, self-reported, delayed, transformed, or manually labeled?

## Data Scope

Always distinguish:
- Target population: the group or process the user wants to understand.
- Access frame: who or what could realistically enter the dataset.
- Sample: who or what actually appears.

State whether the sample is representative enough for the intended claim. The gap between target population and access frame is the first threat to scientific credibility. If the gap is large, reframe the analysis.

## Quality and Bias Checks

Check:
- Missing values and missingness mechanism.
- Outliers, anomalies, impossible values, duplicates, inconsistent units, and label problems.
- Coverage, selection, non-response, sampling, measurement, survivorship, platform, historical, and collection bias.
- Data leakage between training and evaluation data.

## Variation

Ask what could vary by chance or by design:
- Sampling variation: a different sample from the same population could produce different results.
- Assignment variation: randomized treatment assignment can produce different treated/control groups.
- Measurement error: instruments, sensors, surveys, labels, or proxies can distort values.

Use simulation, bootstrapping, or an urn-model framing when the user needs to quantify variation rather than only mention it.

## Wrangling

Make rows, columns, keys, time fields, units, and joins explicit. Document cleaning decisions that could change conclusions. Preserve provenance for removed, transformed, or imputed values.
