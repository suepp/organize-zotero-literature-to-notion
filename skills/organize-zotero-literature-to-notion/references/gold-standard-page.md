# Approved literature page pattern

## Authority and language

Apply latest explicit requirements, then the current approved same-collection sample, then this default. Older samples cannot override newer preferences. Keep private IDs, sample links and paths in a project-local manifest, outside this reusable skill. Fetch sample/schema/views at runtime when available; do not require users to restate encoded preferences.

Use the article's language throughout the body, headings and figure labels. Do not append Chinese translations or bilingual heading glosses for non-Chinese papers. Only `note` uses compressed Chinese with each mentioned English variable as `中文名称（Exact English Name）`. Existing Chinese schema/view labels are unaffected.

Keep all claims traceable. Preserve exact source wording for abstract, hypotheses, definitions and displayed items. Verify PDF line-wrap/encoding cleanup against the source; do not silently correct substantive wording.

## Ordered empirical template

Use source-language equivalents of the English headings below for non-English papers. Never publish placeholders.

```markdown
<image source="[STABLE_NOTION_IMAGE_SOURCE]" />

<callout icon="💡" color="blue_bg">
<b>Key findings:</b> [Short original-language finding, preferably source wording.]
</callout>

## Abstract

[Complete verbatim original abstract.]

## Theoretical foundation and hypotheses

### Overarching theoretical foundation

[Brief core theory, role in the whole model, and source locator.]

### H1

<quote>
[Exact complete original H1 statement.]
</quote>

<b>Rationale:</b> [Concise author-grounded theoretical reasoning and locator.]

[Repeat for all original hypotheses/subparts.]

## Research design

### Study 1: [Actual design]

<b>Design and setting.</b> [Key design/context/timing/manipulation/data source.]

<b>Sample.</b> [Analytic N and essential population.]

[Repeat per actual study, not per survey wave.]

## Construct definitions and scale items

### [Exact construct name]

<b>Definition:</b>

<quote>
[Explicit definition sentence from this paper, unchanged.]
</quote>

Source: [Section/page.]

<toggle>
Scale items — [Scale citation]

1. [Exact item.]
2. [Exact item.]

Source: [Section/appendix/page.]
</toggle>

[Repeat only for supplied definitions/items; retain dimensions/reverse coding.]

## Hypothesis support

| Hypothesis | Support |
| --- | --- |
| H1 | [Supported / not supported / partial / mixed / not tested; essential study/condition distinction.] |

## Theoretical contributions

1. <b>[Substantive contribution label].</b> [Distilled complete first contribution and locator.]
2. <b>[Substantive contribution label].</b> [Distilled complete second contribution and locator.]

[Continue for every author-stated contribution.]

## Source

[Bibliographic citation and DOI.]
Zotero key: [ITEM_KEY].
[Concise section/page locators.]
```

The abstract is deliberately included verbatim. Do not apply older rules prohibiting original abstracts or requiring Chinese core conclusions.

## Theory, exact excerpts and support

- Only overarching core theory/theories belong in `理论`; auxiliary perspectives belong in the relevant rationale.
- Reproduce hypotheses exactly, including original labels/subparts, direction and qualifiers. Do not translate, compress, merge or attach results inside the quote.
- Give brief separate rationale paragraphs, not long theory essays.
- Quote explicit definitions, never definitions assembled from dispersed discussion.
- List only supplied scale items; distinguish examples from complete scales, short/full forms and versions across studies. Preserve item wording, dimensions/order, anchors and reverse coding. Expandable blocks keep the page readable; controls can be grouped separately.
- Keep results separate: report qualitative support decisions and essential conditions/direction differences. Verify statistical evidence internally; omit numeric result tables and reliability/fit output. Essential sample N can remain in methods; direct excerpts remain unchanged.
- Do not infer a group difference merely from one significant conditional estimate and one nonsignificant estimate; check the actual difference test.

## Complete theoretical contributions

Read the entire contribution discussion. Record each original `First/Second/.../Last` group and substantive subpoints internally; distill each group into a numbered entry. Use the fuller discussion grouping when the introduction groups differently, without losing contributions.

Explain what each contribution adds/changes in the literature, not just a topic label. Mark broader-population extensions as theoretical if untested. Do not add organizer ideas or project applications.

Do not append Limitations and future research, Practical implications, statistical audit notes or project-inspiration sections by default. Read those source sections internally so retained claims remain accurate.

## Article-type adaptations

- **RQ empirical:** retain actual questions, explicit model roles, concise studies and main answers; do not manufacture hypotheses.
- **Review:** briefly present review scope/method, original framework, synthesis and every contribution; no invented participant samples, causal roles or support tests.
- **Conceptual:** retain verbatim propositions/relations and short rationale; mark as proposed rather than empirically supported.
- **Qualitative:** briefly present setting, participants/data/analysis, actual RQs and author-grounded themes; frameworks need not be causal.
- **Measurement development:** retain explicit definition, dimensions/items, brief validation-study descriptions and qualitative validation outcomes, without routine statistical tables.

Keep model → core finding → original abstract → adapted body → contributions → source. Omit source-absent sections rather than fabricate content.

## Model and layout

Use original conceptual model first and crop only the model/indispensable labels. Without one, draw precise black-and-white boxes/arrows including every source-stated path/number/direction; place moderators on their conditioned paths and briefly label reconstruction in the source language. Do not invent causal arrows for organizing frameworks. No detailed model explanation below the image.

Preserve inline databases, table default, medium `模型画廊`, first-block preview and `contain` image fit. Article properties use one filled column: `年份 → 主题 → 期刊 → 作者 → 自变量 → 调节变量 → 中介变量 → 因变量 → 理论 → 方法 → note → Zotero Key`. Gallery shows `Name → 年份 → 期刊 → 理论 → 方法 → note`.
