# BountyScout 🕵️

A GitHub Actions-powered bot that scans for active bounty issues across multiple repositories and posts them as new issues in your tracker.

## Features

- 🔍 Scans multiple GitHub repositories for open bounty issues
- 🏷️ Filters issues by bounty labels (e.g., `bounty`, `bug`, `help wanted`)
- 🚫 Avoids duplicates by tracking previously seen bounties
- 📬 Automatically creates new issues in your repository for each new bounty found
- ⏱️ Runs on a configurable schedule via GitHub Actions

## How It Works

1. **Scanning**: The bot fetches open issues from configured repositories
2. **Filtering**: It looks for issues with bounty-related labels
3. **Deduplication**: Compares against a local JSON file (`seen_bounties.json`) to avoid re-posting
4. **Posting**: Creates a new issue in your repository for each unseen bounty
5. **Tracking**: Updates the seen bounties list after each run

## Setup

### Prerequisites

- A GitHub repository where you want bounty alerts to appear
- A GitHub Personal Access Token (PAT) with `repo` scope

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/BountyScout.git
cd BountyScout
```

2. **Add your GitHub token as a repository secret**

   - Go to your repository → **Settings** → **Secrets and variables** → **Actions**
   - Click **New repository secret**
   - Name: `GITHUB_TOKEN`
   - Value: Your PAT with `repo` scope

3. **Configure target repositories**

   Edit the `REPOSITORIES` list in `scout_bounties.py`:

```python
REPOSITORIES = [
    "owner/repo1",
    "owner/repo2",
    # Add more repositories here
]
```

4. **Customize labels (optional)**

   Modify the `BOUNTY_LABELS` list in `scout_bounties.py`:

```python
BOUNTY_LABELS = ["bounty", "bug", "help wanted", "good first issue"]
```

### Usage

The bot runs automatically via GitHub Actions on a schedule (default: every 6 hours). You can also trigger it manually:

1. Go to your repository → **Actions** → **Bounty Scout**
2. Click **Run workflow** → **Run workflow**

## Configuration

### GitHub Actions Workflow

The workflow file is located at `.github/workflows/bounty-scout.yml`. You can adjust:

- **Schedule**: Change the `cron` expression (default: `0 */6 * * *` = every 6 hours)
- **Python version**: Update the Python version if needed

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `GITHUB_TOKEN` | GitHub PAT for API access | Required |
| `REPOSITORIES` | Comma-separated list of repos to scan | Configured in script |
| `BOUNTY_LABELS` | Comma-separated list of labels to match | Configured in script |

## Project Structure

```
BountyScout/
├── .github/
│   └── workflows/
│       └── bounty-scout.yml   # GitHub Actions workflow
├── scout_bounties.py           # Main scanning script
├── seen_bounties.json          # Tracks already-seen bounties
├── README.md                   # This file
└── requirements.txt            # Python dependencies (if any)
```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## License

MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This tool is for educational and organizational purposes. Always respect GitHub's API rate limits and terms of service.
