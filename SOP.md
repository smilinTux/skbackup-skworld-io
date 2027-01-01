# skbackup-skworld-io - Standard Operating Procedures

The static product site for skbackup, served by GitHub Pages at https://skbackup.skworld.io.
Plain HTML and CSS, no build step. Owner: smilinTux.

## 1. Overview

- **Purpose:** explain and sell skbackup honestly. Every claim on the page is backed by the
  skbackup role in `smilinTux/skstacks` (`v1/ansible/optional/skbackup/`), the
  `BACKUP_AND_RETENTION_STANDARD` in `smilinTux/sk-standards`, or is explicitly marked as a
  documented pattern or as planned.
- **Owns:** `index.html`, `docs.html` (viewer only), `diagrams/`, `img/`, `og.png`, SEO files
  (`robots.txt`, `sitemap.xml`, `llms.txt`), `CNAME`.
- **Does not own:** the skbackup code or its docs. The docs viewer renders them live from
  skstacks; they are never copied here.
- **Public repo rule:** no estate names, hostnames, IPs, people's names, bucket names or key IDs.

## 2. Architecture

```mermaid
flowchart LR
  DEV["Author (branch + PR)"] --> GH["smilinTux/skbackup-skworld-io (main)"]
  GH -->|classic branch deploy| PAGES["GitHub Pages"]
  DNS["DNS: skbackup.skworld.io CNAME smilintux.github.io (unproxied)"] --> PAGES
  PAGES --> VISITOR["Visitor (HTTPS)"]
  VISITOR -->|docs.html fetch| API["GitHub Contents API: smilinTux/skstacks v1/ansible/optional/skbackup"]
  VISITOR -.->|API rate-limited| MANIFEST["docs-manifest.json (committed fallback)"]
  CRON["refresh-docs-manifest (daily)"] --> MANIFEST
  CI["validate-site, archify, docs-check"] --> GH
```

| File | Role |
|---|---|
| `index.html` | The product page. Start here. |
| `docs.html` | Docs viewer. `REPO`, `BRANCH`, `DOCS_PATH`, `DEFAULT_DOC` constants pick the source. |
| `diagrams/*.json` | Archify sources; `diagrams/*.html` are generated from them. |
| `.github/workflows/` | `validate.yml`, `archify.yml`, `refresh-docs-manifest.yml`, `docs-check.yml`. |
| `CNAME` | `skbackup.skworld.io`. |

## 3. Build

No build step for the page. Diagrams are built with the pinned Archify (v3.2.0, commit
`208acba8d412335185b2056fedf54b3405df43fb`), per sk-standards `standards/archify-diagrams.md`:

```bash
cd <archify clone>/archify
for t in architecture dataflow workflow; do
  ARCHIFY_UPDATE_CHECK_DISABLED=1 node bin/archify.mjs finalize $t \
    <repo>/diagrams/skbackup.$t.json <repo>/diagrams/skbackup.$t.html --quality showcase --json
done
rm -f <repo>/diagrams/*.finalize*.json <repo>/diagrams/*.delivery.json <repo>/diagrams/*.browser-check.json
```

Screenshots in `img/` (1440x900) and `og.png` (1200x630) are taken with headless Chromium.

## 4. Test

```bash
python3 -m http.server 8000                       # look at it, phone width too
python3 <sk-standards>/scripts/docs_check.py --repo . --tier 1 --tier 3
```

CI runs `validate-site` (CNAME and `.nojekyll` present, HTML well-formed, every internal link and
anchor resolves), `archify` (committed diagram HTML matches its JSON) and `docs-check` (this SOP's
evidence block). All must be green before merge.

## 5. Release / Deploy

A merge to `main` is the release: GitHub Pages serves the repo root (classic branch deploy).

- **Pages:** `gh api repos/smilinTux/skbackup-skworld-io/pages` shows `cname` and
  `https_enforced`.
- **DNS:** `skbackup.skworld.io CNAME smilintux.github.io`, proxied off, in the skworld.io zone.
- **Rollback:** revert the commit on `main`; Pages redeploys within minutes.

Front-end / Exposure: Tier N/A, a static site on GitHub Pages; no origin server, no listener.

## 6. Configuration / Usage

- Docs source: change the constants at the top of the `docs.html` script and the arguments in
  `.github/workflows/refresh-docs-manifest.yml` together.
- Adding a page: add it to `sitemap.xml` and link it from the nav.
- Writing style: no em or en dashes anywhere you author (generated Archify HTML excepted).

## 7. API / Reference

N/A - no API. The only outbound call is the docs viewer's unauthenticated GET to
`https://api.github.com/repos/smilinTux/skstacks/contents/v1/ansible/optional/skbackup` and raw
file fetches from `raw.githubusercontent.com`.

## 8. Troubleshooting

| Symptom | Check |
|---|---|
| Site 404 on the custom domain | `cat CNAME`; `gh api repos/smilinTux/skbackup-skworld-io/pages`; `dig +short skbackup.skworld.io CNAME` |
| Certificate error | Pages cert is issued after DNS resolves; `gh api .../pages` `https_certificate.state` |
| Docs viewer shows "fallback" | GitHub API rate limit (60/h per IP); the committed manifest is used, which is expected |
| Docs viewer empty | `DOCS_PATH` in `docs.html` no longer exists in skstacks |
| `archify` check red | A JSON was edited without regenerating its HTML; run the build in section 3 |

## 9. Maturity-tier + Version reference

- Maturity tier: `T0 - N/A (no key material)`.
- VERSION_LIFECYCLE phase: Shared (static site), no SemVer; `CHANGELOG.md` is dated.

<!-- docs-evidence
verified: 2026-12-31
checks:
  - name: CNAME names the documented domain
    run: test "$(cat CNAME)" = "skbackup.skworld.io"
  - name: Pages markers and SEO files present
    run: test -f .nojekyll && test -f robots.txt && test -f sitemap.xml && test -f llms.txt && test -f og.png
  - name: every Archify JSON has its generated HTML
    run: for j in diagrams/*.json; do test -f "${j%.json}.html" || exit 1; done
  - name: docs viewer points at the documented source
    run: grep -q 'const REPO        = "smilinTux/skstacks"' docs.html && grep -q 'v1/ansible/optional/skbackup' docs.html
  - name: every image the page shows exists
    run: for f in $(grep -oE 'src="img/[^"]+' index.html | cut -d'"' -f2); do test -f "$f" || exit 1; done
  - name: no em or en dashes in authored files
    run: ! grep -rIl -e "$(printf '\xe2\x80\x94')" -e "$(printf '\xe2\x80\x93')" --exclude-dir=.git --exclude-dir=.sk-standards --exclude='*.architecture.html' --exclude='*.dataflow.html' --exclude='*.workflow.html' .
-->
