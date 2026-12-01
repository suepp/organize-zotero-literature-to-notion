---
name: organize-zotero-literature-to-notion
description: Read Zotero full text and organize or repair collection-specific Notion literature pages with original model figures, original-language findings and verbatim abstracts, verbatim hypotheses and definitions/items, concise studies and support decisions, complete distilled theoretical contributions, core-theory properties, and a compact Chinese note with original English construct names. Use by default for requests to read, organize, classify, summarize, migrate, audit, repair, or sync Zotero literature into Notion, including brief continuation requests when the destination is established. Preserve routing, source traceability and batches of at most five. Do not use for Zotero-only maintenance or citation exports.
---

# Organize Zotero Literature To Notion

Read each paper in full. Prioritize accuracy over throughput. Apply this complete workflow even when the user only says “continue.” Do not treat prior AI summaries or existing Notion fields as verified evidence.

## Required references and precedence

Read before extracting or writing:

- [gold-standard-page.md](references/gold-standard-page.md): body order, language, models, concise presentation and adaptations.
- [literature-schema.md](references/literature-schema.md): exact-source extraction, properties, core theories, evidence and validation.
- [collection-routing.md](references/collection-routing.md): collection membership and dedicated destinations.

Apply the latest explicit user requirements first, then the current approved same-collection sample, then these defaults. An older sample must not reintroduce translated body text, omitted abstracts, processed hypotheses, detailed statistics or unwanted closing sections.

Keep private sample URLs, collection/library/item IDs, local paths and routing in a project-local manifest, never in this reusable skill. Fetch the current sample at runtime when available; these defaults remain executable without it. Do not require the user to restate preferences already encoded here.

## 1. Route and queue accurately

1. Resolve the requested Zotero root/descendants, direct memberships, bibliography and readable full text.
2. Fetch categories, data sources, schema, views, current options and sample. Map exact collection paths/keys to verified categories and dedicated databases.
3. Mirror empty parents as navigation; for each collection with direct articles, use one owned inline literature database in the category page body. A theme tag or filtered catch-all view is not a dedicated destination.
4. Preserve every membership within the requested scope; deduplicate within each destination by Zotero key, DOI and normalized title. Reuse existing pages for repairs.
5. Do not delete, move or duplicate unrelated legacy pages. Do not infer aliases by translating or stripping name prefixes.

Skip missing or unreadable full texts and record the reason; never create abstract-only literature notes. Do not initiate downloads or third-party requests unless the user requests full-text acquisition. Never publish an unrouted article.

## 2. Work in verified batches of at most five

- Use at most five articles per batch; reduce for complex or uncertain evidence.
- Finish reading, writing and verification before the next batch. Continue already-authorized batches without requiring repeated “continue” messages.
- Use an approved sample when introducing a new template family.
- Use subagents only when the user explicitly requests delegation; validate evidence centrally before writing.
- Maintain a project-local manifest: routing, key/DOI/title, PDF/text paths, page ID, model path/source, core/auxiliary theory classification, pending options, extraction/write/upload/verification status, failure and next action.
- Persist state after each durable write. Record new page IDs immediately; retry failed steps without recreating successful pages.

Extract locally once and fetch shared schema/views/sample once per batch. Prefer supported connector uploads and targeted page edits; use UI only for unavailable capabilities. Do not shorten full-text reading for throughput.

## 3. Read fully and build evidence

Read introduction, theory/definitions, every hypothesis/proposition/RQ, model, every study's methods/results, discussion and contributions. Read limitations internally to avoid overstating findings even though the published note omits that section.

Record source passages and section/page locations for article type, studies, analytic samples, exact constructs/roles, complete abstract, every hypothesis, explicit definitions and supplied scale items, core versus auxiliary theories, support decisions, each author-stated contribution and model relation. Record contradictions and uncertainty internally.

Verify statistics internally when needed; do not automatically display coefficients, intervals, reliability, fit or attrition calculations.

Classify before assigning roles:

- **Hypothesis-testing empirical:** identify actual predictor/mediator/moderator/outcome roles; retain every hypothesis verbatim and support separately.
- **RQ-based empirical:** determine roles from the explicitly estimated model, not hypothesis numbering.
- **Review/conceptual:** retain frameworks/propositions; never invent causal roles or empirical support.
- **Qualitative:** describe actual questions, setting/data and themes; leave inapplicable roles blank.
- **Measurement development:** retain definitions, dimensions/items and concise validation outcomes; validity correlates are not automatically focal causal variables.

## 4. Apply the language and note contract

- Use the article's original language for the entire body, headings, construct names and figure labels. English papers receive English bodies; Chinese papers receive Chinese bodies. Do not append Chinese translations or bilingual body headings to non-Chinese papers.
- Preserve source terminology. Prefer author wording for the core finding; keep all paraphrases concise, faithful and traceable. Do not add personal theoretical extensions or project ideas.
- Make `note` a compressed Chinese statement of the main conclusion/central argument, normally one or two short sentences. Omit routine design and statistical detail.
- For each mentioned English-language variable use `中文变量名（Exact Original English Construct Name）`. Avoid repeated mentions/parentheses. Do not invent English names when the source supplies none.
- Preserve direction, nonlinearity and meaningful support conditions. Do not turn association into causation or an untested proposition into a result.

## 5. Fill properties and classify theories

Use exact property names, verified bibliography and author order. Role fields contain original construct names only, optionally a short source-language study/path qualifier. Reject hypothesis sentences, statistics, summaries, translated glosses and OCR fragments.

Separate theory levels using the authors' framing and actual use:

1. **Overarching core theory:** organizes/explains the whole model or central argument. Enter only these in `理论`; allow multiple genuinely integrated core theories.
2. **Auxiliary theory/perspective:** supports a particular hypothesis, context or future extension. Explain briefly in the relevant rationale; do not tag it merely because cited.

