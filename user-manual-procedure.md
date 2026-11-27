# User Manual Procedure: Create a GitHub Repository and Make a First Commit

This guide helps a first-semester computing student create a new GitHub repository, connect a local project folder, and push a first commit.

## Prerequisites
- A GitHub account at `https://github.com` and a working internet connection.
- Git installed on your computer.
- A local project folder containing at least one file (for example, `README.md` or `app.py`).
- A terminal open inside your project folder (such as Git Bash, Terminal, or Command Prompt).

## Procedure
1. Sign in to GitHub, open the new-repository page, enter a repository name without spaces, and select **Create repository**.
   - **Expected result:** GitHub opens the repository setup page and displays the HTTPS clone URL.
2. Run `git init` inside your local project folder.
   - **Expected result:** Git creates a hidden `.git` folder and initializes an empty local repository.
3. Run `git config --global user.name "Your Name"` using your own name.
   - **Expected result:** Git saves your author name for future commits with no error message.
4. Run `git config --global user.email "you@example.com"` using the email linked to your GitHub account.
   - **Expected result:** Git saves your commit email address with no error message.
5. Run `git add .` in the terminal.
   - **Expected result:** Git stages all project files in the current directory for commit.
6. Run `git commit -m "Initial commit"` in the terminal.
   - **Expected result:** Git records a snapshot of your staged files and prints the branch name and commit summary.
7. Run `git branch -M main` in the terminal.
   - **Expected result:** Your primary local branch is named `main`.
8. Run `git remote add origin https://github.com/<your-username>/<repo-name>.git` using your repository URL.
   - **Expected result:** Git links your local repository to the remote GitHub repository under the name `origin`.
9. Run `git push -u origin main` and complete browser or credential sign-in if prompted.
   - **Expected result:** Git uploads your commit to `main` on GitHub and prints a branch tracking message.

> **Screenshot Description:** Capture the terminal window after running `git push -u origin main`. The image should show the typed `git push -u origin main` command, the object transfer and compression lines, and the final line showing `main -> main` with no error text.

## Troubleshooting
- **Error:** `fatal: not a git repository (or any of the parent directories): .git` or `remote origin already exists`.
  - **Fix:** Confirm your terminal path points to the project folder rather than your home or Desktop folder before running Git commands. If `origin` was set earlier with a typo, run `git remote set-url origin <correct-url>` and retry `git push -u origin main`.
