# Smashmate — shared community health files

This is the Smashmate organisation's `.github` repository. Files in here
are inherited by every other repo in `github.com/Smashmate/*` that
doesn't define its own version.

## What's shared from here

| Path | Inherited where |
| --- | --- |
| `.github/ISSUE_TEMPLATE/` | Every repo's "New issue" picker |
| `.github/PULL_REQUEST_TEMPLATE.md` | Every repo's PR creation form (when added) |
| `CODE_OF_CONDUCT.md` | Linked from every repo's "Community" tab (when added) |
| `CONTRIBUTING.md` | Linked from every repo's "Community" tab (when added) |
| `SECURITY.md` | Every repo's "Security" tab (when added) |
| `SUPPORT.md` | Linked from every repo's "Community" tab (when added) |

## Per-repo overrides

A repo can override anything by placing the same file in its own tree.
**Important:** GitHub's rule for `ISSUE_TEMPLATE` is all-or-nothing — if
a repo has *any* template files of its own, it stops inheriting any
template from the org and only shows what's in the repo itself. So if a
repo needs one custom template, it should copy the rest from this repo
too. Keep org templates lean and generic to minimise the override
pressure.

For the other community health files (`CODE_OF_CONDUCT.md` etc.), the
override is per-file: the repo can override one and inherit the others.

## Visibility

This repo is **public**, which means its inherited files reach every
repo in the org — public and private alike. If it were private, only
private repos would inherit. Don't put anything secret in here.

## Adding / editing templates

```bash
git clone git@github.com:Smashmate/.github.git
cd .github
# edit .github/ISSUE_TEMPLATE/<name>.md
git add -A
git commit -m "chore: <what you changed>"
git push
```

Changes propagate to every repo in the org immediately — there's no
build / release step.

## Verification

After pushing, open any repo's "New issue" page (e.g.
https://github.com/Smashmate/smashmate-server/issues/new/choose) and
confirm the picker shows the templates from this repo.

The "Insights → Community Standards" page on each repo shows which
files came from here vs locally — useful when debugging an unexpected
override.
