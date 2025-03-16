Welcome to the CYOA_Project wiki!

## Version Control Flow

🔹 Branching Strategy (Feature Branch Workflow)
Each person should follow a structured approach using branches.

### Visualization of Git Branches

#### main  ← (Stable project)
#### ├── feature-character-movement  ← (Someone works on movement)
#### ├── feature-attack-system  ← (Someone adds attack mechanics)
#### └── bugfix-health-bar  ← (Someone fixes the UI)

📌 General Flow With Example

> Run these commands in Visual Studio or VS Code console ( CTRL + ` to open console)

## Clone the Repo

> Initially to get the project on your local machine

1. git clone https://github.com/your_username/your_remote_repo.git (the repo on github.com)
2. cd your_remote_repo

## Create a Branch for a Task

> A copy of the main project where you can work on changes without affecting the original code

1. git checkout -b feature-character-attack 
2. (Use descriptive branch names like feature-ui, fix-bug-movement, etc.)

## Make Changes & Commit

1. Make your changes/additions
2. git add .
2. git commit -m "Added character attack functionality"

## Push the Branch to GitHub

1. git push origin feature-character-attack1. 

## Create a Pull Request (PR) on GitHub

1. Go to GitHub and open a pull request (PR).
2. Assign someone to review it.
3. Once approved, merge it into main.

## Pull Latest Changes Before Working Again

> Go to main branch on your local machine, pull the latest version from github

1. git checkout main
2. git pull origin main
