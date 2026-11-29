# git-summary

A command-line tool that generates a human-readable summary of any Git repository — contributors, commit activity, most active files, branch count, and more.

## Why

Reading raw `git log` output to understand a repository's health and activity is tedious. `git-summary` gives you a clean, visual overview in one command.

## Features

- Total commit count and recent activity (last 30 days)
- Top contributors with visual bar chart
- Most actively changed files
- Branch count
- Last commit info (author, time, message)
- Busiest commit day of the week
- Run against **any local repository** with `--path`

## Installation

```bash
git clone https://github.com/anushri-dilip/git-summary.git
cd git-summary
python3 -m venv venv
source venv/bin/activate
pip install -e .

Usage

Run in any Git repository:
git-summary

Run against a specific repository:
git-summary --path /path/to/any/repo

Show more contributors and files:
git-summary --top 10

Example Output

==================================================
  Repository : my-project
  Commits    : 342
  Branches   : 5
  Recent (30d): 24 commits
  Busiest day: Monday
  Last commit: 2 hours ago by Alice
               "Fix null pointer in auth module"

  Top Contributors:
    ████████████████████   180  Alice
    ██████████░░░░░░░░░░    94  Bob
    ████░░░░░░░░░░░░░░░░    68  Carol

  Most Active Files:
    ████████████████████    47  src/core/engine.py
    ██████████░░░░░░░░░░    23  src/auth/login.py
==================================================

License

MIT

Once saved, commit and push directly to main:

```bash
git add README.md
git commit -m "Update README with full usage documentation and example output"
git push origin main