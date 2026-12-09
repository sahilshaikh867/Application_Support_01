# Let's convert this module into a proper **zero-to-hero Git practical**, starting from installation and ending with uploading your project to GitHub.

We will use:

- **Operating System:** Linux VM
- **Version Control:** Git
- **Remote Repository:** GitHub
- **Terminal:** Linux terminal
- **Project:** DevOps Git Practical

I'll explain what to do, why we do it, the exact commands, expected outputs, and how to troubleshoot errors.

# **Module 01 – Git Introduction: Practical Guide**

## **Practical roadmap**

1. **Step 1 – Prepare Linux VM**

   Update packages and check your environment.
2. **Step 2 – Install Git**

   Install Git and verify the installation.
3. **Step 3 – Configure Git**

   Set username and email.
4. **Step 4 – Create your first project**

   Create folders and project files.
5. **Step 5 – Initialize Git**

   Create a local Git repository.
6. **Step 6 – Understand Git workflow**

   Working directory → Staging → Local repository.
7. **Step 7 – Commit and check history**

   Save changes and inspect commits.
8. **Step 8 – Connect GitHub**

   Create a remote repository and connect it.
9. **Step 9 – Push and pull**

   Upload and download project changes.
10. **Step 10 – Branching and merging**

    Practice working with multiple branches.

## **Step 1 – Prepare your Linux VM**

First, open your Linux terminal.

Check which operating system you are using:

```
cat /etc/os-release
```

Check your current user:

```
whoami
```

Check your current directory:

```
pwd
```

Update your system packages.

**For Ubuntu/Debian:**

```
sudo apt update
sudo apt upgrade -y
```

**For Amazon Linux 2023 / RHEL:**

```
sudo dnf update -y
```

Why are we doing this?

- To refresh package information.
- To install the latest available package updates.
- To prepare the environment for Git installation.

## **Step 2 – Install Git**

For Ubuntu/Debian:

```
sudo apt install git -y
```

For Amazon Linux 2023:

```
sudo dnf install git -y
```

For RHEL-based systems, use the appropriate package manager available on your version.

Verify installation:

```
git --version
```

Expected output will look similar to:

```
git version 2.x.x
```



Checkpoint 1

&#x20;Git is installed successfully.



## **Step 3 – Configure Git**

Git needs to know who is creating commits.

Configure your username:

```
git config --global user.name "Sahil Shaikh"
```

Configure your email:

```
git config --global user.email "your-email@example.com"
```

Use an email associated with your GitHub account if you want your commits linked to that account.

Check configuration:

```
git config --global --list
```

Expected output:

```
user.name=Sahil Shaikh
user.email=your-email@example.com
```

Understand these options:

| Command      | Purpose                                    |
| ------------ | ------------------------------------------ |
| `--global`   | Applies configuration to your user account |
| `user.name`  | Sets commit author name                    |
| `user.email` | Sets commit author email                   |

## **Step 4 – Create your first Git project**

Let's create a practical project.

```
mkdir git-practical
```

Enter the directory:

```
cd git-practical
```

Check location:

```
pwd
```

Create three files:

```
touch index.html
touch style.css
touch README.md
```

Check files:

```
ls -l
```

Expected structure:

```
git-practical/
│
├── index.html
├── style.css
└── README.md
```

Add content to the files:

**index.html**

```
cat > index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>My First Git Project</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Hello Git and GitHub!</h1>
    <p>This is my first Git practical.</p>
</body>
</html>
EOF
```

**style.css**

```
cat > style.css <<'EOF'
body {
    background-color: lightblue;
    text-align: center;
    font-family: Arial;
}
EOF
```

**README.md**

```
cat > README.md <<'EOF'
# Git Practical Project

This is my first project using Git.

## Technologies
- Git
- GitHub
- Linux

## Purpose
Learning version control step by step.
EOF
```

Verify the contents:

```
cat index.html
cat style.css
cat README.md
```

## **Step 5 – Initialize your Git repository**

Now we will convert our normal project folder into a Git repository.

Run:

```
git init -b main
```

Expected output:

```
Initialized empty Git repository
```

What happened?

Git created a hidden `.git` directory.

Check it:

```
ls -la
```

You should see:

```
.git
index.html
style.css
README.md
```

Check repository status:

```
git status
```

You should see your three files listed as untracked.

**Important concept:** `git init` initializes the local repository. It does not upload anything to GitHub.

## **Step 6 – Understand the Git working directory**

