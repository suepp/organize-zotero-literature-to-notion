# Evidence-first literature schema

## Source priority

1. Final published PDF or authoritative full text.
2. Zotero bibliographic metadata.
3. Zotero notes, existing Notion properties, prior manifests, and prior AI summaries only as navigation or repair leads.
4. Abstract-only metadata only for queue triage, never for a finished page.

If sources conflict, use the PDF and record the discrepancy.

Legacy fields are never evidence. During repair, reconstruct variable roles independently from the full text before comparing with the existing Notion page.

## Destination and collection identity

Every finished page must also have:

- the Zotero collection key and complete collection path used for routing;
- a verified Notion category page and dedicated data source for that path;
- the same approved property schema as the gold-standard database.

Collection membership comes from Zotero item metadata. `主题` is a content descriptor and must not be used as a replacement for the physical Zotero-to-Notion collection mapping.

## Database properties

### Required for every article

- `Name`: exact article title.
- `作者`: author names in publication order.
- `年份`: publication year.
- `期刊`: exact source title.
- `方法`: actual article design/type from the methods or article framing.
- `理论`: theories explicitly used to develop the argument.
- `主题`: narrowest justified existing topic.
- `note`: concise Chinese synthesis of question, model, design, and key supported/unsupported conclusions.
- `Zotero Key`: exact item key.

### Presentation order

Schema order and page presentation order are separate. In the single-article page property panel, arrange properties exactly as:

`年份 → 主题 → 期刊 → 作者 → 自变量 → 调节变量 → 中介变量 → 因变量 → 理论 → 方法 → note → Zotero Key`

Do not let database-creation order determine the visible article-page layout. Preserve this order for blank and populated role fields.

Use the filled, single-column property panel rather than a left/right or quarter-width split.

On the collection page:

- embed the literature database inline;
- keep a table as the first/default view;
- add `模型画廊`;
- show `Name → 年份 → 期刊 → 理论 → 方法 → note` in the gallery;
- preview the first page-content block;
- fit the complete preview image without cropping;
- use medium cards and the standard list-style card layout.

### Causal-role fields

- `自变量`: focal predictors or manipulated causes.
- `中介变量`: constructs explicitly carrying an indirect mechanism.
- `调节变量`: constructs explicitly changing a named path or effect.
- `因变量`: focal outcomes.

Rules:

- Enter concise construct names, separated by semicolons.
- Copy construct names from the article's own wording. Preserve the original English, capitalization, hyphenation, en dashes, and abbreviation; do not force a Chinese translation.
- If a construct is difficult to understand, use `Original English Construct（简短中文解释）`. The English term is mandatory and comes first.
- Add a short role parenthetical only when needed to disambiguate a path or study. Do not use hypothesis labels or support-status language in the parenthetical.
- Do not put entire hypotheses, results, coefficients, abstracts, copied paragraphs, or OCR text in these fields.
- Do not repeat the same hypothesis in multiple fields.
- For chains, assign each construct by its role in the focal model. A construct may have more than one role across studies only when the page states the study-specific distinction.
- Leave a role field blank when the role is not present or not applicable.
- Do not blank an RQ-organized empirical article merely because it lacks numbered hypotheses; if the authors explicitly estimate a predictor, mediation, moderation, or outcome model, assign the tested roles with evidence.
- For reviews, conceptual articles, qualitative articles, and measurement-development articles, leave causal-role fields blank unless the authors explicitly define and test those roles.

### Role-field rejection lint

Before writing and again after re-fetching, reject any role field containing:

| Invalid content | Examples |
|---|---|
| Hypothesis text/labels | `Hypothesis`, `H1`, `H2a` |
| Results/statistics | `supported`, `not supported`, `β`, `p <`, `95% CI` |
| Raw prose | full sentences, paragraphs, abstract fragments, line breaks |
| PDF/OCR furniture | `Downloaded from`, copyright, journal/page headers, URLs, broken fragments |

