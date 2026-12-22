# repo-settings

Settings for the personal repos of yama6a: merge settings, branch protection, secret scanning and
the Renovate caller workflow. The pontiki-ab repos get theirs from
[pontiki-ab/gha](https://github.com/pontiki-ab/gha), which also holds the reusable workflows and
the Renovate template that these repos use.

Both scripts need `jq` and `gh` as the owner of the repos.

## `scripts/repo-settings.sh`

Applies the settings in the table at the top of the script to each repo:

- squash merges only, with the PR title as the commit title, auto-merge on, and the head branch
  deleted on merge
- Dependabot alerts off, because Renovate updates the dependencies
- secret scanning with push protection in every public repo
- a classic branch protection on the default branch with the required checks of the row, linear
  history, no force push and no deletion

A repo in the table that does not exist yet gets the line `missing, skipped`.

```bash
scripts/repo-settings.sh --dry-run   # print every call
scripts/repo-settings.sh             # apply, idempotent
scripts/repo-settings.sh --verify    # intended vs actual, exit 1 on mismatch
```

## `scripts/rollout-renovate-caller.sh`

Renders `templates/renovate.yaml` of pontiki-ab/gha, at tag `v2`, for each repo in its table.
Where the repo's `.github/workflows/renovate.yaml` differs, it opens an auto-merged PR with the
rendered file. Same flags as `repo-settings.sh`.

## Add a repo

Add a row to the table of each script, then run both scripts and both `--verify` runs. The
required checks are the job names of the repo's CI, as `ORG_CONVENTIONS.md` in pontiki-ab/gha
says.

The Renovate caller passes the repo secret `RENOVATE_TOKEN`. Personal repos have no organization
secrets, so set it on the repo before the rollout:

```bash
gh secret set RENOVATE_TOKEN -R yama6a/<repo>
```
