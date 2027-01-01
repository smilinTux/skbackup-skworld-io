# skbackup-skworld-io

The static product site for [skbackup.skworld.io](https://skbackup.skworld.io), served by GitHub
Pages from `main` (repo root) with a `CNAME`. Maturity: live static site, no build step, no
runtime code beyond the docs viewer's client-side fetch. Crypto tier: `T0 - N/A (no key material)`.

skbackup is the backup layer of the SKWorld stack: sanoid ZFS snapshots, per-app copies to a
second pool, database dump hooks, client-side encrypted restic offsite, a monthly restore test that
compares sha256 against the exact snapshot each file came from, and hourly staleness alerts. Its
implementation lives in [smilinTux/skstacks](https://github.com/smilinTux/skstacks/tree/main/v1/ansible/optional/skbackup),
which is the source of truth for every claim about the storage host on this site. The fleet dashboard is our
build of Arkeep, documented in [smilinTux/arkeep](https://github.com/smilinTux/arkeep/tree/sk/release-8).

## Quickstart

```bash
git clone git@github.com:smilinTux/skbackup-skworld-io.git
cd skbackup-skworld-io
python3 -m http.server 8000      # open http://localhost:8000/
```

Operations (deploy, diagrams, docs manifest, checks): [SOP.md](./SOP.md). Agent rules:
[AGENTS.md](./AGENTS.md).

## Component map

```mermaid
flowchart LR
  NODES["Cluster nodes (NFS clients)"] -->|NFS read/write| DATA["Data dataset (ZFS)"]
  subgraph HOST["Storage host"]
    SANOID["sanoid (tier 1 snapshots)"] -.->|autosnap| DATA
    HOOKS["Dump hooks (tier 3)"] -.->|dumps land inside| DATA
    DATA -->|frozen snapshot| COPY["Per-app copy (tier 2)"]
    COPY -->|rsync, capped| POOL["Backup pool (second disk)"]
    SANOID -->|newest snapshot, stable mount| RESTIC["restic (tier 4, encrypts on host)"]
    RESTIC -.->|last-ok stamps| CHECK["Check + alerts (tier 6)"]
  end
  subgraph OFF["Off the box"]
    BUCKET["Offsite bucket (S3 / B2 / any restic backend)"] -->|restore + compare| RESTORE["Restore test (tier 5)"]
  end
  RESTIC -->|encrypted, deduplicated| BUCKET
  CHECK -->|STALE / WARN| ALERT["Alert channel"]
```

The interactive version, with trust boundaries, motion and a dark/light toggle, is
[diagrams/skbackup.architecture.html](diagrams/skbackup.architecture.html), linked from the live
site's [Architecture section](https://skbackup.skworld.io/#architecture).

### One night (data flow)

```mermaid
flowchart LR
  HOOKS["Dump hooks"] -->|dumps, inside the dataset| SNAP["ZFS snapshot"]
  APPS["App data"] -->|zfs snapshot| SNAP
  SNAP -->|frozen tree| COPY["Per-app copy"] -->|daily history| POOL["Backup pool"]
  SNAP -->|stable mount| RESTIC["restic"] -->|encrypted packs| BUCKET["Offsite bucket"]
  BUCKET -->|restore sample| RESTORE["Restore test"]
  RESTIC -.->|last-ok stamps| ALERTS["Check + alerts"]
```

### Endpoint pattern (Windows laptop + WSL)

```mermaid
flowchart LR
  TASK["Task Scheduler (catch-up after sleep)"] -->|runs as SYSTEM| VSS["VSS snapshot"] --> RW["restic (Windows profiles)"]
  TASK -.->|runs as user| RL["restic (WSL home)"]
  RW -->|encrypted| B["Per-device bucket (scoped key)"]
  RL --> B
  B -.->|deletes become hidden| LC["Lifecycle: hidden versions kept 30 days"]
  B -->|prune key on server| PRUNE["forget + prune (14 d / 8 w / 12 m)"]
  PRUNE --> RT["Restore test (hash compare)"]
  PRUNE -.-> ST["Staleness alert (36 h)"]
```

## Diagrams

All three were authored as [Archify](https://github.com/tt-a1i/archify) JSON (pinned v3.2.0) and
built to standalone HTML. The JSON is derived from the mermaid above and never adds topology the
mermaid lacks.

| Diagram | JSON source | Built HTML |
|---|---|---|
| Component map (trust boundaries) | `diagrams/skbackup.architecture.json` | `diagrams/skbackup.architecture.html` |
| One night (dump, freeze, copy, encrypt, store, prove) | `diagrams/skbackup.dataflow.json` | `diagrams/skbackup.dataflow.html` |
| Endpoint pattern (laptop + WSL) | `diagrams/skbackup.workflow.json` | `diagrams/skbackup.workflow.html` |

## Docs viewer

`docs.html` renders the skbackup docs (`v1/ansible/optional/skbackup/*.md` in
`smilinTux/skstacks`) live from the GitHub Contents API, with `docs-manifest.json` as a committed
offline fallback refreshed daily by `.github/workflows/refresh-docs-manifest.yml`. The docs are
never copied into this repo, so they cannot drift from the code.

## Related projects / See also

- ⬆️ **Depends on:** [skstacks](https://github.com/smilinTux/skstacks) - the skbackup Ansible role and engine this site describes.
- ⬆️ **Depends on:** [arkeep, our build](https://github.com/smilinTux/arkeep/tree/sk/release-8) - the fleet dashboard this site shows.
- ↔️ **Sibling:** [skpatch-skworld-io](https://github.com/smilinTux/skpatch-skworld-io) - the site this one mirrors in structure and tooling.
- ⬇️ **Used by:** [skworld-io](https://github.com/smilinTux/skworld-io) - the apex site lists skbackup in its Infrastructure layer.
- 📐 **Standards:** [sk-standards](https://github.com/smilinTux/sk-standards) - backup and retention, repo doc, docs freshness, Archify diagrams.

This site is part of the [SKWorld](https://skworld.io) sovereign AI ecosystem.

## License

MIT License, see [LICENSE](./LICENSE).
