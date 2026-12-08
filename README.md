# ggen-legacy v26.9.28

`ggen-legacy` (remote `seanchatmangpt/ggen-legacy`, MIT, package version 26.9.28 in `Cargo.toml`) performs
**Verified Repository Reconstitution**: it reconstructs the observable contract of a legacy repository,
admits that contract into machine-readable authority, manufactures a replacement repository, independently
verifies behavioral closure, replays the result, and computes whether the predecessor may be retired.

Most of the tree is doctrine, machine-readable authority (`authority/`, `schemas/`, `ontology/`), ggen packs
(`packs/`), tickets, and independent Python verifiers (`scripts/`, `appliance/bin/`, `tools/v26.8.1/`).
The one Rust crate at the root is `ggen-legacy-lsp`, described in `Cargo.toml` as the "Independent ggen
language-server contract receiver implemented on lsp-max": `src/main.rs` serves `GgenLanguageServer`
(`src/backend.rs`) over stdio through `lsp_max::Server`, and `src/lib.rs` re-exports `analyze_document`.
`ggen.toml` binds `packs/ggen-legacy-assurance-pack` to `ontology/assurance-program.ttl`, and
`appliance/` is the directory generated from that pack by `ggen sync run` (`appliance/README.md`).

> Reconstruct the contract. Manufacture the repository. Prove the standing.

## v26.9.28 composed reconstitution

v26.9.28 binds Verified Repository Reconstitution to the exact capability owners already implemented
across the ecosystem instead of duplicating them here. The manufacturing runtime is the published
`ggen@ff96f04e…` v26.9.28 subject; marketplace content and runtime identity remain separate.
`authority/v26.9.28/ecosystem-lock.json` pins the manufacturing, semantic, planning, trust, consequence,
runtime, evidence, and replay planes by commit SHA. `authority/v26.9.28/reconstitution-contract.json`
preserves the single consequential-DO boundary in XaaS while ggen-marketplace remains the reusable
semantic manufacturing basis.

The upgrade is executable through:

```bash
python3 -m unittest scripts/tests/test_v26_9_28_crown.py -v
python3 scripts/verify_v26_9_28.py --root .
python3 scripts/manufacture_v26_9_28_receipt.py \
  --expected-revision "$(git rev-parse HEAD)" \
  --output /tmp/v26928.json
```

The local source begins at `PARTIAL_ALIVE`; the exact-head v26.9.28 crown may promote only the bounded
composition contract after exact external subject probes and deterministic replay. Candidate branches
remain observations and do not widen released standing.

See [v26.9.28](docs/v26.9.28/README.md).

## After Code Reading

Machine implementation throughput can exceed human source-inspection throughput. An organization that
uses agents to generate implementation but still requires people to read every line has accelerated one
workstation while preserving the human inspection bottleneck that limits the factory.

`ggen-legacy` contributes **Verified Repository Reconstitution** to a larger category stack:

- **After Manual Code** — the transition from manual construction to machine-scale manufacture;
- **After Code Reading** — the boundary where mandatory human source inspection leaves the critical path;
- **Proof-Carrying Software Manufacturing** — the method of admitted requirements, planning, bounded
  authority, independent falsification, evidence, standing, receipts, and replay;
- **Software Systems Manufacturer** — the accountable profession governing mission, architecture, risk,
  acceptance, and irreversible decisions.

Code is intermediate manufacturing material. The product is a verified business capability or a
conforming operational system.

The hard invariant is:

```text
no-read claim
→ named replacement control
→ independent verifier
→ operational evidence
→ explicit standing
→ receipt
→ clean replay
```

A no-read claim is falsified when a human must inspect implementation to determine acceptance because the
requirement, architecture, behavior, or evidence model is insufficient.

The strategic corpus itself is `ALIVE / REFERENCE_CONFORMANT` when the dedicated exact-head crown verifies
all of the following at one revision:

```text
non-promoting manufacture
→ two clean mdBook replays
→ byte-identical replay reports
→ independent crown re-derivation
→ negative-control rejection
→ receipt binding
```

That promotion is bounded to the doctrine, architecture, authority, review standard, and documentation
corpus. It does not promote the complete product implementation or any external no-read customer case.

Read the admitted doctrine:

- [`product/AFTER_CODE_READING.md`](product/AFTER_CODE_READING.md)
- [`architecture/AFTER_CODE_READING_ARCHITECTURE.md`](architecture/AFTER_CODE_READING_ARCHITECTURE.md)
- [`authority/after-code-reading.json`](authority/after-code-reading.json)
- [`authority/partial-standing-floor.json`](authority/partial-standing-floor.json)
- [`governance/after-code-reading-review-standard.md`](governance/after-code-reading-review-standard.md)

## Program standing floor

