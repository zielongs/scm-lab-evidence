# Session 1 Reflection

Method: I used the Git command line for all local work.

## Q1. Why is commit history useful?
Commit history shows every change, who made it, and when. If a bug appears, I can look at the history and find which commit caused it. For example, my commit "Add .gitignore" shows when I told Git to ignore secret files. If a change is wrong, I can go back to the old version.

## Q2. Git and GitHub
Git is the tool on my computer that saves versions of my files. GitHub is a website that keeps a copy of my Git repository online. My scm-lab-evidence repository started on my computer with git init, and then I sent it to GitHub. My exercise repository, skills-introduction-to-github, was made on GitHub and I worked on it in the browser.

## Q3. Why use a pull request?
In the exercise, I worked on the branch my-first-branch and used a pull request. This protects main from wrong or unfinished changes. Other people can check my work before it goes into main. If I made a mistake, main is still safe.

## Q4. Which commands changed my computer and which changed GitHub?
These commands changed only my computer: git init, git add, git commit, git switch, git merge, git restore, git clone and git pull. The command git push changed GitHub, because it sent my commits online. The browser exercises (branch, commit, pull request, merge) also changed GitHub.

## Concept table
| Term | Definition |
|---|---|
| Repository | A project folder with all its history. |
| Working tree | The files I see and edit on my computer. |
| Staging area | A list of changes I choose for the next commit. |
| Commit | A saved snapshot with a message, author and date. |
| Branch | A separate line of work, so I can change things safely. |
| Merge | Joining the work of two branches together. |
| Remote | A copy of the repository on another server, for example origin on GitHub. |
| Push / Pull / Clone | Push: send my commits to GitHub. Pull: download new commits from GitHub. Clone: copy a repository from GitHub for the first time. |
