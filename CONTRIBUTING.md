# Contributing

## Branch model

Never commit to `main`. Branch (`feat/...`, `fix/...`, `docs/...`), commit, open a pull request.
A merge to `main` is a release: GitHub Pages serves it within minutes.

## Commit convention

Conventional commits (`feat(site): ...`, `fix(docs): ...`). A `Co-Authored-By` trailer names the
agent or person that actually did the work, or is left out. Never add one you cannot evidence.

## Test gate

Before opening a PR:

```bash
python3 -m http.server 8000                       # check the page, including at phone width
python3 <sk-standards>/scripts/docs_check.py --repo . --tier 1 --tier 3
```

CI must be green: `validate-site` (well-formed HTML, internal links and anchors), `archify`
(diagram HTML matches its JSON), `docs-check` (SOP evidence).

## Content rules

- Every claim must be backed by the skbackup code or docs in
  [smilinTux/skstacks](https://github.com/smilinTux/skstacks/tree/main/v1/ansible/optional/skbackup)
  or the backup standard, or be marked as a documented pattern or as planned.
- No estate names, hostnames, IPs, people's names, bucket names or key IDs.
- No em dashes or en dashes. Plain hyphens are fine.
- Edit `diagrams/*.json`, then regenerate the HTML (SOP section 3). Never hand-edit the generated HTML.

## Review path

One review by a maintainer of `smilinTux`. Content changes that add a capability claim need a link
to the code or test that backs it in the PR description.
