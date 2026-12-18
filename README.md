# IoT-pattern-arc-it

External sample pattern: **ARC-IT**. Independently versioned from SC 41 common assets.

Schemas, registry, and tooling live in **[IoT-pattern-common](https://github.com/k-vaughn/IoT-pattern-common)**.

## Single source of truth

| Edit this | Purpose |
|-----------|---------|
| **`pattern.json`** | Canonical pattern body (Identification, Status, Context, Markdown Description, 42010 sections, …) |
| **`registry.toml`** | Registry-only facts (URLs, keywords, `related`, approval) |
| **`pattern.toml`** | **Generated** — do not edit; produced by sync |
| **`ARC-IT_pattern.xml`** | **Generated SMART projection** — do not hand-edit |

```bash
# Sync registry sidecar
node ../IoT-pattern-common/tools/sync-pattern-meta/sync.mjs --root .

# Validate JSON + regenerate SMART XML (and optional ReqIF)
cd ../IoT-pattern-common/tools/pattern-export && npm install
node src/cli.js validate --in ../../IoT-pattern-arc-it/pattern.json
node src/cli.js xml --in ../../IoT-pattern-arc-it/pattern.json --out ../../IoT-pattern-arc-it/ARC-IT_pattern.xml
node src/cli.js reqif --in ../../IoT-pattern-arc-it/pattern.json --out ../../IoT-pattern-arc-it/build/ARC-IT.reqif
```

The common registry catalogs ARC-IT via a **pointer** (`registry/catalog/patterns/arc-it.toml`) that loads this repo’s `pattern.toml` at build time — no hand-copied duplicate.

## Validate projections (local sibling checkout)

```bash
xmllint --noout --schema ../IoT-pattern-common/schemas/architecture-pattern.xsd ARC-IT_pattern.xml
```

## Pages

GitHub Actions validates `pattern.json`, regenerates the XML projection, checks `pattern.toml` sync, and publishes https://k-vaughn.github.io/IoT-pattern-arc-it/ using tools from `IoT-pattern-common`.
