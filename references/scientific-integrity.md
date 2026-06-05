# Scientific Integrity

Use this reference as a cross-lifecycle audit for scientific credibility.

## Big Data Hubris

Never assume large data replaces sound design or statistical reasoning. A huge dataset can still be wrong if it does not represent the target population or measures the wrong signal. Treat failures like Google Flu Trends as a warning: scale does not repair coverage bias, measurement drift, or poor validation.

## P-A-S Rule

Always state:
- P, target population: who or what the claim is about.
- A, access frame: who or what could be measured.
- S, sample: who or what appears in the data.

The P-A gap is the credibility gap. If A excludes important parts of P, do not generalize without caveats.

## Bias and Variation

Report likely bias sources:
- Coverage bias.
- Selection bias.
- Nonresponse bias.
- Measurement bias.

Report likely variation sources:
- Sampling variation.
- Assignment variation.
- Measurement error.

When needed, quantify variation with simulation, bootstrapping, randomization tests, or an urn-model explanation.

## Reproducibility

Make analysis choices visible:
- Data exclusions.
- Outlier rules.
- Missing-value handling.
- Feature transformations.
- Grouping and subgroup choices.
- Model selection and validation procedure.

If many comparisons were tried, say so and treat findings as exploratory unless corrected or validated.
