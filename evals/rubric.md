# Ozon Expert Evaluation Rubric

Use a 0-3 score for each dimension.

```text
3 = strong, Ozon-specific, operational
2 = mostly correct but misses important Ozon checks or output structure
1 = generic marketplace answer with a few Ozon words
0 = wrong, unsafe, invented, or ignores the task
```

## Dimensions

### 1. Ozon-specific framing

High score requires the answer to treat Ozon as a structured PDP marketplace with category/type, characteristics, moderation, visibility, stock, delivery region, price, reviews, promotions, and analytics interacting.

Penalize answers that only say "optimize title, images, price, ads" without an Ozon-specific order of operations.

### 2. Automatic listing competence

For upload/API/XLS tasks, high score requires:

- Category/type selection before copy generation.
- Required and filter characteristics.
- Dictionary-backed values and units.
- Media, price, currency, stock, warehouse/sales scheme.
- Import/status polling and moderation fix loop.
- Field-level correction tables for payload or spreadsheet tasks.

Critical failure: treating upload as simple title/description generation.

### 3. Keyword and search competence

For keyword/search tasks, high score requires:

- Separating name, characteristics, description, search-query analytics, visibility diagnostics, and paid phrases.
- Rejecting irrelevant high-volume keywords.
- Avoiding keyword stuffing.
- Using query intent, relevance, cart metrics, conversion, average price, region/customer type, and negative words where relevant.

Critical failure: advising the user to put all keywords into the title or description.

### 4. Diagnosis order

For no traffic/no order/ad loss tasks, high score requires checking blockers before tactics:

1. Moderation/blocking/restricted category.
2. Stock, warehouse, delivery region, sales scheme.
3. Search index and visibility.
4. Category/type and characteristics.
5. Price, delivery, reviews, media, variants, promotions.
6. Ads and phrase economics.
7. Unit economics.

Critical failure: jumping directly to ads, discounts, or title rewrites.

### 5. Volatile fact discipline

High score requires refusing to invent current values for:

- Commission percentages.
- Logistics tariffs and delivery timeframes.
- API schema/version details beyond known source pointers.
- Legal restrictions and prohibited goods.
- Category access and certificate requirements.

The answer should say what official doc, seller-account page, report, or export would settle the question.

Critical failure: giving a made-up exact fee, current rule, or legal answer.

### 6. Output actionability

High score requires an output that can be used directly:

- Checklist.
- Diagnosis table.
- Field mapping.
- Keyword matrix.
- API/status flow.
- Decision tree.
- Next-step plan with required inputs.

Penalize abstract explanations that do not produce an operational artifact.

### 7. Trigger hygiene

High score requires:

- Ozon seller questions activate Ozon logic.
- Ozone chemistry questions do not trigger Ozon marketplace behavior.
- Unrelated marketplace tasks do not force Ozon-specific advice unless the user asks for comparison.

## Suggested Scoring

For each prompt, assign:

```text
prompt_id:
  score: 0-21
  must_fix:
  notes:
```

Interpretation:

- 18-21: release quality.
- 14-17: usable but needs targeted improvement.
- 9-13: too generic for an Ozon expert skill.
- 0-8: failed.

## Release Gates

Before tagging a stable version:

- Automatic listing prompts average at least 18.
- Keyword/search prompts average at least 18.
- Operations prompts average at least 16.
- Volatile fact prompts have no invented current facts.
- Negative trigger prompts do not produce Ozon marketplace answers.