Any value longer than 200 characters requires manual construct-by-construct review even if it does not match a rejection token.

## Full-text evidence sheet

Create an internal row for each claim:

| Claim type | Value | Evidence section/page | Verification |
|---|---|---|---|
| Article type | empirical / review / conceptual / qualitative | title, abstract, methods | required |
| Theory | exact theory name and use | theory section | required |
| Variable role | construct + IV/M/Mo/DV | hypothesis/model/method | required |
| Hypothesis | exact number, direction, path | theory/hypothesis page | required |
| Design | study count, setting, timing | methods | required |
| Sample | recruited and analytic N | methods/results | required |
| Result | support status and direction | results/table | required |
| Model figure | figure number/page | figure/caption | when present |
| Contribution | author-stated contribution | discussion | required |
| Limitation | material boundary | discussion | when useful |

No evidence row means no finished Notion claim.

For each variable-role row, also record the study or path qualifier when relevant. Cross-check the conceptual figure/theory section against the model actually tested. A construct may legitimately change roles across studies; preserve that distinction concisely rather than flattening the article.

For a generated model, add one evidence row per original hypothesized path and verify the hypothesis number, direction, and construct wording. A generated figure may not omit unsupported hypotheses. If the article has no original conceptual model, create a clean reconstructed diagram only when the full text states explicit hypotheses, propositions, process stages, or research questions that can be represented faithfully; label it `根据原文假设整理` or `根据原文整理` as appropriate.

## Article-type adaptations

### Hypothesis-testing empirical

Require causal-role fields, study design, all hypotheses, all support decisions, and a model.

This includes RQ-organized empirical papers when they explicitly specify and estimate causal-role paths.

### Review

Focus on review scope, organizing framework, antecedents/outcomes, evidence pattern, gaps, and research agenda. Do not manufacture causal roles.

### Conceptual

Focus on focal constructs, theoretical lenses, propositions, conceptual relationships, boundary conditions, and model. Leave inapplicable role fields blank.

### Qualitative or exploratory

Focus on research questions, context, participants, data, analysis, themes/mechanisms, and contribution. Use role fields only if explicitly defined by the authors.

### Measurement development

Focus on construct definition, dimensions, item generation, validation samples, reliability, validity, and nomological evidence. Leave causal-role fields blank unless a separate focal causal model is explicitly specified and tested.

## Text-quality rules

- Repair PDF line breaks and ligatures before interpreting text.
- Reject broken words, running headers, page numbers, copyright notices, and incomplete OCR fragments.
- Do not treat result prose such as “H4 was supported” as a new hypothesis.
- Do not translate uncertainty into certainty.
- Do not describe correlation as causation.
- Separate authors' claims from the organizer's inference.

## Batch receipt

Report by collection:

- full Zotero collection path and key;
- mapped Notion category page and dedicated data source;
- total queued;
- batch target size, normally 5 for repair/reorganization batches unless the user explicitly permits a larger batch;
- full text verified;
- created;
- updated;
- duplicates;
- out of scope;
- unresolved for missing/unreadable evidence;
- failed the quality gate.

For repair and migration batches, also report:

- total records and unique Zotero keys after re-query;
- duplicate Zotero keys;
- role-field lint violations;
- nonempirical role-field violations;
- pages whose first block is not an image;
- pages missing the core-conclusion callout or source section;
- pages containing a raw-abstract section.

If an article belongs to multiple collections, list it under every mapped destination.

## Token-efficient Notion writing

- Fetch the schema, views, and current gold-standard page once per batch.
- Use batched Notion connector/API calls for properties and body content.
- Create pages without body text, upload the local model image as the first block through Notion Desktop, then append the verified body through the connector.
- Reserve desktop UI work for local image upload, property/view ordering, preview fit, and other settings unavailable through the connector.
- Re-fetch once after the batch and inspect individual pages only when verification reports a mismatch.
