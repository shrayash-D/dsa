# How to put this curriculum on GitHub (PowerShell commands)

1. Initialize git and make the first commit:

```powershell
cd "c:\Users\2460715\OneDrive - Cognizant\Desktop\dsa"
git init
git add .
git commit -m "Add DSA curriculum"
```

2. Create a GitHub repository (on github.com). Then add it as remote. Replace `<your-repo-url>` with the HTTPS or SSH URL GitHub shows you.

```powershell
# HTTPS example
git remote add origin https://github.com/<your-username>/<repo-name>.git
# or SSH example
# git remote add origin git@github.com:<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

Notes:
- If using HTTPS, Git may prompt for username/password or a personal access token (PAT). For secure usage create a PAT with `repo` scope and use it when prompted.
- If you want, I can generate a `LICENSE` (MIT/Apache) and a `CHANGELOG.md` too.

If you'd like, I can run `git init` here locally for you. I cannot push to your GitHub without your remote and authentication, so you'll need to perform the `git push` step or provide a remote and credentials through your environment.