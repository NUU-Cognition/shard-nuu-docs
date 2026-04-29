# NUU Docs

NUU Docs shard

## Structure

```
Shards/(Dev Local) NUU Docs/
  shard.yaml                    # Manifest (not prefixed)
  RELEASE.md                    # Optional release changelog (not prefixed)
  dev-init-ndocs.md      # Init file — shard context
  dev-hinit-ndocs.md     # Optional headless init
  skills/                       # dev-sk-ndocs-{name}.md
  workflows/                    # dev-wkfl-ndocs-{name}.md, dev-hwkfl-ndocs-{name}.md
  templates/                    # dev-tmp-ndocs-{name}-v<X.Y>.md
  knowledge/                    # dev-knw-ndocs-{name}.md
  assets/                       # dev-ast-ndocs-{name}.{ext}
  install/                      # type-ndocs-{name}.md (NOT prefixed)
  migrations/                   # dev-mig-ndocs-{from}-to-{to}.md
  scripts/                      # dev-{name}.js
```
