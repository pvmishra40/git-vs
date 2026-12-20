# VS Code + Git Cheat Sheet (Check, Pull, Push)

## 1. Quick Status & Connection Checks
| Goal | VS Code UI | Terminal Command |
| :--- | :--- | :--- |
| Check repo & modified files | Source Control (`Ctrl+Shift+G` / `Cmd+Shift+G`) | `git status` |
| Check GitHub remote URL | Bottom-left / Source Control `...` > Remotes | `git remote -v` |
| Verify credentials work | Click **Sync Changes** (tests auth) | `git ls-remote origin` |
| Check current branch | Bottom-left branch indicator | `git branch` |
| View recent commits | Timeline view in Explorer / Git Graph | `git log --oneline -n 5` |

## 2. Pull (Download Remote Changes)
- **Fetch only (safe peek, no merge):** `git fetch origin`
- **Pull latest changes:** `git pull origin main` (or **Source Control > ... > Pull**)
- **Check if you're behind before pulling:** `git status -sb`

## 3. Stage, Commit & Push (Upload Changes)
1. **Stage files:** Click `+` next to files in Source Control, or run `git add .`
2. **Commit:** Type a message and press `Ctrl+Enter` (`Cmd+Enter` on Mac), or run `git commit -m "Describe change"`
3. **Push:** Click **Sync Changes** / **Push**, or run `git push origin main`

## 4. Useful VS Code Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) Actions
- `Git: Clone`
- `Git: Fetch`
- `Git: Pull`
- `Git: Push`
- `Git: Commit Staged`
- `Publish to GitHub`

## 5. 2-Minute Practice Drill
```bash
git status
git remote -v
echo "practice line" >> git-vscode-cheatsheet.md
git status
git diff
git add git-vscode-cheatsheet.md
git commit -m "Test commit workflow"
git pull --rebase origin main
git push
```
piyush kr mishra commits 
changing date 
piyush kr mishra ap bahot acche hai 
waise aj apne kya sikha ...