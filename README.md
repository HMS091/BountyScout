# BountyScout 🕵️

Automated GitHub bounty scanner that monitors repositories for new bounty opportunities and creates GitHub Issues with the results.

## Features

- Scans multiple GitHub repositories for open bounty issues
- Tracks previously seen bounties to avoid duplicates
- Creates a summary issue with all new findings
- Configurable scan frequency via GitHub Actions

## Setup

1. **Fork this repository**
2. **Add Repository Secrets** (Settings → Secrets and variables → Actions):
   - `GH_TOKEN`: A GitHub Personal Access Token with `repo` and `issues:write` scopes
   - `REPOS_TO_SCAN`: Comma-separated list of repositories to scan (e.g., `Scottcjn/rustchain-bounties,UnitOneAI/SecuritySkills,Vonage/vonage-media-transformers-samples`)
3. **Enable GitHub Actions** in your fork
4. The workflow runs automatically every 6 hours, or you can trigger it manually from the Actions tab

## Configuration

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `GH_TOKEN` | Yes | GitHub token for API access |
| `REPOS_TO_SCAN` | Yes | Comma-separated list of repos to monitor |
| `ISSUE_TITLE` | No | Custom title for the summary issue (default: "🎯 Bounty Alert: {count} New Opportunities Found") |

### Scan Labels

The scanner looks for issues with these labels by default:
- `bounty`
- `help wanted`
- `good first issue`

You can customize this by modifying `BOUNTY_LABELS` in `scout_bounties.py`.

## How It Works

1. The GitHub Action runs `scout_bounties.py`
2. For each configured repository, it fetches open issues with bounty-related labels
3. New issues (not in `seen_bounties.json`) are collected
4. A summary issue is created in this repository with:
   - Scan timestamp
   - List of new bounties with links, comments count, and last update time
5. `seen_bounties.json` is updated to prevent duplicate reports

## Example Output

An issue will be created with content like:

```
### Active Bounty Scan Results

**Scan Time:** 2026-06-03 18:42 UTC

#### 1. [[CLAIM] Code review bounty - RustChain PR #6833](https://github.com/Scottcjn/rustchain-bounties/issues/13042)
- **Repository:** Scottcjn/rustchain-bounties
- **Comments:** 0
- **Last Updated:** 2026-06-03T18:39:36Z

...
```

## Development

### Prerequisites

- Python 3.8+
- `pip install requests`

### Local Testing

```bash
export GH_TOKEN=your_github_token
export REPOS_TO_SCAN="Scottcjn/rustchain-bounties,UnitOneAI/SecuritySkills"
python scout_bounties.py
```

## License

MIT
