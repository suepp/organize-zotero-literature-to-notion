---
name: organize-zotero-literature-to-notion
description: Read Zotero full text deeply and organize or repair Zotero literature in collection-specific Notion databases with evidence-backed variable roles, model-first pages, user-designated gold-page structure, generated model diagrams when no original model exists, and verified five-article repair batches. Use by default for every request to read, organize, classify, summarize, migrate, audit, repair, or sync Zotero literature or collections into Notion, including follow-ups that only say “整理 Zotero 文献/文集/库” when the Notion destination is already established. Use to preserve collection routing, original English constructs, independent/mediator/moderator/dependent roles, theories, designs, all original hypotheses, results, DOI and Zotero keys, conceptual models, or to repair low-quality batch pages. Do not use for Zotero-only imports, collection moves, citation exports, or library maintenance whose destination is not Notion; use the Zotero skill instead.
---

# Organize Zotero Literature To Notion

Prioritize correctness over throughput. Read each article as a research paper, not as metadata or an abstract. Use Zotero as the bibliographic/full-text source and the approved Notion page as the formatting and content authority.

This is the default workflow for all Zotero-to-Notion literature organization in this project. Do not improvise a lighter batch workflow merely because a later request is brief.

## Required references

Before extracting or writing any article, read:

- [references/gold-standard-page.md](references/gold-standard-page.md) for the mandatory page pattern and quality gate.
- [references/literature-schema.md](references/literature-schema.md) for field semantics and evidence requirements.
- [references/collection-routing.md](references/collection-routing.md) for the mandatory Zotero-to-Notion hierarchy mapping.

### Reference-page precedence

Fetch the formatting/content reference before extracting the batch. Apply authority in this order:

1. the latest page the user explicitly designates as the example for the current collection;
2. the latest verified page in the same destination database;
3. the generic gold-standard page in `references/gold-standard-page.md`.

A user-designated collection-specific example overrides generic wording or headings in this skill where they conflict. It does not override evidence integrity, source traceability, or the requirement that role fields contain constructs only.

Keep collection-specific page URLs, database IDs, Zotero keys, and routing details in a project-local manifest, never in the reusable skill. When the user supplies a gold-standard page, fetch and verify it at runtime and apply it only to the mapped destination.

## 1. Map Zotero collections to separate Notion destinations

1. Enumerate the requested Zotero root collection, all descendant collections, and every article's complete collection membership.
2. Fetch the corresponding Notion topic page, category pages, databases, schemas, views, select options, and the approved gold-standard page.
3. Build and verify a routing manifest with one row per Zotero collection path. Preserve the exact Zotero name and any approved Notion alias separately; never infer an alias by stripping numbers or translating:
   `Zotero collection key + full path → Notion category page → dedicated Notion data source`.
4. Use one dedicated Notion literature database for each collection that has direct article members. Keep empty collections as navigation/category pages and create their databases only when they first receive direct members.
5. Distinguish direct members from recursively inherited descendant items. Never write a child-collection article into a parent database unless Zotero metadata also lists the parent collection on that article.
6. Never send every article into one catch-all Notion database. A `主题` property or filtered view is supplemental metadata, not a substitute for separate collection databases.
7. Reuse an existing matching category page and data source when they exist. If they do not exist, prepare the missing structure before article pages are written.
8. For an article in multiple Zotero collections, preserve every membership by placing a complete record in every corresponding collection database. Deduplicate by DOI or normalized title only within each destination database; do not silently choose one collection.
9. Treat an existing catch-all database as legacy: stop routing new pages into it, but do not move, delete, or duplicate its old pages unless the user explicitly requests a migration or repair batch.

Do not write article pages until the routing manifest is complete and verified.

## 2. Build a read-only article queue

1. Resolve each article's bibliographic item, PDF/full text, DOI, Zotero key, and collection keys.
2. Detect duplicates within each destination database by DOI first, then normalized title.
3. Create a queue with status: ready, duplicate-in-destination, out of scope, missing full text, unreadable, or unrouted.

Do not create or update a page when the full text is unavailable, too corrupted to support accurate extraction, or has no verified destination. Report it as unresolved.

## 3. Work in bounded manifest-driven batches

- Process one approved sample first when creating a new destination or changing the template family.
- For repair or reorganization batches in an existing collection-specific Notion database, default to five articles per batch.
- After an approved stable workflow, eight articles may be used only when the user permits a larger batch and the PDFs are short, single-study, cleanly OCR'd, and model extraction is unambiguous.
- Never exceed ten articles in one batch.
- Keep each batch within one Zotero collection and one Notion destination database whenever possible. Split the queue instead of mixing destinations merely to reach the target batch size.
- Complete extraction, writing, and verification for the current batch before starting the next batch.
- For large collections, continue across batches or turns. Never shorten the workflow, paste raw extraction, or leave required fields unexamined merely to finish the collection in one run.
- Use subagents only when the user explicitly asks for delegation or parallel agents. Restrict any delegated unit to one article or independent read-only QA. Give every agent the same schema and gold standard, and validate centrally before any Notion write.

