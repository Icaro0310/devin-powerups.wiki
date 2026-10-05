# devin-powerups

The public maintainer hub: `registry.json` (the catalog of 19 tools), platform-doc and manifest exporters, a project template, and the scaffolder that generates new repos.

## Why it exists

Consistency across 24 repos doesn't happen by hand. Powerups is where the catalog lives, where platform READMEs get generated, and where new tools are scaffolded with the same conventions.

## Install

```bash
git clone https://github.com/Icaro0310/devin-powerups
# tools/ contains the exporters and scaffolder
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `tools/export_devkit_manifest.py` | build the DevKit manifest from the registry |
| `tools/render_catalog.py` | regenerate catalog blocks in docs/profile |
| `tools/migrate_platform_docs.py` | propagate platform-doc conventions |
| `registry.json` | source of truth for the ecosystem catalog |

## What it touches

**Reads:** every repo's metadata.
**Writes:** generated docs/manifests into sibling repos.

## Limitations

- Maintainer tooling — as a user you want `devin-devkit`, not this.
- The registry rejects private or unregistered tools from public exports.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
