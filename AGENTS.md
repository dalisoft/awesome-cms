# AGENTS

Contributor & AI-agent guide for `dalisoft/awesome-cms`.

## Automated CI Pre-Flight & Audit Checklist (MUST PASS)

Every external PR is audited automatically by `dalisoft/awesome-ci-action`. Verify **all** items below before opening or updating a PR so CI passes on the first try:

1. **Allowed files:** Edit only `README.md` (1 entry per PR).
2. **Markdown formatting (`rumdl`):** Run `rumdl fmt --config .rumdl.toml README.md` and verify `rumdl check --config .rumdl.toml README.md` exits 0.
3. **Signed commits:** Every commit MUST be GPG/SSH-signed (`git commit -S`).
4. **PR title:** Use Conventional Commits format, e.g. `docs(headless): add ExampleCMS`.
5. **Branch freshness (preferred):** Keep your branch up to date with `master`.
6. **Author eligibility:** GitHub account must be ≥ 60 days old and must have starred `dalisoft/awesome-cms`.
7. **Project / domain age (STRICT):** Domain (RDAP) or GitHub repo must be **≥ 45 days old** (and ≥ 15 GitHub stars for GitHub repos). Projects **≤ 15 days old** are strictly rejected and auto-closed.
8. **URL hygiene:** Direct canonical HTTPS URL only — no redirects, no UTM/ref/affiliate params, no URL shorteners, and no trailing `/`.
9. **No duplicates:** Case-insensitive `grep` against `README.md` before adding.

## Content & Section Rules

- **In scope:** Headless CMS, Admin CMS, Traditional CMS, Code CMS, DB-as-CMS, ERP, EMR, CRM, LMS, blog engines, and low-code/no-code internal-tools builders.
- **Out of scope:** Pure UI component libraries or admin dashboard templates (those belong in `awesome-ui-libraries`), Docker/PaaS hosts, coding agents, generic databases without admin UI, or archived/abandoned repos.
- **Table format:** Fill all columns (`Name`, `Framework`, `Repository`, `Website`, `License`) with direct canonical links, sorted alphabetically.
- **Language:** Website / docs must have an English version.

- **Status badges:** If an entry has a broken link, is in beta/unmaintained/deprecated/EOL, or commercial (matching the `## Status` legend in `README.md`), append the appropriate status badge right after `[Name](url)` (e.g. `⚠️`, `⛔️`, `❌`, `🛑`, `💲`). Never add `✅` (maintainer-only).
