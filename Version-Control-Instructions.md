## Version Control Flow

🔹 Branching Strategy (Feature Branch Workflow)
Each person should follow a structured approach using branches.

### Visualization of Git Branches

![image](https://github.com/user-attachments/assets/9bea9cb7-c23a-4276-8a0e-3ce8b4f05e4e)

📌 General Flow With Example

> Run these commands in Visual Studio or VS Code console ( CTRL + ` to open console)

### Clone the Repo

> Initially to get the project on your local machine

1. git clone https://github.com/ShadowStacked/CYOA_Project.git (the repo on github.com)
2. cd CYOA_Project

### Create a Branch for a Task

> A copy of the main project where you can work on changes without affecting the original code

1. git checkout -b feature-character-attack 
2. (Use descriptive branch names like feature-ui, fix-bug-movement, etc.)

### Make Changes & Commit

> Make your changes/additions on your local copy of the project in the branch you just created, add the changes to stage them for commit, then commit them

1. Make your changes/additions
2. git add .
2. git commit -m "Added character attack functionality"

### Push the Branch to GitHub

1. git push origin feature-character-attack1. 

### Create a Pull Request (PR) on GitHub

> For reviewing the changes before merging them into the main branches code

1. Go to GitHub and open a pull request (PR).
2. Assign someone to review it.
3. Once approved, merge it into main.

### Pull Latest Changes Before Working Again

> Go to main branch on your local machine, pull the latest version from github

1. git checkout main
2. git pull origin main

* ✅ Always pull (git pull origin main) before starting new work
* ✅ Keeps your code up to date
* ✅ Prevents conflicts when merging later

## Handling Merge Conflicts

If GitHub says there’s a merge conflict, fix it by:


1. git checkout main
1. git pull origin main
1. git checkout feature-branch
1. git merge main

Then manually resolve conflicts and:


1. git add .
1. git commit -m "Fixed merge conflicts"
1. git push origin feature-branch
