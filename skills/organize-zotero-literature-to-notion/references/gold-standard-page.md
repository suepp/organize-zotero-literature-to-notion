# Gold-standard Notion page

## Authority and precedence

If the user explicitly supplies a reference page for the current collection, that page is the direct authority for that collection. Fetch it first. Authority order is:

1. latest user-designated page for the current collection;
2. latest verified page in the same destination database;
3. the generic example below.

A collection-specific reference may change headings, section order, or synthesis style. It never permits unsupported content or prose in variable-role properties.

Do not hard-code a user's category page, database ID, article URL, collection path, or Zotero key in this reusable reference. Fetch the user-designated page, destination database, views, and one verified sample again before each new collection batch because the user may improve them.

Record project-local configuration in a manifest:

```text
Zotero collection path: [COLLECTION_PATH]
Zotero collection key: [COLLECTION_KEY]
Notion category page: [CATEGORY_PAGE_URL]
Notion data source: [DATA_SOURCE_ID]
Current gold-standard article: [ARTICLE_PAGE_URL]
Verified role-extraction sample: [OPTIONAL_ARTICLE_PAGE_URL]
```

Keep this mapping outside the reusable skill. A current same-database example controls body structure, page rhythm, synthesis density, and model-diagram style. A separate verified article may be used to cross-check construct-only variable fields, but an older example must not override the current layout standard.

## Property pattern

The page demonstrates the required separation:

- 自变量: `Workplace Age Discrimination`
- 中介变量: `Threat Appraisals; Challenge Appraisals`
- 调节变量: `Personal Values Affirmation Intervention（调节 Age Discrimination → Threat / Challenge Appraisals）`
- 因变量: `Somatic Complaints; Emotional Exhaustion; Task Performance`

Role fields name constructs. They do not store H1–H8 text, coefficients, result prose, or the abstract.

Preserve construct names exactly as written in the article. Keep the original English, capitalization, hyphenation, en dashes, and abbreviation. A difficult construct may add a short Chinese explanation in parentheses, but the English must remain.

The `note` field provides a compact Chinese synthesis that distinguishes the complete original model from the ultimately supported paths.

## Mandatory body pattern for hypothesis-testing articles

The first non-empty body block must be the model image or an explicitly labeled evidence-backed research-framework figure. Nothing may precede it, and there is no `理论模型` heading.

```markdown
[原 PDF 模型图；无原图时生成完整模型，并在图中标注“根据原文假设整理”]

<callout icon="💡" color="blue_bg">
	**核心结论：**[一段准确、简洁、有全文依据的中文结论]
</callout>

## 研究设计
- [研究数量、设计、情境和总样本]
- [逐项 Study 的时间结构与分析样本]
- [关键操作、测量或数据来源]

## 原始假设与支持情况
- **H1：**[论文原始假设] — [支持情况]
- ...
> 注：以上为论文提出的完整原假设模型，不以最终显著性筛选路径。

## 主要结果
- [主要支持结果]
- [未支持、相反或边界结果]

## 理论贡献
- [限作者明确提出且有全文依据的贡献]

## 局限
- [限作者明确提出或可直接从设计证据核验的边界]

## 来源
[DOI]
Zotero item key: `[KEY]`
```

## Mandatory page and view layout

The single-article property panel uses this exact order:

1. 年份
2. 主题
3. 期刊
4. 作者
5. 自变量
6. 调节变量
7. 中介变量
8. 因变量
9. 理论
10. 方法
11. note
12. Zotero Key

Use the filled, single-column property layout. Do not split the property panel into left/right or quarter-width groups.

The collection page contains the literature database inline. Keep a table as the first/default view and a gallery named `模型画廊`.

The gallery must:

- preview the first page-content block (`page_content_first`);
- fit the entire model image without cropping (`coverAspect: contain` / `适应媒体`);
- show only `Name`, `年份`, `期刊`, `理论`, `方法`, and `note`, in that order;
- use medium cards and the standard list-style card layout;
- preserve the user's other manual view adjustments.

## Required quality

The gold standard is not merely visual. A matching page must also:

- reflect a real reading of the full article;
- separate construct roles correctly;
- identify every study and analytic sample accurately;
- preserve all original hypotheses;
- preserve the original English wording of every construct instead of forcing Chinese translations;
- separate hypotheses from results;
- distinguish supported and unsupported paths;
- use the paper's original conceptual model when available;
- crop only the conceptual model itself, excluding captions, surrounding prose, tables, unrelated panels, result diagrams, and interaction plots;
- generate a model only when the paper has no original model, and include every original hypothesized path rather than only supported paths;
- when generating a model, follow the user's same-database visual pattern: simple boxes/arrows, original construct wording, hypothesis labels where available, moderators placed on the path they condition, and a visible `根据原文假设整理` label;
- show the model image as the first body block without a redundant heading;
- reproduce the approved property order and table/gallery presentation;
- avoid abstract repetition and raw extraction dumps;
- omit `摘要原文` sections and raw abstract pastes;
- remain traceable to DOI, Zotero key, and page-level evidence.

## Collection placement

This page is the content and visual gold standard, but its current parent database is not a license to place every article in the broader topic into that one database.

A verified sample article may belong to two Zotero collections:

- `Research / Topic A`
- `Research / Topic B`

Under the routing rule, a gold-standard-quality record belongs in each corresponding dedicated Notion database. The page style is shared; the destination database is determined by Zotero collection membership.

A shared catch-all literature table is a legacy destination. Do not add new records to it once the collection-specific routing structure is available, and do not migrate or delete its old records without a separately authorized repair task.

## Adaptation

For reviews, conceptual papers, and qualitative studies, preserve the same concise style and evidence standard but replace irrelevant hypothesis sections with:

- review scope and organizing framework;
- propositions and conceptual relationships;
- research questions, setting, data, analysis, and themes.

Never force a non-empirical paper into the empirical template.
