Welcome to the CYOA_Project wiki!

## Version Control Flow

🔹 Branching Strategy (Feature Branch Workflow)
Each person should follow a structured approach using branches.

📌 General Flow
Clone the Repo

sh
Copy
Edit
git clone https://github.com/your_username/your_repo.git
cd your_repo
Create a Branch for a Task

sh
Copy
Edit
git checkout -b feature-character-attack
(Use descriptive branch names like feature-ui, fix-bug-movement, etc.)

Make Changes & Commit

sh
Copy
Edit
git add .
git commit -m "Added character attack functionality"
Push the Branch to GitHub

sh
Copy
Edit
git push origin feature-character-attack
Create a Pull Request (PR) on GitHub

Go to GitHub and open a pull request (PR).
Assign someone to review it.
Once approved, merge it into main.
Pull Latest Changes Before Working Again

sh
Copy
Edit
git checkout main
git pull origin main
