# Forge — Product intelligence prototype

Forge is a self-contained, interactive prototype for turning sparse industrial
product inputs into structured, source-backed catalog records. Open
[index.html](index.html) in a browser; it has no build step or external
dependencies.

## Try the review flow

1. Select the amber “Needs review” fields in the HF-110 product record.
2. Inspect the cited passage and series-level caveat in the evidence panel.
3. Accept the value or edit it. The panel records the human decision alongside
   the original evidence.
4. Resolve both flagged attributes to enable **Publish product**.
5. Export the result as JSON with attribute-level confidence, status, source,
   and evidence.

The side navigation also opens a catalog view, a source library, and catalog
quality signals. Add source files to see the upload queue interaction.

All products, sources, metrics, and extracted values in this prototype are
illustrative sample data. The interactions simulate the workflow; this
standalone page does not call an LLM, inspect uploaded documents, or publish to
a live product catalog.

## Production solution outline

### Enrichment pipeline

1. **Ingest** product feeds from PIM/ERP systems, supplier spreadsheets, web
   pages, PDFs, and image libraries. Preserve the original file, URL, and
   retrieval timestamp.
2. **Extract** text, tables, units, labels, and product imagery with layout-aware
   document parsing and vision-language models. Store source offsets, page
   numbers, bounding boxes, and file hashes.
3. **Resolve identity** using manufacturer, MPN, GTIN, model family, and
   compatible variants. Use a product knowledge graph for series-to-model and
   part-to-accessory relationships; keep ambiguous matches separate.
4. **Retrieve evidence** from the matched product and its approved sources.
   Generate each field against its own evidence set with a typed catalog
   schema. Return citations and an explicit “unknown” when evidence is absent.
5. **Normalize and validate** units, controlled values, required attributes,
   compatibility rules, ranges, duplicate candidates, and cross-source
   conflicts with deterministic checks.
6. **Route for review** based on field-level evidence quality. Exact,
   corroborated values can pass automatically; family-level or conflicting
   values require an explicit human decision. Record edits and accept/reject
   decisions as auditable events and reusable rules.
7. **Publish** approved records through versioned APIs or PIM connectors, with
   source lineage and schema version attached to every field.

### Scale and quality controls

- Process catalog updates as idempotent jobs in a queue; deduplicate by source
  hash and product identity, and reprocess only changed evidence.
- Cache retrieval and model outputs by product, field, source version, and
  prompt/schema version. Batch low-risk work while keeping review queues
  prioritized by commerce impact.
- Store immutable evidence references and a versioned event history for every
  generated, normalized, accepted, or edited value.
- Track field accuracy against reviewer decisions, citation coverage, unit
  conversion errors, duplicate precision, review rate, and time-to-publish.
  Evaluate by category and supplier before lowering review thresholds.

The visible prototype focuses on the review decision and provenance layer;
the production outline describes the ingestion, retrieval, validation, and
publishing services that would back it.

