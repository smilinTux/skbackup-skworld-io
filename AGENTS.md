# AGENTS.md (skbackup-skworld-io)

The static product site for skbackup at https://skbackup.skworld.io, served by GitHub Pages from
`main`. Overview: [README.md](./README.md). Operations: [SOP.md](./SOP.md).

## Source of truth and invariants

- The skbackup code and docs live in `smilinTux/skstacks` under `v1/ansible/optional/skbackup/`.
  Read them (on `origin/main`) before changing any claim. This repo never copies them.
- The fleet dashboard is `smilinTux/arkeep`, newest `sk/release-N` branch, `docs/skbackup/`. Its
  screenshots here are copies from `docs/skbackup/images/` and come from a demo.
- Every claim on the page is backed by that code, the `BACKUP_AND_RETENTION_STANDARD` in
  `smilinTux/sk-standards`, or is labelled "Documented pattern" or "Planned, not shipped".
- `diagrams/*.html` are generated from `diagrams/*.json` by pinned Archify v3.2.0. Regenerate,
  never hand-edit.

## Commands

```bash
python3 -m http.server 8000
python3 <sk-standards>/scripts/docs_check.py --repo . --tier 1 --tier 3
python3 .github/scripts/docs-manifest-gen.py smilinTux/skstacks --path v1/ansible/optional/skbackup --out docs-manifest.json
```

## Start here

1. `index.html`: the page.
2. `SOP.md`: build, deploy, evidence block.
3. `docs.html`: the live docs viewer (constants at the top of its script).
4. `diagrams/skbackup.architecture.json`: the component map source.

## Rules

- **Privacy:** public repo. No estate names, hostnames, IPs, people's names, bucket names or key IDs.
- **Writing style:** no em dashes (U+2014) and no en dashes (U+2013). Hyphens are fine.
- **Branch and commit:** never commit to `main`; branch, commit once a fast check passes, then PR.
- **Attribution:** a `Co-Authored-By` trailer names the agent that actually did the work, or is left out.
- **Honesty:** when the code changes, the page changes with it. Soften or delete any claim you cannot point at.