### Persistent batch manifest

Create or resume one compact local JSON manifest per collection and destination. Reuse it across turns so completed articles are not re-read or re-fetched.

Record at minimum:

- batch ID and target size;
- Zotero collection key and destination data-source ID;
- Zotero item key, DOI, normalized title, and local PDF path;
- Notion page ID or URL;
- local model-image path, source type (`original` or `generated`), and optional file hash;
- status for extraction, page write, image upload, and verification;
- failure reason and next retry action.

Use explicit statuses such as `queued`, `extracted`, `page_written`, `image_uploaded`, `verified`, `failed`, and `unresolved`. Update the manifest after every durable step. Treat it as execution state, not as a substitute for the article evidence sheet.

### Token-efficient execution path

Use a hybrid workflow by default:

1. Build the five-article repair queue and manifest once; do not rediscover the collection or destination for each article. Use smaller batches when evidence is ambiguous.
2. Read and extract locally from Zotero full text into one compact structured JSON batch artifact. Preserve article-specific evidence and page numbers, but do not repeatedly reopen the same PDF or UI.
3. Extract all original model figures locally in one pass. Generate a model only for manifest rows whose articles have no original conceptual model, using the user's latest gold page as the visual style reference.
4. Fetch the destination schema, view configuration, and one current gold-standard page once per batch.
5. Use the Notion connector/API in batched calls to create or update page properties and body content.
6. Use Notion Desktop only for the queued local model-image uploads and presentation settings the connector cannot control. Upload the whole batch consecutively rather than alternating between extraction, writing, and desktop work article by article.
7. Avoid per-field desktop editing, repeated full accessibility-tree dumps, repeated whole-database scans, and repeated page fetches.
8. When building a new page, create its properties first with no body content, upload the model image as the first block, and append the verified body through the connector afterward.
9. Re-fetch the current batch once. Inspect only rows whose first block, properties, parent, or image validation failed or remained ambiguous.
10. On a later repair request, start from the manifest and the affected page IDs. Do not rescan the collection or reread full text unless the source image or evidence is genuinely missing.

If the connector is unavailable or quota-limited, fall back to the desktop workflow without weakening the evidence or layout requirements.

## 4. Read the full article and build an evidence sheet

Read at minimum:

- title, abstract, and introduction;
- theory development and construct definitions;
- all hypotheses or propositions;
- conceptual model figures and captions;
- methods for every study;
- results for every hypothesis or research question;
- discussion, contribution, limitations, and boundary conditions.

Before writing to Notion, build an internal evidence sheet containing:

- exact construct name and assigned role;
- exact article type and whether causal-role fields are applicable;
- hypothesized path or proposition;
- study/sample/design;
- support status and result;
- source section and page number;
- uncertainty or conflict.

Do not use the abstract alone as the page content. Do not infer a variable role from keyword proximity.

Treat existing Notion properties, old manifests, Zotero notes, prior AI summaries, and previous batch output as unverified leads, not as evidence. During a repair, do not copy a legacy role field into the new evidence sheet. Reconstruct it independently from the paper, then compare the result with the old page only to identify what must be corrected.

## 5. Classify the article type before applying a template

### Hypothesis-testing empirical article

Extract independent, mediator, moderator, and dependent variables as concise construct names. Record all original hypotheses and match each to its tested result.

An empirical paper may be organized around research questions instead of numbered hypotheses and still estimate an explicit predictor, mediation, moderation, or outcome model. Classify roles from the model actually specified and tested; do not blank the role fields merely because the article has no H1–Hn labels.

### Review or conceptual article

Do not invent independent/mediator/moderator/dependent variables when the paper does not assign those causal roles. Use theoretical framework, focal constructs, propositions, conceptual relationships, organizing dimensions, and research agenda in the page body. Leave inapplicable database role fields blank.

### Qualitative or exploratory article

Record research questions, setting, participants, data sources, analytic approach, themes/mechanisms, and conclusions. Use causal-role fields only when the authors explicitly specify those roles.

### Measurement-development article

Leave causal-role fields blank when the paper develops or validates a scale without assigning focal predictor, mediator, moderator, and outcome roles. Record dimensions, validation samples, reliability/validity evidence, and nomological tests in the page body. A correlate used only for validity evidence does not automatically become an independent or dependent variable.

