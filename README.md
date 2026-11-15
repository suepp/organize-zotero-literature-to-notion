# Organize Zotero Literature to Notion

An evidence-first agent skill for reading Zotero full text and organizing or repairing literature records in collection-specific Notion databases. It preserves collection routing, original constructs, causal-variable roles, theories, designs, hypotheses, results, source traceability, and conceptual models.

## Default output

The approved default is a concise source-language page, without added translations. In order:

1. Original conceptual model first; otherwise a text-grounded black-and-white box-and-arrow model, briefly labeled as reconstructed.
2. Short original-language core finding in a blue callout, followed by the complete verbatim abstract.
3. Core theoretical foundation, every hypothesis verbatim, and a short separate rationale for each.
4. A compact design/setting and sample description for each study.
5. Explicit construct definitions and supplied scale items verbatim, with expandable item lists.
6. Hypothesis support decisions with necessary study/condition distinctions, without detailed statistical tables.
7. Every author-stated theoretical contribution, separately distilled, followed by sources.

Only `note` uses Chinese for non-Chinese papers: a compressed takeaway with each mentioned English variable formatted as `中文变量名（Exact English Construct Name）`. The theory property contains overarching core theories only. Missing accurate core-theory and journal options may be added while preserving existing options. Limitations, future research and practical implications are omitted by default. Missing full texts are skipped. Batches contain at most five papers.

## Contents

The installable skill is in `skills/organize-zotero-literature-to-notion/`. It includes:

- the end-to-end workflow in `SKILL.md`;
- a literature evidence and property schema;
- collection-routing rules;
- a generic gold-standard page pattern.

Public files intentionally contain no private Notion URLs, database IDs, Zotero library keys, article keys, or collection names. Keep those values in a project-local manifest.

## Requirements

- Codex or another agent host that supports the Agent Skills format
- Access to the user's Zotero library and indexed full text
- An authorized Notion connector or equivalent API access
- Notion Desktop when local model-image uploads or unsupported view settings are required
- A precise diagram-drawing workflow when a paper has no original conceptual model

## Install

Ask Codex to use `$skill-installer` with:

```text
https://github.com/suepp/organize-zotero-literature-to-notion/tree/main/skills/organize-zotero-literature-to-notion
```

For manual installation, copy `skills/organize-zotero-literature-to-notion` into the personal-skills location supported by your host. Refresh or reopen the Skills page if a verified installation is not yet shown.

## Use

Invoke `$organize-zotero-literature-to-notion` and provide the Zotero collection, Notion destination, and a verified example page when available. Start with one sample for a new layout, then work in bounded batches. Never store private workspace identifiers in the reusable skill.

## 中文说明

这是一个以全文证据为基础的 Agent Skill，用于深入阅读 Zotero 文献，并将文献整理或修复到按 collection 区分的 Notion 数据库。它强调 collection 路由、原始英文构念、变量角色、理论、研究设计、全部假设和结果、来源追踪以及概念模型的准确性。

可安装的 skill 位于 `skills/organize-zotero-literature-to-notion/`。公共仓库已排除真实 Notion 页面、数据库 ID、Zotero library/collection/item key 和私人 collection 名称。使用者应将这些信息保存在项目本地清单中。

使用前需要：

- 支持 Agent Skills 的 Codex 或其他 agent；
- 可访问的 Zotero 文献库和全文；
- 已授权的 Notion connector 或同等 API；
- 必要时使用 Notion Desktop 上传本地模型图片或调整连接器无法设置的视图；
- 论文没有原始概念模型时可用的精确绘图工作流。

安装后调用 `$organize-zotero-literature-to-notion`，提供 Zotero collection、Notion 目标位置，以及可用的已核验示例页面。新布局先完成一篇样本，再按有限批次处理。

## 默认整理标准

正文使用原文语言，不附中文翻译；仅 note 用最精炼的中文概括关键结论，变量写为“中文名（原文英文名）”。正文顺序为：模型图、原语言核心结论、完整原文摘要、理论基础与逐字假设及简短推导、各研究简要设计和样本、原文定义与可折叠量表题项、假设支持情况、逐条浓缩的全部理论贡献、来源。只在理论属性填写核心框架；准确的核心理论或期刊选项缺失时可安全新增。不展示局限、未来研究、实践启示及详细统计数值；缺全文跳过；每批最多五篇。

## License

MIT
