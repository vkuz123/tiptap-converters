# tiptap-converters

Bidirectional content converters for [TipTap](https://tiptap.dev). Import from 8 formats, export to 3, run a full structured authoring pipeline, and round-trip through an owned **canonical content model** with lossless **HDITA** (HTML5 + `data-*`) serialization — all as pure functions with zero framework coupling.

## Format Support

| Format | Import | Export | Key dependency |
|--------|--------|--------|----------------|
| **Markdown** | `markdownToTipTap()` | `renderToMarkdown()` | `marked` |
| **HTML** | `htmlToTipTap()` | `renderToHTML()` | `cheerio` / `@tiptap/html` |
| **DITA XML** | `ditaToTipTap()` | `renderToDita()` | `fast-xml-parser` |
| **Confluence** | `confluenceToTipTap()` | — | `cheerio` |
| **Word (.docx)** | `wordToTipTap()` | — | `mammoth` |
| **MadCap Flare** | `parseFlareProject()` | — | `fast-xml-parser` |
| **OpenAPI 3.x** | `openapiToTopics()` | — | `@apidevtools/swagger-parser` |
| **Paligo** (`<e:export>`) | `parsePaligoExport()` | — | `fast-xml-parser` |

Plus a versioned **canonical content model** (`tiptap-converters/canonical`) and lossless **HDITA** serialization (`tiptap-converters/hdita`) — see [Canonical Content Model & HDITA](#canonical-content-model--hdita).

## Install

Not yet published to npm. Install from GitHub (the `prepare` script builds `dist/` on install):

```bash
npm install github:vkuz123/tiptap-converters
```

Format-specific dependencies are **optional peer deps** — install only what you need:

```bash
# Markdown support
npm install marked

# HTML import
npm install cheerio

# HTML export (server-side rendering)
npm install @tiptap/html @tiptap/starter-kit @tiptap/extension-table @tiptap/extension-table-row @tiptap/extension-table-cell @tiptap/extension-table-header @tiptap/extension-image @tiptap/extension-link @tiptap/extension-code-block-lowlight lowlight

# DITA support
npm install fast-xml-parser

# Word import
npm install mammoth cheerio

# OpenAPI import
npm install @apidevtools/swagger-parser js-yaml openapi-types

# Paligo import
npm install fast-xml-parser

# HDITA parse direction (hditaToCanonical)
npm install cheerio
```

## Quick Start

### Import Markdown

```ts
import { markdownToTipTap } from "tiptap-converters/import/markdown";

const { title, doc } = markdownToTipTap("# Hello\n\nWorld");
// doc is a TipTap-compatible ProseMirror JSON document
```

### Export to Markdown

```ts
import { renderToMarkdown } from "tiptap-converters/export/markdown";

const markdown = renderToMarkdown(doc);
```

### Import DITA

```ts
import { ditaToTipTap, parseDitaMap } from "tiptap-converters/import/dita";

const { title, doc, topicType } = ditaToTipTap(xmlString);
const { title: mapTitle, items } = parseDitaMap(mapXml);
```

### Export to DITA

```ts
import { renderToDita, renderDitaMap } from "tiptap-converters/export/dita";

const xml = renderToDita({
  id: "my-topic",
  title: "Getting Started",
  topicType: "concept",
  doc,
});
```

Reusable components export as DITA conrefs. Components that came from DITA keep their original `conrefPath`. Components authored in the editor need their `content` in the `componentMap`. Write them once into a warehouse topic and conref it from every topic:

```ts
import { renderComponentWarehouse } from "tiptap-converters/export/dita";

const componentMap = new Map([["c1", { title: "Safety warning", content: componentDoc }]]);
const warehouse = renderComponentWarehouse([{ id: "c1", title: "Safety warning", content: componentDoc }], { componentMap });
// write warehouse to _components.dita; list it in the map with processingRole: "resource-only"
const topic = renderToDita({ id: "install", title: "Install", topicType: "concept", doc,
  context: { componentMap, componentWarehouse: "_components.dita" } }); // href relative to this topic
// → <div conref="_components.dita#components/c-c1" />, or <ph conref="…#components/ci-c1" /> inline
```

Without `componentWarehouse`, component content is written inline. A reference with per-instance `variableOverrides` is always written inline, because a conref would show the shared base values. Pass every component the warehouse refers to, nested ones included. DITA-OT 4.3.4 in strict mode resolves this output without warnings.

### Import HTML

```ts
import { htmlToTipTap } from "tiptap-converters/import/html";

const { title, doc } = htmlToTipTap("<h1>Hello</h1><p>World</p>");
```

### Import Word

```ts
import { wordToTipTap } from "tiptap-converters/import/word";

const { title, doc } = await wordToTipTap(arrayBuffer);
```

### Import Confluence

```ts
import { confluenceToTipTap } from "tiptap-converters/import/confluence";

const { title, doc } = confluenceToTipTap(confluenceHtml);
```

### Import MadCap Flare

```ts
import { parseFlareProject } from "tiptap-converters/import/flare";

const files = new Map<string, string>();
files.set("Content/Topic.htm", htmlContent);
files.set("Content/Snippets/note.flsnp", snippetContent);

const { topics, components, variableSets, conditions, toc } = parseFlareProject(files);
```

### Import OpenAPI

```ts
import { openapiToTopics } from "tiptap-converters/import/openapi";

const { overview, topics } = await openapiToTopics(specString, "json");
```

### Import Paligo

```ts
import { parsePaligoExport } from "tiptap-converters/import/paligo";

// Paligo's <e:export> transfer file (the XML the PEF wraps) — NOT the
// lossy published DocBook. xinfo:text fragment references are resolved.
const { publicationTitle, topics, components } = parsePaligoExport(xml);
```

Reuse is **preserved, not flattened**: a text fragment referenced by two or more
paragraphs becomes a reusable `component`, with a `componentRef` at each use site —
so a Paligo single-source library imports as components, not duplicated copies.

## Structured Authoring Pipeline

The pipeline resolves structured authoring constructs in a TipTap document through 4 stages:

1. **Resolve** — replace component references with actual content
2. **Filter** — evaluate conditional blocks against a profile
3. **Variables** — substitute variable tokens with values
4. **Render** — convert to HTML

```ts
import { publishTopic } from "tiptap-converters/pipeline";
import type { ComponentFetcher } from "tiptap-converters/pipeline";

const fetchComponents: ComponentFetcher = async (ids) => {
  // Fetch component content from your database
  const components = await db.query("...", ids);
  return new Map(components.map(c => [c.id, c]));
};

const { html, resolved } = await publishTopic({
  doc,
  fetchComponents,
  conditionProfile: { audience: ["developer"] },
  variables: { productName: "Acme", version: "2.0" },
});
```

Or use individual stages:

```ts
import {
  resolveComponents,
  filterConditions,
  replaceVariables,
} from "tiptap-converters/pipeline";

const resolved = await resolveComponents(doc, fetchComponents);
const filtered = filterConditions(resolved, { audience: ["admin"] });
const final = replaceVariables(filtered, { product: "Acme" });
```

## Canonical Content Model & HDITA

A small, **versioned canonical content model** that you own — independent of TipTap's
wire JSON. TipTap JSON and HDITA are both serializations of it, so a future TipTap
reshape becomes a registered migration, not a rewrite of stored content.

```ts
import {
  tiptapToCanonical,
  canonicalToTiptap,
  collectUnknownTypes,
  validateCanonical,
  applyMigrations,
  CANONICAL_SCHEMA_VERSION,
} from "tiptap-converters/canonical";

const canonical = tiptapToCanonical(doc); // { schemaVersion, content }
const back = canonicalToTiptap(canonical); // → TipTap doc

collectUnknownTypes(doc); // node/mark types outside the canonical vocabulary
validateCanonical(doc);   // structural findings (required attrs, content-model invariants)
```

`applyMigrations(content, fromVersion, toVersion?, migrations?)` chains version
upgrades one step at a time — the mechanism that migrates stored content on a
schema bump (injectable for testing).

### HDITA serialization

HDITA is HTML5 + semantic `data-*` attributes — a **lossless** interchange shape,
one DITA-OT (`org.lwdita`) hop from normalized DITA:

```ts
import { canonicalToHdita, hditaToCanonical } from "tiptap-converters/hdita";

const html = canonicalToHdita(canonical); // <article> + data-conref / data-keyref / data-props
const roundTripped = await hditaToCanonical(html); // lossless round-trip (lazy-loads cheerio)
```

### Publish-time resolution over the canonical model

```ts
import { resolveCanonical } from "tiptap-converters/pipeline";

const resolved = await resolveCanonical(canonical, {
  fetchComponents,
  conditionProfile: { audience: ["developer"] },
  variables: { product: "Acme" },
});
```

## Core Utilities

```ts
import {
  extractComponentIds,
  extractVariableKeys,
  extractTopicLinkIds,
  detectFormat,
  isOpenApiFile,
  isOpenApiContent,
} from "tiptap-converters/core";

// Extract references from TipTap content
const componentIds = extractComponentIds(doc);
const variableKeys = extractVariableKeys(doc);
const linkedTopicIds = extractTopicLinkIds(doc);

// Detect format from filename
const format = detectFormat("guide.md"); // "markdown"
const isApi = isOpenApiFile("spec.yaml"); // true
```

## Tree-Shaking

Each format is a separate entry point. Importing `tiptap-converters/import/markdown` won't pull in `mammoth`, `cheerio`, or any other format's dependencies.

```ts
// Only pulls in `marked` — not cheerio, mammoth, etc.
import { markdownToTipTap } from "tiptap-converters/import/markdown";
```

## Server-Safe Extensions

The package includes server-safe TipTap extension schemas for custom nodes used by the structured authoring system:

```ts
import {
  ComponentRefSchema,
  InlineComponentRefSchema,
  TopicLinkSchema,
  ConditionalBlockSchema,
  VariableTokenSchema,
  CalloutSchema,
  CodeGroupSchema,
  DefinitionListSchema,
  DefinitionItemSchema,
  DefinitionTermSchema,
  DefinitionDescriptionSchema,
} from "tiptap-converters";
```

These are schema-only (no `ReactNodeViewRenderer`) and safe for server-side HTML generation.

## Types

```ts
import type {
  TipTapNode,
  TipTapDoc,
  ParseResult,
  TopicType,
  ImportFormat,
} from "tiptap-converters/core";
```

## License

MIT

Built by Vlad Kuzin ([topicary.com](https://topicary.com)).
