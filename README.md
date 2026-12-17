# IoT-pattern-arc-it

External sample pattern: **ARC-IT**. Independently versioned from SC 41 common assets.

Schemas and the registry live in the sibling repo **[IoT-pattern-common](../IoT-pattern-common)**.

## Key files

- `pattern.toml` — registry metadata sidecar
- `ARC-IT_pattern.xml` — architecture pattern body (Markdown in `Content/Description`)
- `viewpoints/`, `views/` — linked 42010 resources

## Validate (local sibling checkout)

```bash
xmllint --noout --schema ../IoT-pattern-common/schemas/architecture-pattern.xsd ARC-IT_pattern.xml
xmllint --noout --schema ../IoT-pattern-common/schemas/viewpoint.xsd viewpoints/enterprise.xml
xmllint --noout --schema ../IoT-pattern-common/schemas/view.xsd views/enterprise.xml
```

## Pages

```bash
cd ../IoT-pattern-common/tools/pattern-pages && npm install
node src/cli.js --root ../../../IoT-pattern-arc-it --out site
# or from this repo if tools/pattern-pages is still vendored:
# cd tools/pattern-pages && npm install && node src/cli.js --root ../.. --out site
```

Registration entry: `IoT-pattern-common/registry/catalog/patterns/arc-it.toml`.
