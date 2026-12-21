# archon-lite-arena-c1

Scratch repository for arena contestant c1. Its Archon-Lite agent opens, repairs and merges real pull requests here. Only c1 uses this repository. Nothing here is production code.

## Reviewer

`review.yml` lets the GitHub Actions bot act as an independent reviewer: `gh workflow run review -R dunalduck0/archon-lite-arena-c1 -f pr=<n> -f event=REQUEST_CHANGES|APPROVE|COMMENT -f body="..."`. `main` requires the `test` check and one approval.
