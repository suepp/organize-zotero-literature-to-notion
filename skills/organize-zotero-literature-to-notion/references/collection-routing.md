# Zotero-to-Notion collection routing

## Source of truth

Zotero collection membership is the authority for Notion organization. Article topic inference, Notion tags, and model-generated labels may supplement the organization but must not replace or override the Zotero hierarchy.

## Required mapping

Before any article write, create a routing manifest:

| Zotero collection key | Full Zotero path | Parent or leaf | Notion category page | Dedicated Notion database/data source | Status |
|---|---|---|---|---|---|
| `[KEY]` | `Root / Child / Leaf` | leaf | `[page URL]` | `collection://...` | verified / missing / conflict |

Rules:

- Preserve the full path, not only the leaf name. Names such as `参考文献`, `其他`, `方法`, and `测量` can recur under different parents.
- A Zotero collection with direct article members maps to one dedicated Notion literature database.
- An empty collection remains a navigation/category page; create its database only when it first receives direct article members.
- A parent collection is otherwise a navigation/container page. Determine direct membership from each article's own `collections` metadata, not from a recursive collection listing.
- Separate Notion views of one shared catch-all data source do not satisfy this rule.
- Use the same approved literature schema in every dedicated database.
- Do not route by a model-inferred `主题` when Zotero membership is available.
- Do not place unrouted articles into a default or miscellaneous sheet merely to finish a batch.
- Preserve the exact Zotero path and key in the manifest. If Notion uses an alias for a numbered or translated Zotero collection, record the alias explicitly and verify it; never infer aliases by removing prefixes, numbering, or translating names.

## Multiple collection membership

A Zotero article may belong to more than one collection. Preserve every membership:

1. Add or update a complete article record in each mapped destination database.
2. Use the same Zotero key and DOI in every destination record.
3. Deduplicate only within each destination database.
4. Report the article once per destination in the collection-level receipt.
5. Never silently select a single "primary" collection or remove a Zotero membership.

Generic example:

`[ITEM_KEY]` belongs to both:

- `Research / Topic A` (`[COLLECTION_KEY_A]`)
- `Research / Topic B` (`[COLLECTION_KEY_B]`)

Therefore it requires a record in both corresponding Notion databases, unless the user later changes the Zotero membership itself.

## Destination preparation

When a matching Notion category is missing:

1. Create or identify the parent topic page for the Zotero root collection.
2. Mirror the Zotero descendants as nested category pages.
3. Create one inline literature database for each collection that directly contains articles.
4. Copy the approved schema and property semantics; do not improvise a reduced schema.
5. Record the page and data-source URLs in the routing manifest.
6. Re-fetch and verify the created structure before writing article records.

Do not move or delete existing Notion pages during destination preparation unless the user explicitly asks for migration or cleanup.

## Legacy catch-all databases

When existing pages are all stored in one catch-all database:

- mark that data source as legacy in the routing manifest;
- stop using it for new article writes;
- leave existing pages unchanged by default;
- create the collection-specific category structure for future writes;
- migrate or repair old records only in a separately authorized batch with duplicate checks and post-migration verification.

## Batch boundary and reporting

Process one mapped destination at a time. The receipt must include:

- full Zotero collection path and key;
- Notion category page and data source;
- Zotero item count;
- created, updated, duplicate-in-destination, unresolved, and failed-quality-gate counts;
- articles with multiple collection memberships and every destination used.
