# SOP: Environment Backup to GitHub

## Purpose
To maintain a deterministic backup of the "Basic Setup" environment (skills and workflows) on GitHub.

## Inputs
- Source: `/Users/martindrendel/Desktop/SkillFolder`
- Destination: `https://github.com/martin741studio/basicantigravitysetup.git`

## Procedure

### 1. Initialization
- Navigate to the source directory.
- Run `git init` if `.git` does not exist.
- Add remote: `git remote add origin https://github.com/martin741studio/basicantigravitysetup.git`.

### 2. Configuration (One-time)
- Set local `user.name` and `user.email` to prevent commit failures.
- Create a `.gitignore` to exclude large/sensitive files.

### 3. Execution
- `git add .`
- `git commit -m "Initialize basic setup backup"`
- `git push -u origin main`

## Edge Cases
- **Permission Denied**: If SSH fails, use HTTPS or check GitHub Credential Manager.
- **Merge Conflicts**: Since this is a backup, use `--force` if the remote has irrelevant history and we want to overwrite it with the local "Source of Truth".
