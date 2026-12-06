# code-alignment — ggen-legacy v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/ggen-legacy`
- Branch at generation: fix/v26.9.29-ci-gates
- HEAD: 7be7f3ff550a0f25ea13059831da5228df2a060c
- Tracked files: 729
- Tracked docs markdown: 241

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `justfile`
- `ggen.toml`
- `CLAUDE.md`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 17
- `.claude`: 1
- `.github`: 4
- `appliance`: 19
- `architecture`: 3
- `authority`: 29
- `autonomic`: 2
- `docs`: 254
- `evidence`: 5
- `fixtures`: 5
- `foundry`: 1
- `governance`: 6
- `migrations`: 17
- `ontology`: 13
- `operations`: 1
- `packs`: 70
- `planning`: 52
- `procurement`: 1
- `product`: 3
- `projects`: 4
- `queries`: 2
- `reconstitution`: 2
- `schemas`: 17
- `scripts`: 46
- `security`: 1
- `src`: 6
- `strategy`: 3
- `templates`: 1
- `tests`: 12
- `tickets`: 84
- `tools`: 46
- `verifiers`: 2

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.9`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/ggen-legacy
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
