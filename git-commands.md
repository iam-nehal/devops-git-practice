
**Setup & Config:**

git --version
**What it does:** Checks if Git is installed and shows the version.

git config --global user.name "Nehal"
**What it does**: Sets your Git username for commits.

git config --global user.email
**What it does**: Sets your email for commits.

git config --list
What it does: Show all Git configuration settings.

**Basic Workflow**:

git init
What it does: Creates a new Git repository in the current folder.

git clone
What it does: Downloads a repository from GitHub to your local machine.
Example:
git clone https://github.com/username/repo.git

git add file-name
What it does: Adds files to the staging area before committing.

git commit -m "comment"
What it does: Saves a snapshot of staged changes.

git push 
What it does: Uploads commits from local repo to GitHub.
Example:
git push origin main

git push -u origin main
Uploads main branch to GitHub, -u :Sets upstream tracking so next time you can just run: git push

git pull
What it does: Downloads latest changes from remote repository.
Example:
git pull origin main

**Viewing Changes** **& History**

git status
What it does: Shows current state of files (modified, staged, untracked).

git log --oneline
What it does: Displays commit history in short format.

git diff 
What it does: Shows line-by-line changes in files.

git log
What it does:Show full commit history.

git show commit-id
What it does:View details of a specific commit.

**Branching:**

git branch
What is does:List branches

git branch branchname
What it does:create branch

git checkout -b branchname
What it does:Create and switch branch

git checkout branchname
What it does:Switch branch

git switch branchname
What it does:Modern branch switching

git switch -c branchname
What it does:Create & switch (modern way)

git branch -d branchname
What it does:Delete branch

git branch -M main
What it does:Renames your current branch to main
-m → rename branch
-M → force rename (even if branch exists)







