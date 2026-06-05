# Understand the Data

Use this reference for Exploratory Data Analysis (EDA), the third phase of the data science lifecycle.

## EDA Principles

1. Explore actively, not passively. Do not only read summary numbers. Look for surprises, hidden structure, and contradictions.
2. Combine visualization, transformation, and summaries. Plot distributions and relationships, transform variables when useful, and verify visual impressions with statistics.
3. Treat understanding as iterative. EDA may require returning to cleaning, collecting more data, or narrowing the original question.
4. Lead with questions. Ask: How is X distributed? How are X and Y related? What is unusual in X or in the X-Y combination? What next? So what?
5. Avoid data dredging. Repeatedly combining, excluding, and testing without theory can produce spurious relationships. Record choices and share code so analysis paths are visible.
6. Step away from the computer. For strange points or patterns, inspect domain documents, business rules, collection context, or expert judgment.

## Quality Dimensions

Check data quality from three angles:
- Scope: whether the data covers the right population, frame, sample, time, and context.
- Measurements and values: whether variables are meaningful, valid, plausible, and consistently measured.
- Relationships: whether feature relationships are coherent with domain knowledge and collection design.

## EDA Checklist

Ask:
- What are the ranges, distributions, missingness patterns, and base rates?
- How do key variables vary by subgroup, time, geography, source, or collection channel?
- Do charts and summary statistics agree?
- Which points, groups, or combinations look unusual?
- Could a visible pattern be caused by measurement, sampling, cleaning, or leakage?
- What comparison would add real value?
- Did excluding missing values or outliers change the conclusion?

## Insight-Seeking Operations

Use concrete EDA moves, not vague inspection:
- Plot histograms for distributions, box plots for group comparisons, and scatterplots for relationships.
- Pair charts with summaries such as mean, median, variance, quantiles, missingness rate, and group counts.
- Use group-aggregate operations to compare outcomes across meaningful groups.
- Use pivoting to view the same measure across two dimensions, such as cohort by time or group by category.
- Use transformations when scale hides structure. Log transforms can reveal patterns in right-skewed variables, but report the transformed scale clearly.

## Insight Questions

Ask repeatedly:
- How does the distribution of X change across groups?
- Is there an outlier in X, or in the combination of X and Y?
- What next: which comparison, subgroup, or transformation should follow?
- So what: why does this pattern matter for the research question or decision?

## Output

Report:
- Key patterns.
- Suspicious data issues.
- Plausible explanations.
- Analysis choices made.
- Transformations, group-aggregates, pivots, and comparisons that produced useful insight.
- Any excluded outliers, missing records, grouping changes, or repeated tests.
- Whether to answer descriptively, loop back, infer, or predict.

Never present exploratory findings as confirmed effects.
