# gh-stale-branch

> Clear out the branches nobody has touched since they were merged.

**Status:** 🚧 In development

## Overview

Report and optionally delete branches already merged or untouched past a threshold, skipping anything with an open pull request or protection.

## Features

- Two independent criteria: merged into the base branch, or no commit since a cutoff date
- Refuses to touch protected branches, the default branch, or anything with an open PR
- Dry run by default; deletion needs `--delete` and confirmation of the affected count
- Per-branch report with last author, last commit date, merge state and PR link
- Optional `archive/<branch>` tag before deletion, so the commits stay reachable
- Planned as a scheduled GitHub Action that opens a report issue rather than deleting

## Stack

Go + go-github, go-git/go-git for local ref inspection, cobra, olekukonko/tablewriter.

## Usage

```bash
gh-stale-branch --repo owner/example --merged --stale-after 90d --dry-run
```

## License

MIT
