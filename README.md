# Smart Home Embedded Project

Embedded C project for the TM4C123GH6PM (Tiva C), using IAR Embedded Workbench for Arm.

## 1. Clone the repository (first time only)

Install [Git](https://git-scm.com/downloads), then open Git Bash in the location where you want to keep the project.

```bash
git clone https://github.com/youssefhanyeng-sys/Smart_Home_Embedded_project.git
cd Smart_Home_Embedded_project
```

Each teammate should configure their own Git identity inside the repository (first time only):

```bash
git config user.name "YOUR NAME"
git config user.email "YOUR GITHUB EMAIL"
```

Use the email associated with your GitHub account (or your GitHub no-reply email). Accept the repository collaborator invitation before attempting to push, and authenticate with your own GitHub account.

## 2. Pull the latest code (before working)

Open Git Bash inside the cloned repository folder and run:

```bash
git switch main
git pull --ff-only origin main
```

Start with a clean working tree. If Git reports local changes or a divergent branch, commit or safely stash your changes and resolve the issue before continuing.

## 3. Push your changes

After editing and saving your code in IAR, run these commands from the repository folder:

```bash
git status
git add .
git commit -m "Describe your changes here"
git pull --rebase origin main
git push origin main
```

Replace the commit message with a short description of what you changed. Check the files in `git status` before staging and committing; do not commit generated build files, credentials, or personal IDE settings.

If the pull/rebase reports a conflict, resolve the conflicting files, stage them with `git add`, then run `git rebase --continue` before pushing. Do not force push to `main`.

## 4. Open and run in IAR

1. Open IAR Embedded Workbench for Arm.
2. Open `Home_Appliances/Home_Appliances/Home_Appliances.eww` via File > Open > Workspace.
3. Select the Debug configuration and ensure TivaWare is installed and include paths are correct.
4. Press F7 to build, connect the Tiva C board, then use Ctrl+D to download and debug and F5 to run.

## 5. Git command reference

| Command | Purpose |
| --- | --- |
| `git clone` | Download the repository for the first time |
| `git pull` | Get the latest remote changes |
| `git status` | Check local changes |
| `git add .` | Stage changes |
| `git commit -m "message"` | Save a local commit |
| `git push origin main` | Upload commits to GitHub |

Always pull before starting work, use clear commit messages, and communicate with teammates when editing the same files. For larger or overlapping changes, use separate feature branches and pull requests.
