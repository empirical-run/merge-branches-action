# Merge branches action

This action syncs branches from your application repository to your Empirical test repository. When a PR is merged, it automatically merges the corresponding branches in your test repo to keep them in sync.

## Usage

Add this workflow to your repository at `.github/workflows/merge-branches.yml`:

```yml
name: Merge branches in Empirical test repo

on:
  pull_request:
    types: [closed]

jobs:
  auto-merge:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - name: Merge branches in Empirical
        uses: empirical-run/merge-branches-action@v1
        with:
          auth-key: ${{ secrets.EMPIRICALRUN_KEY }}
```

## Inputs

- **auth-key** (required): Authentication key for the Empirical API. Store this as a GitHub secret.

## Versioning

Use `@v1` to receive backwards-compatible fixes without automatically adopting
breaking releases. Pin an exact version such as `@v1.0.0` when you need an
unchanging release reference.

## How it works

When a pull request is merged:
1. The action extracts the base branch (e.g., `main`) and the merged branch (e.g., `feature-branch`)
2. It calls the Empirical API, which merges the open pull request from the matching branch in your test repository. A closed pull request is left unmerged. A draft pull request fails the step: mark it ready or close it.
3. This keeps your test repository in sync with your application repository