Now we will understand the three local stages of Git.

**Working Directory**

Files you create or modify

git add

**Staging Area**

Changes selected for commit

git commit

**Local Repository**

Committed project history

git push

**Remote Repository**

GitHub repository

### **6.1 Check working directory changes**

```
git status
```

### **6.2 Add one file to staging**

```
git add index.html
```

Check status:

```
git status
```

Now `index.html` should be staged, while the other files remain untracked.

### **6.3 Add all files to staging**

```
git add .
```

Check:

```
git status
```

Now all three files should be staged.

### **6.4 Understand the staging area**

```
git diff
```

This displays unstaged changes.

To see staged changes:

```
git diff --staged
```

At this point, because all changes are staged, the second command should display your staged file differences.

## **Step 7 – Create your first Git commit**

A commit saves the staged changes into your local Git history.

Run:

```
git commit -m "Initial commit - Create Git practical project"
```

Expected output will look similar to:

```
[main (root-commit) abc1234] Initial commit
 3 files changed
```

Check status:

```
git status
```

Expected:

```
nothing to commit, working tree clean
```

Congratulations! Your first Git commit is complete.

## **Step 8 – Check Git history**

Run:

```
git log
```

This displays detailed commit information.

For a shorter view:

```
git log --oneline
```

To see the branch and commit graph:

```
git log --oneline --all --graph
```

To check the current branch:

```
git branch
```

Expected:

```
* main
```

## **Step 9 – Modify a file and create another commit**

Let's simulate a developer making a new change.

```
echo "<!-- Updated project using Git -->" >> index.html
```

Check what changed:

```
git status
```

View the difference:

```
git diff
```

Stage the modification:

```
git add index.html
```

Commit it:

```
git commit -m "Update homepage HTML"
```

Check history:

```
git log --oneline
```

You should now see two commits.

This demonstrates how Git maintains project history over time.

## **Step 10 – Create a GitHub remote repository**

Now we will connect your local Git repository to GitHub.

