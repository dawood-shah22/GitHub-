Cloning a Git Repository and Viewing Commits
1. Introduction
Git is a distributed version control system used to track changes in files and manage source code projects.

Two important Git operations are:
1. Cloning a Repository: Creating a local copy of a remote Git repository.
2. Viewing Commits: Checking the history of changes made to a repository.
These operations help developers download projects, understand their history, and collaborate with other developers.
2. What is Git Cloning?
Git cloning is the process of copying an existing remote repository from platforms like GitHub to your local computer.

When you clone a repository, Git downloads:
- Project files and folders.
- Commit history.
- Branch information.
- Repository configuration.
Syntax
git clone <repository-url>
Example
git clone https://github.com/username/project.git
This command downloads the repository to your computer.
3. Steps to Clone a Git Repository
Step 1: Open GitHub
1. Visit GitHub.
2. Open the repository you want to download.
3. Click the Code button.
4. Copy the HTTPS repository URL.
Step 2: Open VS Code or Terminal

Open the terminal in VS Code.

Step 3: Clone the Repository

Run:
git clone https://github.com/username/project.git
Step 4: Enter the Repository Folder
cd project
Step 5: Check Repository Status
git status
This command displays the current status of your working directory.
4. What is a Git Commit?
A commit is a snapshot of changes made to a project at a particular point in time.

Each commit contains:
- Commit ID (hash).
- Author name.
- Commit date.
- Commit message.
- Changes recorded in that commit.
Example
git add .
git commit -m "Added network notes"
Here:
- git add . stages the changes.
- git commit saves the staged changes.
- -m adds a commit message.
5. Viewing Git Commits
Git provides different commands to view the commit history.
1. View Complete Commit History
git log
Displays:
- Commit ID.
- Author.
- Date.
- Commit message.
2. View Commits in One Line
git log --oneline
Displays commit history in a short format.

Example:
a1b2c3d Added network notes
e4f5g6h Updated README file
i7j8k9l Initial commit
3. View Detailed Commit Information
git show
Displays information about the latest commit, including the changes made.

To view a specific commit:
git show <commit-id>
4. View Commit History with Graph
git log --oneline --graph --all
This command displays commits in a graphical representation.

It helps understand branches and how they connect.
5. View the Latest Three Commits
git log -3
Displays the latest three commits.
6. Important Git Commands
Command	Description
git clone <URL>	Clones a remote repository
git status	Checks repository status
git add .	Stages changes
"git commit -m ""message"""	Creates a commit
git log	Displays commit history
git log --oneline	Displays short commit history
git show	Displays commit details
git log -3	Displays the latest three commits
git pull	Downloads and integrates remote changes
git branch	Lists local branches
7. Difference Between Git Clone and Git Pull
Git Clone	Git Pull
Downloads a repository for the first time.	Updates an existing local repository.
Creates a local repository.	Integrates remote changes.
Used when starting work on an existing project.	Used to get the latest changes.
Command: git clone	Command: git pull
8. Practical Example
![git clone practical example screenshot](<Screenshot 2026-12-26 175934.png>)




Suppose you want to download a project from GitHub and check its commit history.

Follow these steps:

Step 1: Clone the repository
git clone https://github.com/octocat/Hello-World.git
Step 2: Open the project folder
cd Hello-World
Step 3: Check repository status
git status
Step 4: View commit history
git log
Step 5: View commits in short format
git log --oneline
Step 6: View commit details
git show
You have now successfully cloned a Git repository and explored its commit history.
9. Advantages of Git Cloning and Viewing Commits
1. Makes it easy to download projects from GitHub.
2. Helps developers work on existing projects.
3. Maintains the complete project history.
4. Makes it easier to track changes.
5. Helps identify who made particular changes.
6. Supports collaboration between developers.
7. Helps understand project development over time.
10. Conclusion
Cloning a Git repository allows developers to create a local copy of a remote project. Viewing commits helps developers understand the history of changes made to that project