Every named product or assurance **program rail** is required to be at least `PARTIAL_ALIVE`.

`PARTIAL_ALIVE` means a bounded observed subset exists with admitted authority, evidence, executable
verification or replay, and explicit blockers. It does not convert an unobserved terminal result into
success. External deployment, certification, a real customer no-read case, and real predecessor
retirement remain unclaimable until independently observed.

| Rail | State | Basis |
|---|---|---|
| Documentation and authority corpus | `ALIVE` | Strict exact-head verifier, mdBook projection, source identity, and replay. |
| Verifier Appliance reference | `ALIVE` | Ten assurance subsystems independently re-derived; crown green; replay matched; reference Release Admission true. |
| Offline application transport | `ALIVE` | Two byte-identical bundles, sidecars, and receipts; extracted bundle verified itself offline. |
| Foundry runtime candidate | `ALIVE` | Exact candidate `458f0f88…` passed formatting, all targets including real-Git tests, and program validation. It is not the stable dependency. |
| After Code Reading strategic corpus | `ALIVE` | Dedicated exact-head manufacture, two clean documentary replays, independent crown, negative controls, and evidence receipt. |
| Complete A–K foundry program | `PARTIAL_ALIVE` | Plan, receiving contract, schemas, bootstrap authority, runtime candidate, and bounded verifier rails exist; terminal predicates remain open. |
| Complete product implementation program | `PARTIAL_ALIVE` | PRD/ARD, reference assurance, offline transport, runtime, projection, release logic, and replay machinery exist; complete archaeology, manufacture, equivalence, and real admissions remain open. |
| External no-read case program | `PARTIAL_ALIVE` | Admission theorem, benchmark, review standard, independent crown pattern, and replay protocol exist; no external customer case receipt exists. |
| External production program | `PARTIAL_ALIVE` | Deployment, security, resilience, operations, customer-controlled verification, transport, and release-evidence surfaces exist; no external deployment is claimed. |
| Production security program | `PARTIAL_ALIVE` | Threat model, least privilege, supply-chain controls, verifier separation, cryptographic transport, and refusal semantics exist; no security guarantee is claimed. |
| Performance and availability program | `PARTIAL_ALIVE` | SLO model, benchmark dimensions, deterministic replay checks, workflow execution, and runtime candidate evidence exist; production targets are not claimed met. |
| Compliance evidence and certification program | `PARTIAL_ALIVE` | Control mappings, evidence architecture, segregation of duties, immutable receipts, retention surfaces, and assessment boundary exist; certification remains subject to independent assessment. |
| Real predecessor Sunset Admission program | `PARTIAL_ALIVE` | Separate Release/Sunset decisions, reference fixture, disposition law, replay requirements, and retirement refusal exist; no real predecessor retirement is claimed. |

The Project 001 promotion decision is
[`authority/project-001-promotion.json`](authority/project-001-promotion.json). The standing floor is
[`authority/partial-standing-floor.json`](authority/partial-standing-floor.json). The bounded After Code
Reading promotion law is [`authority/after-code-reading.json`](authority/after-code-reading.json).

Fortune 5-grade means the repository covers and operationalizes the complete enterprise decision surface:
product, architecture, governance, security, privacy, resilience, operations, support, procurement,
evidence, release, transport, and retirement. It does not mean a Fortune 5 company has deployed the product.

## Canonical authority

1. [`AGENTS.md`](AGENTS.md)
2. [`RELEASE_CONTROL.md`](RELEASE_CONTROL.md)
3. [`authority/project-001-promotion.json`](authority/project-001-promotion.json)
4. [`authority/after-code-reading.json`](authority/after-code-reading.json)
5. [`authority/partial-standing-floor.json`](authority/partial-standing-floor.json)
6. [`product/PRD.md`](product/PRD.md)
7. [`product/AFTER_CODE_READING.md`](product/AFTER_CODE_READING.md)
8. [`architecture/ARD.md`](architecture/ARD.md)
9. [`architecture/AFTER_CODE_READING_ARCHITECTURE.md`](architecture/AFTER_CODE_READING_ARCHITECTURE.md)
10. [`docs/src/SUMMARY.md`](docs/src/SUMMARY.md)
11. [`governance/claims-register.md`](governance/claims-register.md)
12. [`governance/enterprise-maturity-model.md`](governance/enterprise-maturity-model.md)

## Getting started

The root Rust workspace is pinned to `nightly-2026-06-22` with `rustfmt` and `clippy`
(`rust-toolchain.toml`). The root `justfile` runs the fmt/check/clippy/test ladder for both Cargo
workspaces (root via `ci`, `tools/v26.8.1` via `v26-ci`), and `ci-all` composes the two. The root half
matches the `verify` job of `.github/workflows/ci.yml`; the `tools/v26.8.1` half is local-only (ci.yml
exercises that directory only through `test_external_reconstitution.py` and `external_reconstitution.py`).
The separate planning verifier is not part of that ladder:

```bash
just ci-all          # fmt, check, clippy, test for the root workspace and tools/v26.8.1
just planning-max    # python3 planning/v26.8.7/verify.py --strict
just reference-e2e   # bash appliance/bin/run-reference-e2e.sh (Verifier Appliance reference rail)
mdbook build docs    # docs/book.toml, the mdBook projection of docs/src
```

`CONTRIBUTING.md` asks for `AGENTS.md`, `RELEASE_CONTROL.md`, and the active deterministic ticket to be
read before changing anything, and for `scripts/verify_docs.py --strict` to be run on documentation
changes. The repository has no package-manager install step of its own; the verifiers are plain Python 3
scripts and the two Cargo workspaces build with the pinned toolchain.

## Verify

```bash
python3 -m json.tool authority/after-code-reading.json >/dev/null
python3 -m json.tool authority/partial-standing-floor.json >/dev/null
python3 scripts/verify_docs.py --strict
python3 scripts/verify_foundry_provenance.py
python3 scripts/verify_foundry_bootstrap.py
python3 scripts/verify_offline_transport.py
bash appliance/bin/run-reference-e2e.sh
mdbook build docs
```

The dedicated After Code Reading crown additionally executes:

```bash
python3 scripts/manufacture_after_code_reading_evidence.py --help
python3 scripts/measure_after_code_reading_replay.py --help
python3 scripts/verify_after_code_reading_crown.py --help
python3 scripts/verify_partial_standing_floor.py --help
```

GitHub Actions binds the exact revision, creates two detached clean worktrees, builds the mdBook twice,
compares replay evidence byte-for-byte, independently re-derives every material claim, executes sabotage
controls, verifies the `PARTIAL_ALIVE` floor for every program rail, and publishes receipts. The three
workflows admitted at this revision are listed in `.github/expected-workflows.txt`:
`after-code-reading-crown.yml`, `ci.yml`, and `v26-9-28-crown.yml`.

The `docs-pack-reconstitution` job of `ci.yml` (GL-DOCS-001) is the one workflow step that drives a real
ggen manufacturer over `packs/ggen-docs-reconstitution-pack`: it checks out `seanchatmangpt/ggen` at
`59c95cac18d49c62533918c906524be0fc4063ec`, builds the `ggen` binary from that checkout, runs a dry-run
admission plus a refusal falsifier (an output path escaping the pack must be refused), runs
`ggen sync run` twice, requires `diff -ru` of the two `consumer/` projections to be empty, and records a
fourteen-artifact receipt. No workflow at this revision builds the foundry runtime candidate or the
offline bundle; those rails rest on the local verifiers listed above.

Markdown and machine-readable authority are the source set. HTML, PDF, diagrams, generated coverage,
verifier reports, and workflow artifacts are projections or evidence.

## Repository status

| Field | Value |
|---|---|
| As-of commit | `99461c889e` (`git -C /Users/sac/ggen-legacy rev-parse --verify '99461c889ee2c838e6349afc87bfb57ae3a36d12^{commit}'`) |
| Branch | `main` (remote `https://github.com/seanchatmangpt/ggen-legacy`) |
| Primary language | Python by non-excluded source lines: 14,614 `.py` lines vs 4,750 `.rs` lines (command C1 below) |
| Active source-line count | 19,364 lines (`.py` + `.rs`, command C2 below); 594 tracked files in total (`git ls-tree -r --name-only 99461c889e \| wc -l`) |
| Last commit date | 2026-09-30T13:12:36-07:00 (`git -C /Users/sac/ggen-legacy log -1 --format=%cI 99461c889ee2c838e6349afc87bfb57ae3a36d12`) |
| Status word | dormant |
| Status evidence | Last commit on `main` is 2026-09-30, 69 days before 2026-12-08; `git log --format=%cI 99461c889e \| awk '$1 >= "2026-11-08"' \| wc -l` returns 0. The tree is the owner's own work (MIT, Sean Chatman), not a fixture or vendored checkout, and no doc declares it archived. |

Commands used for the counts, run against the remote tip (not the working tree):

```text
C1 (per-extension lines): git -C /Users/sac/ggen-legacy ls-tree -r --name-only 99461c889e | grep -E '\.py$' \
     | while read -r f; do git -C /Users/sac/ggen-legacy show "99461c889e:${f}" | wc -l; done | awk '{s+=$1} END{print s}'
     (same with '\.rs$': 4750; '.py': 14614; '.md' 36112 and '.json' 9050 are documentation/authority, excluded)
C2 (active source lines): 14614 + 4750 = 19364
```