[GitHub for Vibe Coders - Repo, Commit, Push, Branch Explained | ctrlship](https://images.openai.com/static-rsc-4/DIeXf2IOZT6PFj_Z1pGBfgEvIVxzypCz0iSUU1KWI8R7wq1vCQ-XQSKkx3wPd9HSNM3EeANQHmIrE68u3xdgnLoNNJoPHjP_O5U3yDy8IJLM268cFKPSLXSgkEWgcy7mlomCUApmpBE3CywgbxJ9UUkL9OptNfhYPz78Wwu74hU?purpose=inline)

[ctrlship.dev](https://ctrlship.dev/blog/github-for-vibe-coders?utm_source=chatgpt.com)

1. Open [GitHub](https://github.com/?utm_source=chatgpt.com).
2. Sign in to your account.
3. Click the `+` icon.
4. Select **New repository**.
5. Enter repository name:

```
git-practical
```

6. Select Public or Private.
7. For this practical, leave README, `.gitignore`, and license initialization unchecked.
8. Click **Create repository**.

You now have an empty GitHub repository.

Copy its HTTPS URL. It will look like:

```
https://github.com/YOUR_USERNAME/git-practical.git
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## **Step 11 – Connect your local repository to GitHub**

Inside your Linux VM, make sure you are in the project directory:

```
cd ~/git-practical
```

Add the remote:

```
git remote add origin https://github.com/YOUR_USERNAME/git-practical.git
```

Check the remote:

```
git remote -v
```

Expected structure:

```
origin  https://github.com/YOUR_USERNAME/git-practical.git (fetch)
origin  https://github.com/YOUR_USERNAME/git-practical.git (push)
```

What is `origin`?

`origin` is simply the conventional name given to the remote repository.

## **Step 12 – Push your code to GitHub**

First, confirm your branch:

```
git branch
```

Push your local main branch:

```
git push -u origin main
```

The first push may ask for authentication.

**Important: GitHub no longer accepts your normal account password for HTTPS Git operations.**

Use a Personal Access Token (PAT) when Git prompts for your password.

Create a token:

1. Open GitHub.
2. Go to Settings.
3. Open Developer settings.
4. Select Personal access tokens.
5. Select Fine-grained tokens.
6. Generate a new token.
7. Give it access to your `git-practical` repository.
8. Grant Contents permission with Read and write access.
9. Generate the token and copy it securely.

When prompted:

```
Username: YOUR_GITHUB_USERNAME
Password: YOUR_PERSONAL_ACCESS_TOKEN
```

The password prompt expects your token, not your GitHub account password. The terminal may not display characters while you type or paste the token; that is normal.

Never share or commit your token.

Verify your GitHub repository in the browser. You should see:

```
git-practical/
│
├── index.html
├── style.css
└── README.md
```



Checkpoint 2

&#x20;Your local project is now available on GitHub.



## **Step 13 – Understand Git Pull and Fetch**

Imagine another developer makes a change to the GitHub repository.

You need to download those changes.

First, fetch:

```
git fetch origin
```

This downloads remote updates but does not merge them into your current branch.

Check remote branches:

```
git branch -a
```

Now pull:

```
git pull origin main
```

**Difference:**

| Command     | What it does                          |
| ----------- | ------------------------------------- |
| `git fetch` | Downloads remote updates              |
| `git pull`  | Fetches and integrates remote updates |

For practice, edit your README directly on GitHub using the pencil icon, add a new line, and commit the change.

Then run:

```
git pull origin main
```

Check your local README:

```
cat README.md
```

You should see the change made through GitHub.

## **Step 14 – Practice Git Branching**

In real projects, developers generally do not directly experiment on the production branch.

They create separate branches.

Check existing branches:

```
git branch
```

Create a feature branch:

```
git branch feature-login
```

Switch to it:

```
git switch feature-login
```

Alternatively, create and switch in one command:

```
git switch -c feature-login
```

Verify:

```
git branch
```

Expected:

```
* feature-login
  main
```

Create a new file:

```
touch login.html
```

Add content:

```
cat > login.html <<'EOF'
<html>
<head>
    <title>Login Page</title>
</head>
<body>
    <h1>Welcome to Login Page</h1>
</body>
</html>
EOF
```

Stage and commit:

```
git add login.html
git commit -m "Add login page"
```

Check history:

```
git log --oneline
```

Your login page is committed on the feature branch.

## **Step 15 – Merge Feature Branch into Main**

First switch to main:

```
git switch main
```

Merge the feature branch:

```
git merge feature-login
```

Check the files:

```
ls -l
```

You should now see:

```
git-practical/
│
├── index.html
├── style.css
├── README.md
└── login.html
```

Push the merged changes:

```
git push origin main
```

Delete the feature branch after successful merging:

```
git branch -d feature-login
```

Verify:

```
git branch
```

**What did we learn?**

- A branch provides an independent line of development.
- Developers can work on features separately.
- Merge integrates changes into another branch.
- GitHub can host this collaboration using Pull Requests.

## **Step 16 – Understand Git Ignore**

In real-world projects, some files should not be uploaded to GitHub.

Examples:

- Password files
- Environment variables
- Dependency directories
- Temporary files
- Application build files

Create a `.gitignore` file:

```
touch .gitignore
```

Add the following:

```
cat > .gitignore <<'EOF'
.env
*.log
node_modules/
dist/
build/
EOF
```

Check its contents:

```
cat .gitignore
```

Create a sample environment file:

```
touch .env
```

Check Git status:

```
git status
```

The `.env` file should not appear as an untracked file.

Commit `.gitignore`:

```
git add .gitignore
git commit -m "Add gitignore configuration"
```

Push:

```
git push origin main
```

**Important:** `.gitignore` does not automatically untrack files that were committed previously. If a file is already tracked, you must remove it from Git's index separately.

## **Step 17 – Clone a GitHub repository**

Cloning means downloading a repository to your local computer, including its Git history.

Move outside your project directory:

```
cd ..
```

Clone your GitHub repository:

```
git clone https://github.com/YOUR_USERNAME/git-practical.git
```

Enter the cloned directory:

```
cd git-practical
```

Check repository status:

```
git status
```

Check remote:

```
git remote -v
```

Check commit history:

```
git log --oneline
```

You have now learned how to download an existing GitHub repository.

## **Step 18 – Practice Git Troubleshooting**

These are important commands for real-world DevOps work.

| Problem                        | Solution                                           |
| ------------------------------ | -------------------------------------------------- |
| `not a git repository`         | Run `cd` into the correct project directory.       |
| `Author identity unknown`      | Configure `user.name` and `user.email`.            |
| `remote origin already exists` | Check `git remote -v`.                             |
| `Permission denied`            | Verify authentication and repository permissions.  |
| `403 error`                    | Check token permissions and repository access.     |
| `rejected non-fast-forward`    | Fetch and integrate remote changes before pushing. |
| `nothing to commit`            | Check whether files have actually changed.         |
| Merge conflict                 | Resolve conflicting files and complete the merge.  |

### **Important troubleshooting commands**

```
git status
```

Shows the current state of your working directory.

```
git remote -v
```

Shows remote repository URLs.

```
git branch -a
```

Shows local and remote branches.

```
git diff
```

Shows unstaged changes.

```
git diff --staged
```

Shows staged changes.

```
git log --oneline --all --graph
```

Displays repository history graphically in the terminal.

# **Part 10 – Final Project Structure**

After completing the practical, your project should look similar to this:

```
git-practical/
│
├── .git/
│
├── .gitignore
├── README.md
├── index.html
├── style.css
└── login.html
```

Your GitHub repository should contain the project files and commit history. The `.git` directory remains local and is not uploaded as a normal project folder.

# **Part 11 – Important Git Commands Revision**

These are the commands you should practise until you can use them without referring to notes.

| Command                      | Purpose                        |
| ---------------------------- | ------------------------------ |
| `git --version`              | Check Git installation         |
| `git config --global --list` | Check Git configuration        |
| `git init`                   | Initialize repository          |
| `git status`                 | Check repository status        |
| `git add .`                  | Stage all eligible changes     |
| `git commit -m "message"`    | Create commit                  |
| `git log`                    | View commit history            |
| `git diff`                   | Compare unstaged changes       |
| `git branch`                 | List branches                  |
| `git switch -c dev`          | Create and switch branch       |
| `git merge dev`              | Merge branch                   |
| `git remote -v`              | Show remote URLs               |
| `git push`                   | Upload commits                 |
| `git pull`                   | Download and integrate changes |
| `git fetch`                  | Download remote updates        |
| `git clone URL`              | Clone repository               |

# **Part 12 – Your Practical Assignment**

Complete these tasks yourself without copying commands blindly.

**Git practical checklist**

0/20 completed

Install Git on Linux VM.

Configure Git username and email.

Create a project named devops-project.

Create index.html, Dockerfile and README.md.

Initialize a Git repository.

Check working directory using git status.

Stage only README.md.

Stage all remaining files.

Create your first commit.

Make a change and create a second commit.

Create a feature branch.

Create a file on the feature branch.

Merge the feature branch into main.

Create a .gitignore file.

Create a GitHub repository.

Connect your Linux repository to GitHub.

Push your project to GitHub.

Make a change on GitHub and pull it locally.

Clone the repository into another directory.

Inspect the complete Git commit history.

Reset checklist

# **Part 13 – Interview Questions to Practise**

1. What is Git?
2. What is the difference between Git and GitHub?
3. Why is Git called a distributed version control system?
4. What happens internally when you execute `git init`?
5. What is the difference between `git add` and `git commit`?
6. What is the staging area?
7. What is the difference between `git fetch` and `git pull`?
8. What is the difference between cloning and forking?
9. What is a Git branch?
10. How do you resolve a merge conflict?
11. What is the purpose of `.gitignore`?
12. How does Git integrate with Docker, Terraform and Kubernetes?

# **Part 14 – What Comes Next?**

Once you complete this module, follow this learning sequence:

01

**Git Introduction and Fundamentals**

02

**Git Installation and Basic Commands**

Configuration, init, add, commit, status, log and diff.

03

**GitHub Authentication and Remote Repositories**

HTTPS tokens, SSH keys, push, pull and clone.

04

**Advanced Git**

Branching, merging, rebasing, stash, reset and revert.

05

**Real-World GitHub Project**

Feature branches, Pull Requests, code reviews and conflict resolution.

06

**Git with DevOps**

GitHub Actions, Docker builds, Terraform and Kubernetes deployment pipelines.

**My recommendation:** Don't rush through all the commands in one day. First complete Steps 1–12 and successfully push your project to GitHub. Then practise branches, merging, pulling and cloning.

Useful official learning resources:

- [Pro Git – Free Book](https://git-scm.com/book/en/v2?utm_source=chatgpt.com)
- [GitHub Documentation](https://docs.github.com/en?utm_source=chatgpt.com)
- [Interactive Git Branching Practice](https://learngitbranching.js.org/?utm_source=chatgpt.com)

Your goal is not just to memorize Git commands. Your goal is to understand the complete journey:

**Developer writes code → Git tracks changes → Commit saves history → GitHub stores the shared repository → CI/CD automates deployment.**

That's the foundation of Git in real-world DevOps.
