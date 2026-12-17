# IoT-pattern-arc-it

External sample pattern: **ARC-IT**. Independently versioned from SC 41 common assets.

Schemas, registry, and the Pages generator live in **[IoT-pattern-common](https://github.com/k-vaughn/IoT-pattern-common)**.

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

**GitHub Actions** publishes the site on push to `main` (Settings → Pages → Source: GitHub Actions). The workflow checks out `k-vaughn/IoT-pattern-common` and runs `tools/pattern-pages` against this repo.

Locally:

```bash
cd ../IoT-pattern-common/tools/pattern-pages && npm install
node src/cli.js --root ../../../IoT-pattern-arc-it --out site
open ../../../IoT-pattern-arc-it/site/index.html
```

Site URL (after Pages is enabled): https://k-vaughn.github.io/IoT-pattern-arc-it/

Registration entry: `IoT-pattern-common/registry/catalog/patterns/arc-it.toml`.
