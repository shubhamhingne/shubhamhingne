# GitHub Standards Repository — Planning Note

> **Status:** Planned — do **not** build yet. This note defines the future
> `shubhamhingne/.github` repository.

## What it is

A special repo named **`.github`** under the account. Any community-health file it
contains becomes the **default** for every other repo that doesn't ship its own copy.
Build it once → consistent standards across the entire portfolio, zero duplication.

## Planned structure

```
.github/                               ← repo: github.com/shubhamhingne/.github
├── profile/
│   └── README.md                      (org-profile only — N/A for user accounts*)
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml
│   ├── feature_request.yml
│   └── config.yml
├── PULL_REQUEST_TEMPLATE.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CODE_OF_CONDUCT.md
├── SUPPORT.md
├── release.yml                        (auto-generated release-notes config)
├── dependabot.yml                     (template — see caveat)
├── labels.yml                         (canonical label set — see caveat)
└── workflows/
    ├── ci.reusable.yml                (reusable workflow, called via `uses:`)
    └── label-sync.yml                 (syncs labels.yml to repos)
```

## Contents → behavior

| Content | File | Inherited automatically? |
|---|---|---|
| Issue Templates | `ISSUE_TEMPLATE/*.yml` | ✅ Yes — default for repos without their own |
| PR Template | `PULL_REQUEST_TEMPLATE.md` | ✅ Yes |
| Security Policy | `SECURITY.md` | ✅ Yes |
| Contributing | `CONTRIBUTING.md` | ✅ Yes |
| Code of Conduct / Support | `CODE_OF_CONDUCT.md`, `SUPPORT.md` | ✅ Yes |
| Release Template | `release.yml` | ⚠️ Per-repo file, but keep canonical copy here to copy |
| Dependabot | `dependabot.yml` | ❌ **Not inherited** — must live in each repo's `.github/`. Keep template here. |
| Labels | `labels.yml` + `label-sync.yml` | ❌ **Not inherited** — sync via Action per repo |
| Actions | `workflows/*.reusable.yml` | ➰ Callable from any repo via `uses: shubhamhingne/.github/.github/workflows/...` |

## Caveats (the senior details)

- **\*Profile README:** for *user* accounts the profile README lives in the
  `username/username` repo (already built), **not** `.github`. The `profile/README.md`
  trick is org-only.
- **Dependabot & labels are not inherited.** GitHub only inherits *community health*
  files. Dependabot config and labels must be applied per-repo — so we keep canonical
  templates here and propagate them (label-sync Action; copy `dependabot.yml`).
- **Starter workflow templates** (the "New workflow" suggestions) are an **org-only**
  feature; for a user account we rely on **reusable workflows** instead.

## Build order

Build this **early in Phase 2** (Engineering Portfolio), before the flagships — so every
flagship inherits the standards from day one instead of retrofitting them.
