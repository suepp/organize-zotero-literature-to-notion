# Organize Zotero Literature to Notion

An evidence-first agent skill for reading Zotero full text and organizing or repairing literature records in collection-specific Notion databases. It preserves collection routing, original constructs, causal-variable roles, theories, designs, hypotheses, results, source traceability, and conceptual models.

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
- An image-generation or diagram workflow when a paper has no original conceptual model

## Install

Ask Codex to use `$skill-installer` with:

```text
https://github.com/suepp/organize-zotero-literature-to-notion/tree/main/skills/organize-zotero-literature-to-notion
```

For manual installation, copy `skills/organize-zotero-literature-to-notion` into `~/.agents/skills/`, then restart Codex if the skill does not appear.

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
- 论文没有原始概念模型时可用的图像生成或绘图工作流。

安装后调用 `$organize-zotero-literature-to-notion`，提供 Zotero collection、Notion 目标位置，以及可用的已核验示例页面。新布局先完成一篇样本，再按有限批次处理。

## License

MIT