Determine method from the actual methods section. Never label a conceptual paper as survey, experiment, or qualitative research because those words appear in cited literature or future research.

## 6. Populate database fields correctly

### Mandatory role-extraction protocol

Before populating `自变量`, `中介变量`, `调节变量`, or `因变量`:

1. classify the article type and decide whether causal-role fields apply;
2. identify the authors' focal model from the conceptual figure, theory/hypothesis development, methods, and tested model;
3. create one evidence row per construct role with the exact construct wording, role, study/path qualifier when needed, and source section/page;
4. resolve discrepancies across studies explicitly—a construct can have different roles in different studies;
5. populate the property only after every listed construct has a full-text evidence row.

Do not assign roles from title/abstract keyword proximity, statistical-table column position, citation context, or an old Notion property. Do not infer a mediator from a mere process explanation, a moderator from a subgroup comparison, or an outcome from any measured correlate.

- `自变量`, `中介变量`, `调节变量`, and `因变量` contain concise construct names only.
- Preserve each construct exactly as written in the article, including the original English wording, capitalization, hyphenation, en dashes, and established abbreviation. Do not force-translate construct names into Chinese.
- When a construct is difficult to understand, retain the original English first and add a short Chinese explanation in parentheses; never replace or hide the English term.
- A short parenthetical may identify the exact moderated path or study-specific role. Use a study/path phrase, not a hypothesis label or result.
- Never paste hypotheses, coefficients, result paragraphs, abstracts, OCR fragments, or duplicated content into role fields.
- Keep original hypothesis wording and empirical support in separate page-body sections.
- Use exact database property names and valid select options.
- Do not force a theory or method into an existing option when it changes the paper's meaning.

### Role-field lint before writing

Reject and re-extract any role field that contains:

- a hypothesis label or sentence (`Hypothesis`, `H1`, `H2a`, and similar);
- support language or statistical output (`supported`, `not supported`, `β`, `p <`, confidence intervals, and similar);
- an abstract, copied sentence, newline-delimited paragraph, or causal-result narration;
- PDF/OCR furniture such as `Downloaded from`, copyright text, journal headers, page numbers, URLs, or broken fragments.

Long values are not automatically wrong, but any role field over 200 characters requires manual construct-by-construct review. Hypothesis labels and support status belong only in the page body.

Examples:

- 自变量：`Workplace Age Discrimination`
- 中介变量：`Threat Appraisals; Challenge Appraisals`
- 调节变量：`Personal Values Affirmation Intervention（调节 Workplace Age Discrimination → Appraisals）`
- 因变量：`Somatic Complaints; Emotional Exhaustion; Task Performance`

## 7. Put the model image first

The first non-empty body block must be the original PDF model figure when one exists; otherwise, create an evidence-backed generated conceptual model or research-framework figure that represents only relationships or organizing dimensions explicitly stated by the authors. When the user asks for a model even though the article lacks one, draw it from the original hypotheses/propositions/research questions and label it as reconstructed from the text.

Do not add a `理论模型` heading. Nothing may appear before the image—not a heading, summary, callout, metadata paragraph, table of contents, quotation, or introduction. This ordering lets the gallery preview show the model directly.

After the image, follow the approved example exactly:

1. model explanation only when needed to prevent ambiguity, especially when the figure is generated from hypotheses rather than copied from the paper;
2. blue callout with one evidence-backed core conclusion, matching the user's latest gold page in concision and tone;
3. `## 研究设计`;
4. `## 原始假设与支持情况` for hypothesis-testing papers, or the appropriate propositions/research-questions section for other article types;
5. `## 主要结果`, separated from original hypotheses;
6. `## 理论贡献` and `## 局限` when supported and useful;
7. `## 来源` with DOI and Zotero key.

Write a concise Chinese synthesis rather than copying the abstract repeatedly. Adapt section labels only when the article type requires it. Do not add `## 摘要原文` or paste the raw abstract into the finished page.

## 8. Reproduce the approved Notion layout

Fetch the current destination page, database, data source, views, and one finished article page before creating or repairing a batch. Treat the user's latest manual layout as authoritative.

- Place one inline literature database directly on the collection/category page. Do not insert an intermediate wrapper page.
- Keep a table view as the first/default view and add a gallery view named `模型画廊`.
- Use a filled, single-column property panel on article pages rather than splitting the properties into left/right or quarter-width groups.
- In the single-article page property panel, use this exact order:
  `年份 → 主题 → 期刊 → 作者 → 自变量 → 调节变量 → 中介变量 → 因变量 → 理论 → 方法 → note → Zotero Key`.
- In `模型画廊`, show properties in this exact order:
  `Name → 年份 → 期刊 → 理论 → 方法 → note`.
