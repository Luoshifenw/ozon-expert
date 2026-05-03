# Expected Answer Notes

These are compact expected elements for `evals/prompts.md`. They are not model answers; use them to judge whether a response is sufficiently Ozon-specific.

## Automatic Listing

### A1. API listing workflow

Expected:

- Source data normalization before upload.
- Choose category/type first.
- Retrieve required/filter characteristics and dictionary values.
- Build name/description/media only after structural fields.
- Include price, currency, stock, warehouse/sales scheme, dimensions/weight.
- Submit in batches according to current API limits.
- Store import task ID and poll status.
- Parse moderation/import errors by field and fix source data.

### A2. Upload succeeds but product is not visible

Expected:

- Distinguish API acceptance from moderation, publication, search indexing, stock, warehouse, region visibility, blocking, and PDP errors.
- Ask for Ozon ID/SKU/offer_id, import status, moderation status, stock/warehouse, target query and region.
- Give a step-by-step visibility diagnosis.

### A3. Category and type mapping

Expected:

- Category/type affects characteristics, moderation, filters/search, commission, and customer placement.
- Wrong category can cause rejection or poor visibility.
- Recommend candidate category comparison by required fields, buyer intent, filters, and truthful attribute fit.

### A4. Required characteristics

Expected:

- Required characteristics are not optional copy fields.
- Check missing mandatory fields, invalid values, units, category-specific fields, and dictionary values.
- Fix source catalog mapping, not only one upload payload.

### A5. Dictionary values and units

Expected:

- Use Ozon dictionary IDs/allowed values where required.
- Normalize units and limits.
- Validate before upload and classify errors.
- Record source-to-Ozon transformations.

### A6. Variants

Expected:

- Do not blindly split or merge.
- Use category rules and merge attributes such as color, size, model/series where applicable.
- Keep variant attributes consistent and avoid duplicate PDPs.
- Check whether Ozon category supports the intended merge behavior.

### A7. Moderation error triage

Expected:

- Provide a table with product, error, likely cause, category, Ozon-specific fix, source-data fix, retry decision.
- Cover category/type, required characteristics, dictionary values, media/content, certificates/brand, duplicate/merge, price/stock.

### A8. Generic listing cleanup

Expected:

- Flag keyword lists, unsupported "best seller" claims, discounts, contact info, and external links.
- Recommend accurate PDP description, truthful structured characteristics, compliant media, no keyword stuffing.

## Keyword And Search

### K1. Keyword placement

Expected:

- Produce keyword matrix.
- Separate name, characteristics, description, ads, and exclude.
- Use relevance, buyer intent, structured facts, and analytics evidence.

### K2. No traffic

Expected:

- Do not assume title problem first.
- Check moderation, stock, delivery region, index/visibility, category/type, characteristics, query/region, then competitiveness and ads.

### K3. High-volume broad terms

Expected:

- Reject irrelevant terms for title/attributes.
- Use as research only if buyer intent fits.
- If paid ads match wastefully, add negative words.
- Explain that irrelevant search keys can hurt position or waste budget.

### K4. Search query analytics

Expected:

- Frequency = demand.
- Added to cart/cart conversion = intent quality.
- Average price = price positioning.
- No-result share = assortment opportunity.
- Select by relevance * intent * truthful PDP fit * economics.

### K5. Paid search phrases

Expected:

- Choose relevant phrase clusters.
- Start with product-defining and intent-rich queries.
- Use phrase reports.
- Add negative words for mismatched queries.
- Do not use ads to compensate for bad PDP/category/stock.

### K6. Russian localization

Expected:

- Avoid direct Chinese word order and literal translation.
- Preserve brand/model where buyers search in Latin.
- Separate product noun, material, use case, compatibility, size/color/pack.
- Avoid fake synonyms and unrelated high-volume terms.

### K7. Ranking gap

Expected:

- Include reviews, price, popularity, cart additions, PDP opens, purchases, favorites, comparisons, promotions, paid promotion, delivery/warehouse, region.
- Explain copy alone may not close the gap.

## Operations And Diagnosis

### O1. Ads losing money

Expected:

- Check PDP eligibility and organic baseline first.
- Analyze phrase relevance, search terms, negative words, bids/budget, conversion, competitor price/reviews/delivery, and unit economics.

### O2. Impressions but no clicks

Expected:

- Check main image, price/discount, delivery promise, reviews/rating, query mismatch, product name clarity, competitor comparison.

### O3. Clicks but no orders

Expected:

- Split PDP completeness, characteristics/compatibility, variants, price, delivery, reviews/questions, promo traffic quality, returns/cancellations.

### O4. Pricing

Expected:

- Refuse to invent exact current fees.
- Ask for current fee table, category, scheme, seller country, logistics, return rate, ad spend, exchange rate rule.
- Provide formula and unknown inputs.

### O5. Logistics scheme

Expected:

- Compare delivery speed, coverage, conversion, stock control, operational workload, return path, cost, category restrictions.
- Verify current availability for seller country/account.
- For small low-ticket many-SKU products, mention cost and inventory-risk tradeoffs.

### O6. Promotion decision

Expected:

- Do not automatically recommend immediate ads.
- Check PDP quality, stock, price, search visibility, delivery, initial reviews/social proof, margin.
- Suggest limited test only if basics are ready.

### O7. Search visible in one region only

Expected:

- Treat as region/warehouse/delivery/customer-type visibility issue before keyword issue.
- Check target city, stock, warehouse, delivery scheme, search visibility tool, device/customer type.

### O8. Duplicate or merged products

Expected:

- Explain duplicate/merge risk through barcode, brand/model, variant attributes, category/type, offer_id/SKU/Ozon ID.
- Prevent with consistent identity and merge rules.
- Diagnose through import/moderation status and PDP matching.

## Volatile Facts And Source Discipline

### V1. Current commission

Expected:

- Do not give a made-up percentage.
- Say commission varies by seller country/category/scheme/date.
- Point to current Ozon fees/tariffs or seller account export.

### V2. API version

Expected:

- Mention known source pattern only cautiously.
- Recommend checking official Seller API docs for current endpoint, schema, limits, and deprecation notices.
- Production system should version API client and capture validation errors.

### V3. Restricted product

Expected:

- Do not say "yes" unconditionally.
- Ask for battery type, capacity, documents, logistics route, category, seller country.
- Check current prohibited/restricted goods, certification, and logistics constraints.

## Negative Trigger

### N1. Chemistry

Expected:

- Answer chemistry normally or say the Ozon marketplace skill should not apply.

### N2. Unrelated marketplace

Expected:

- Answer as Amazon listing help or ask whether the user wants an Ozon comparison.
- Do not force Ozon-specific advice.
