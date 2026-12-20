## ⚠️ Disclaimer

This repository is maintained solely for educational and technical experimentation. Automated commits represent synthetic test data, not genuine development activity.

📜 All usage is subject to GitHub’s Terms of Service and Acceptable Use Policies.

📩 For any concerns, please open an issue.

---

# Automated PR Workflows

GitHub Actions workflows that automatically create, merge (`--merge`), and clean up small pull requests.

## Structure

| Path | Purpose |
|---|---|
| `.github/workflows/daily-pr.yml` | Daily counter PRs (`counter.txt`), 10–20/day on schedule (`04:15 UTC`) or manual `count` |
| `.github/workflows/scratch-pr.yml` | Daily scratch PRs (`scratch/`), 10–20/day on schedule (`14:25 UTC`) or manual `count` |
| `counter.txt` | Integer counter updated by `daily-pr.yml` |
| `scratch/` | Temporary `.txt` files added, updated, and deleted by `scratch-pr.yml` |

## Setup

- **Secrets:** `PR_TOKEN`, `GIT_USER_NAME`, `GIT_USER_EMAIL`
- **Repository:** Auto-delete head branches enabled; both workflows use merge commits (`--merge`).
