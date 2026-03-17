# ReidClaude 26 - Progress Notes

## What We Did (Session 1 - March 17, 2026)

### 1. Connected Claude to GitHub
- Installed the **GitHub CLI** (a tool that lets Claude talk to GitHub)
- Logged in to GitHub account: **reidclaude26-ai**
- This lets Claude create repos, make commits, and open pull requests on your behalf

### 2. Fixed the PATH so tools are findable
- Added `C:\Program Files\GitHub CLI` to Windows PATH (so the system knows where gh.exe lives)
- Installed **Node.js** (required to run Claude Code as a command)
- Fixed a PowerShell script policy so npm could run
- Installed **Claude Code** globally with npm so it works inside Cursor

### 3. Set up the GitHub Repository
- Turned the `ReidClaude 26` folder into a **git repository** (git tracks changes to your files)
- Made the first **commit** (a snapshot of your files at that moment)
- Created a new GitHub repo called **ReidClaude-26** and pushed the files up to it
- Repo is live at: https://github.com/reidclaude26-ai/ReidClaude-26

### 4. Created Our First Pull Request
- Created a new **branch** called `add-claude-config` (a branch is a separate version of the code)
- Committed the Claude Code settings file (`.claude/settings.local.json`)
- Opened **Pull Request #1** on GitHub
- PR is live at: https://github.com/reidclaude26-ai/ReidClaude-26/pull/1

---

## Key Terms
- **Git** - tracks changes to your files over time
- **Commit** - a saved snapshot of your files
- **Branch** - a copy of the code where you can make changes safely
- **Pull Request (PR)** - a request to merge your branch changes into the main code
- **GitHub** - website that stores your code and manages PRs
- **npm** - a tool for installing coding packages (like an app store for developers)
- **PATH** - a Windows setting that tells the computer where to find programs

---

## Current Status
- Claude Code is working in Cursor
- GitHub is connected
- Repo: https://github.com/reidclaude26-ai/ReidClaude-26
- Branch: `add-claude-config` (PR open)
- Main branch: `master`
