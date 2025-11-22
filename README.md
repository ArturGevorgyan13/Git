<h1>Task</h1>

1. (Branching) Create a new branch from the main branch and add a small change to the project.
Show that the branch was created and that it contains one new commit.
2. (Commiting) Make several logically separate changes and commit each of them individually.
Show the commit history with clear messages.
3. (Merge) Imagine that another person made changes to the main branch.
Your branch should now have a conflict when merging.
Resolve the conflict and successfully complete the merge.
4. (Rebase) Update your branch using rebase on top of the main branch so that your commits are applied after the latest changes from the team.
Resolve any conflicts if they appear and finish the rebase.

I finish the task and this the history of commands i done:
git init
git status
git add .
git status
git commit -m "commit 0"
git status
git log
git status
git add .
git commit -m "commit 1"
git status
git log
git status
git add .
git commit -m "commit 2"
git log
git branch feature
git status
git log
git checkout feature
git branch
git status
git log
git status
git add .
git status
git log
git commit -m "commit1(feature)"
git log
git add .
git commit -m "commit 2(feature)"
git log
git status
git add .
git commit -m "commit 3(feature)"
git log
git checkout master
git log
git status
git add .
git commit -m "commit 3"
git log
git merge new_branch
git merge feature
git status
git add .
git status
git commit
git log
git log --oneline --graph --all
git branch
git log
git reset --hard HEAD~1
git log
git checkout feature
git log --oneline --graph --all
git branch
git rebase master
git status
git add .
git rebase --continue
git log --oneline --graph --all
git log
git checkout master
git log
git add .
git commit -m "commit 4"
git log
git log --oneline --graph --all