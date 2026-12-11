# A New Git Project: Save, Track, and Share Your Work

*By Daniel Conte*

Lost an afternoon of work because a file was overwritten, or ended up with a folder full of files named `final`, `final2`, and `final3`? You're not alone. The crucial need for Git clicked for me when I started working with other coders all working on the same project. It allowed us to test all the different contributions, while keeping the option to return to the original, unmodified code. It is vital for professional software development. In this guide, you will set up Git, use it to track a small project, and put that project on GitHub so you can share it with others.

## Contents

- [1. What you'll learn](#1-what-youll-learn)
- [2. Before you start](#2-before-you-start)
- [3. Step by step](#3-step-by-step)
- [4. Common mistakes and how to fix them](#4-common-mistakes-and-how-to-fix-them)
- [5. Check your understanding](#5-check-your-understanding)
- [6. Quick reference](#6-quick-reference)
- [Answer key](#answer-key)
- [Next up](#next-up)

## 1. What you'll learn

By the end of this guide, you will be able to:

1. Install Git and configure it with your name and email.
2. Turn an ordinary folder into a Git repository and record changes with `git add` and `git commit`.
3. Read your project's history with `git status` and `git log --oneline`.
4. Publish your project to a new GitHub repository with `git push`.

**Estimated time:** 30–45 minutes, including installation.

## 2. Before you start

**What is Git?** Git is a tool that keeps a history of the files in a project, so you can see what changed, when, and why. Think of it like saving each draft of a story you're writing. When you want to try out a new plot direction, or perhaps introduce a new character, you can do so with the security of knowing that if your changes mess up what is already written, you can go back to where you were instead of starting over.

**GitHub** is a website that stores a copy of your Git project online, so you can back it up, share it, and work with other people. Git runs on your computer; GitHub lives on the web.

### Install Git

- **Windows:** Download the installer from https://git-scm.com/downloads and accept the default options. This also installs **Git Bash**, a terminal program. Use Git Bash for every command in this guide.
- **Mac:** Open the **Terminal** app and type `git --version`. If Git is not installed, macOS will offer to install the Command Line Developer Tools; click Install. You can also download Git from https://git-scm.com/downloads.

To check that it worked, run this in your terminal:

```bash
git --version
```

**What you should see:** a line like `git version 2.47.1`. Your number may be different, and that is fine.

### Create a GitHub account

Go to https://github.com and sign up for a free account. Write down your username; you will need it later.

### Tell Git who you are (one-time setup)

Git labels every save with a name and email. Use the same email you used for GitHub. Replace the example values with your own, and keep the quotation marks:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

The third line tells Git to name your main line of work `main`, which matches what GitHub uses. You only need to do this setup once per computer.

**What you should see:** nothing. No message means it worked. To double-check, run `git config --global --list`.

## 3. Step by step

Type each command, press Enter, and compare your screen to the “What you should see” note before moving on.

### Step 1. Make a project folder and a file

```bash
cd ~
mkdir my-first-repo
cd my-first-repo
echo "# My First Repo" > README.md
```

`mkdir` makes a folder, `cd` moves you into it, and the `echo` line creates a file called `README.md` with one line of text in it.

**What you should see:** no output. Run `ls` to list the folder's contents, and you should see `README.md`.

### Step 2. Start tracking the folder with git init

```bash
git init
```

**What you should see:** `Initialized empty Git repository in .../my-first-repo/.git/`. Git has created a hidden `.git` folder where it will keep your project's history. You don't need to open or edit it.

### Step 3. Check the status

```bash
git status
```

**What you should see:** `On branch main`, `No commits yet`, and `README.md` listed under **Untracked files**, often in red. “Untracked” means Git can see the file but isn't saving its history yet. When in doubt, run `git status`.

### Step 4. Stage the file with git add

```bash
git add README.md
```

Staging is like putting items in a box before you seal it. You choose which changes go into your next save. (To stage everything in the folder at once, use `git add .`)

**What you should see:** no output. Run `git status` again: `README.md` is now under **Changes to be committed**, often in green.

### Step 5. Save a snapshot with git commit

```bash
git commit -m "Add README"
```

The `-m` flag adds a message describing the change. Good messages are short and say what you did, like “Add README” or “Fix typo in title.”

**What you should see:** a line like `[main (root-commit) a1b2c3d] Add README` followed by `1 file changed, 1 insertion(+)`. Congratulations, that's your first save point.

### Step 6. Look at your history

```bash
git log --oneline
```

**What you should see:** one line, such as `a1b2c3d (HEAD -> main) Add README`. The seven characters at the start are a short ID for that commit. Yours will be different.

### Step 7. Make a change and commit again

```bash
echo "This is my first Git project." >> README.md
git status
git add README.md
git commit -m "Add project description"
git log --oneline
```

Notice the double `>>`. It adds a line to the end of the file instead of replacing what's there.

**What you should see:** `git status` shows `modified: README.md`. After the commit, `git log --oneline` shows two lines, with the newest commit at the top.

### Step 8. Create an empty repository on GitHub

On GitHub, click the **+** in the top-right corner and choose **New repository**. Name it `my-first-repo`, choose Public or Private, and **leave every box unchecked** (no README, no .gitignore, no license). Then click **Create repository**.

**What you should see:** a page titled “Quick setup” with a web address ending in `.git`. Copy the HTTPS address. It looks like `https://github.com/your-username/my-first-repo.git`.

### Step 9. Connect your folder to GitHub and push

Back in your terminal, run these three commands. Paste your own address in the first one:

```bash
git remote add origin https://github.com/your-username/my-first-repo.git
git branch -M main
git push -u origin main
```

`git remote add origin` gives your GitHub repository a nickname, `origin`. `git branch -M main` makes sure your branch is called `main` (it already is if you did the one-time setup, so this just confirms it). `git push -u origin main` uploads your commits and remembers where to send them, so next time you can just type `git push`.

**About signing in:** GitHub no longer accepts your account password for pushes from the terminal. The first time you push, one of these will happen:

- **Windows:** Git Credential Manager (installed with Git) opens a browser window. Sign in to GitHub and approve the request.
- **Mac or any system:** If you are asked for a password, paste a **personal access token** instead. Create one on GitHub under **Settings → Developer settings → Personal access tokens**. Copy it right away; GitHub only shows it once. Nothing appears on screen as you paste; that's normal.
- **Alternative:** Install the GitHub CLI (https://cli.github.com) and run `gh auth login` once. It sets up sign-in for you.

**What you should see:** a few lines ending with something like `* [new branch] main -> main` and `branch 'main' set up to track 'origin/main'`. Refresh your GitHub page and your README will be there, with both commits in the history.

## 4. Common mistakes and how to fix them

### “fatal: not a git repository”

**Symptom:** You run a Git command and see `fatal: not a git repository (or any of the parent directories): .git`.

**Why it happens:** Your terminal is in a different folder from your project, often your home folder. Git only works inside a folder where you have run `git init`.

**Fix:** Move into your project folder and try again. Run `pwd` to see where you are now.

```bash
cd ~/my-first-repo
git status
```

### Your commit didn't happen

**Symptom:** After `git commit`, you see either `Author identity unknown` / `Please tell me who you are`, or `nothing added to commit but untracked files present`.

**Why it happens:** In the first case, Git doesn't know your name and email yet. In the second, you skipped `git add`, so there was nothing in the “box” to save. Don't worry; you're not the only one who has done this.

**Fix:** For the first message, run the two `git config --global` commands from Section 2, then commit again. For the second, stage your file first:

```bash
git add README.md
git commit -m "Add README"
```

### Push rejected or authentication failed

**Symptom:** `git push` shows `! [rejected] main -> main (fetch first)`, or `remote: Support for password authentication was removed` followed by `fatal: Authentication failed`.

**Why it happens:** A rejected push usually means the GitHub repository already has a commit your computer doesn't, often because a README box was checked when you created it. Authentication fails when you type your GitHub password instead of a token.

**Fix:** For a rejected push on a brand-new practice repository, the simplest fix is to delete the GitHub repository and make a new, completely empty one (Step 8). (Later, you'll learn `git pull` for this.) For authentication, use a personal access token, Git Credential Manager, or `gh auth login`, as described in Step 9.

## 5. Check your understanding

**1.** You edited `notes.txt` and ran `git commit -m "Update notes"`, but Git says there's nothing to commit. What did you forget?

- A) `git init`
- B) `git add notes.txt`
- C) `git push`
- D) `git log`

**2.** Which command shows a short, one-line-per-commit history of your project?

- A) `git status`
- B) `git log --oneline`
- C) `git history`
- D) `git show --all`

**3.** True or false: When GitHub asks for a password during `git push`, you should type your GitHub account password.

**4.** **Hands-on:** In `my-first-repo`, create a new file called `ideas.txt` containing one line of text. Commit it with the message “Add ideas file” and push it to GitHub. Then run `git log --oneline`. How many commits do you see?

## 6. Quick reference

| Command | What it does |
| --- | --- |
| `git --version` | Check that Git is installed |
| `git config --global user.name "Name"` | Set the name attached to your commits (once per computer) |
| `git config --global user.email "email"` | Set the email attached to your commits (once per computer) |
| `git init` | Start tracking the current folder as a Git repository |
| `git status` | Show which files are changed, staged, or untracked |
| `git add <file>` | Stage a file for the next commit (`git add .` stages everything) |
| `git commit -m "message"` | Save a snapshot of staged changes with a message |
| `git log --oneline` | Show commit history, one line per commit |
| `git remote add origin <url>` | Connect your local repository to one on GitHub |
| `git branch -M main` | Rename the current branch to `main` |
| `git push -u origin main` | Upload commits to GitHub the first time and set the default |
| `git push` | Upload new commits after the first push |


## Next up

Now that you have the Git basics, explore other Git commands to help build your mastery. Once you have multiple branches, you might want to learn commands like `git checkout` to switch between them or `git merge` to combine two branches. Happy coding!

## Answer key

- **1. B.** Git only commits changes you've staged with `git add`.
- **2. B.** `git log --oneline`. (`git status` shows current changes, not history.)
- **3. False.** GitHub requires a personal access token, or sign-in through Git Credential Manager or the GitHub CLI.
- **4.** Three commits. Create the file with `echo "My ideas" > ideas.txt`, then use `git add`, `git commit`, and `git push`.