Leave `理论` blank if no overarching theory is identifiable. Do not mistake a construct definition or research stream for a theory.

The user authorizes adding missing accurate **core-theory and journal options** without another confirmation. Fetch schema, check equivalence, append only necessary accurate options while preserving every existing option, verify, then assign. Never select an inaccurate near-match. If API limits prevent safe addition, try a supported non-destructive UI alternative; if blocked, record the exact pending value and report honestly. Do not trim existing options or claim a failed addition succeeded.

## 6. Produce the approved page

Use this order, with source-language headings:

1. **Model image first:** original conceptual figure when available; otherwise a precise black-and-white box/arrow model or noncausal framework supported by the text. Nothing precedes it. No detailed explanation below it.
2. **Core finding:** short source-language blue callout, preferably original wording, with a concise locator when useful.
3. **Abstract:** full original abstract verbatim, retaining structured subheadings. Normalize verified PDF line wrapping only; do not translate, summarize or create a missing abstract.
4. **Theoretical foundation and hypotheses:** briefly identify the overarching theory. Reproduce every original hypothesis exactly, preserving numbering/subparts, qualifiers and direction. Add a short separate rationale for each, explaining how the authors use a theory/perspective, with source location. Keep support decisions outside quotations.
5. **Research design:** introduce each actual study briefly using `Design and setting` and `Sample`: design/context, essential timing/manipulation and analytic sample. Waves are not independent studies. Omit demographic breakdowns, recruitment-flow detail and analysis recipes.
6. **Construct definitions and scale items:** quote explicit definitions and provided items verbatim, with scale citations/pages. Preserve dimensions, item order, stems/response anchors and reverse-coding information where supplied. Use expandable blocks for items/controls. Do not invent a definition or import missing items from another source as if this paper supplied them.
7. **Hypothesis support:** supported/not supported/partial/mixed/not tested, by study when needed. Retain necessary conditions and reversed directions without coefficients, p-values, confidence intervals, alphas or fit indices. Essential N remains in methods; numbers inside verbatim excerpts remain unchanged.
8. **Theoretical contributions:** distill every author-stated contribution separately, preserving original ordinal groups and substantive subpoints. Identify untested extensions as theoretical. Do not substitute vague topic labels or organizer insights.
9. **Source:** citation, DOI, Zotero key and concise locators.

Do not append Limitations and future research, Practical implications, statistical appendices, project-inspiration or organizer-commentary sections by default. Keep necessary qualifications near the retained finding/contribution. Adapt hypotheses/method/support sections for the article type, without forcing an empirical template.

## 7. Keep models and layout faithful

- Crop original conceptual figures tightly; omit surrounding prose, captions, tables, page furniture and unrelated panels. Do not substitute interaction plots, measurement/result diagrams or regenerated images when an original conceptual model exists.
- Reconstruct with standard precise drawing tools: black-and-white rectangular boxes/arrows, source-language labels and every original hypothesized path/number/direction, including unsupported paths. Put moderators on the conditioned path. Briefly mark reconstruction in the source language, e.g. `Reconstructed from the article`, within the figure/caption, without an explanatory essay.
- Represent organizing relationships noncausally for review/qualitative frameworks. If no faithful figure is supported, leave unresolved rather than invent arrows.
- Use stable Notion-hosted media and verify rendering. A placeholder/failed upload is not a completed model.
- Keep exactly one native inline literature database in the category page body. It owns the collection's data source and contains both the `文献表` and `模型画廊` views. Use `文献表` first by default. Keep gallery previews on the first block with `contain` full-image fit, and match the approved reference's card size and layout.
- Verify the category body contains one owned database with `inline="true"`. A full-page database paired with an embedded linked view creates a separate entry and does not satisfy this layout. If a connector creates a full-page database, convert that same database to inline and verify the result. Do not add a linked duplicate, simple table, or separate article subpages. Article notes are rows in the inline database.
- To correct an existing category, preserve article page IDs and contents, move any stand-alone article pages into the owned data source, then remove only redundant blocks the user has authorized removing. Re-fetch the category, the views, and a sample row to confirm the final layout.
- Keep filled single-column article properties: `年份 → 主题 → 期刊 → 作者 → 自变量 → 调节变量 → 中介变量 → 因变量 → 理论 → 方法 → note → Zotero Key`.
- Gallery properties: `Name → 年份 → 期刊 → 理论 → 方法 → note`. Existing Chinese schema/view labels are user-owned navigation, not translated article content.

## 8. Validate and persist

Before writing, require verified full text/routing, independently supported roles, faithful model, exact original abstract/hypotheses/definitions/items, accurate theory levels and all contributions.

Re-read saved pages against payload and evidence:

- correct parent, unique key, no duplicate page;
- faithful rendering as first block, no detailed prose below model;
- original-language body/headings, no added Chinese translations;
- compressed Chinese note with exact English variables in parentheses;
- complete verbatim abstract and hypotheses/definitions/items after source-verified line-wrap normalization; no silent substantive corrections;
- core-theory-only property, accurate journal, non-destructive option additions or honest pending status;
- compact studies, construct-only fields, complete qualitative support decisions and every contribution;
- no statistical dump or unwanted closing sections;
- correct properties/gallery, retained citation/DOI/key.

Reject role fields with hypothesis labels, support prose, coefficients, intervals, paragraphs or OCR furniture; manually inspect long construct lists. For repairs, reconcile full scoped coverage/unique keys with earlier verified audits. Report actual created/updated/skipped/pending counts briefly. Do not call partial writes, missing media or pending metadata fully complete. Persist evidence and execution state so later turns resume without rediscovery.