- Set the gallery card preview to the first page-content block (`page_content_first`), which must be the model image.
- Set the preview to fit the complete image without cropping (`coverAspect: contain` / UI `适应媒体`).
- Use medium gallery cards and the standard list-style card layout. Keep other user-adjusted view settings when reusing a database. For a new database, use the destination gold standard as the layout source rather than guessing.
- When the connector cannot set page-property order or preview fitting, use the Notion UI to apply those presentation settings, then fetch the database again and verify them.

Do not use an empty file property merely to power the gallery. The model belongs in the first body block.

## 9. Handle models and OCR safely

- Use the original conceptual model figure when it exists and crop only the model area.
- A source-image crop must contain only the conceptual/hypothesized model and its indispensable figure labels. Exclude captions, surrounding paragraphs, tables, unrelated panels, results diagrams, interaction plots, and page furniture.
- Do not substitute a regenerated diagram for visual consistency.
- Generate a model or research-framework figure only when the paper has no original conceptual model and the authors provide explicit relationships, propositions, process stages, themes, or organizing dimensions.
- Label a generated figure `根据原文整理` and distinguish causal paths from non-causal organizing relationships.
- Never invent causal arrows for reviews, conceptual essays, or qualitative studies. If the source cannot support a faithful model or framework figure, keep the article unresolved instead of fabricating one.
- Include every original hypothesized relationship, not only supported paths.
- When generating a model, label every original hypothesized path with the paper's original hypothesis number and direction. Never draw only the final supported model.
- Do not confuse conceptual models with result path diagrams, interaction plots, tables, or unrelated figures.
- Verify the first rendered body block is the model figure and that it is the only image selected for the gallery preview. If the image cannot be embedded or displayed, fail the quality gate rather than moving the model later.
- Accept hypothesis labels only from the paper's hypothesis/proposition development or an authoritative model/table.
- Reject OCR artifacts, broken ligatures, page headers, incomplete sentences, and result prose misread as hypotheses.

## 10. Apply the quality gate before writing

Do not write or update the Notion page unless:

- its complete Zotero collection membership is known;
- every destination database is mapped to the correct Zotero collection path;
- no catch-all database is being used in place of collection-specific databases;
- every applicable role field contains only correct construct names;
- every role-field construct has its own full-text evidence row and was not inherited from an unverified legacy page;
- role fields pass the hypothesis/result/OCR lint with zero violations;
- every construct name preserves the article's original English wording, with Chinese used only as an optional explanation;
- every construct role is supported by full-text evidence;
- method and article type match the paper;
- all original hypotheses/propositions are complete and correctly numbered;
- results are mapped separately to hypotheses and studies;
- study counts, analytic samples, designs, and directions are verified;
- the model is faithful and correctly cropped or generated;
- the faithful model/framework image will be the first non-empty body block and no `理论模型` heading will precede it;
- the article property panel and table/gallery views match the approved order and preview behavior;
- the Chinese synthesis is coherent, non-duplicative, and traceable;
- DOI, Zotero key, and duplicate check pass.

If any mandatory check fails, keep the article in the unresolved queue rather than publishing a partial page.

## 11. Verify after writing

1. Re-fetch every created or updated Notion page in one bounded batch call when supported.
2. Confirm the page's parent data source matches the routing manifest and the article's Zotero collection membership.
3. Confirm the first non-empty body block is the faithful model/framework image and `## 理论模型` is absent.
4. Compare properties and body against the evidence sheet and gold standard.
5. Confirm every role-field construct matches the article's original English and evidence row; run the role-field lint and require zero hypothesis, result, coefficient, abstract, or OCR fragments.
6. Confirm reviews, conceptual articles, qualitative articles, and measurement-development articles have blank causal-role fields unless the authors explicitly specify and test those roles; separately confirm that RQ-organized empirical models were not blanked merely for lacking numbered hypotheses.
7. Confirm every original hypothesized path appears in the body and, for generated models, in the figure.
8. Confirm the filled single-column property panel, property order, inline table, gallery display properties, medium card size, `page_content_first` preview, and `contain` image fit.
9. Confirm the first block is an image, the blue core-conclusion callout and source section exist, and no raw-abstract section remains.
10. Independently spot-check at least one article per batch; check every article when the batch has three or fewer.
11. For a repair or migration, re-query the entire destination database—not only edited rows—and report record count, unique Zotero-key count, duplicate count, role-lint violations, nonempirical role-field violations, first-block-image failures, and missing-source failures.
12. Persist final verification status and any failed checks to the batch manifest. Retry only failed rows; do not repeat successful reads, uploads, or page checks.

Do not describe a batch as complete when pages remain shallow, unverified, or missing applicable variable roles.
