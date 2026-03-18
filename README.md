# 🌟 Beginner GitHub Guide (Windows + Mac)

A simple, friendly guide for anyone learning how to use GitHub for the first time.  
This covers everything from installing Git to creating branches, pushing code, and making pull requests.

---

## 🧰 1. Install Git

### Windows
1. Visit https://git-scm.com/download/win  
2. Download the installer  
3. Click **Next** through the setup (default settings are fine)  
4. Open **Git Bash** (installed automatically)

### Mac
1. Open **Terminal**  
2. Run:
    git --version  
3. If Git isn’t installed, macOS will prompt you to install Xcode Command Line Tools  
4. Click **Install**

---

## 🧑‍💻 2. Create a GitHub Account
1. Go to https://github.com  
2. Sign up or log in  
3. Set your profile name and email  

---

## 📦 3. Create a New Repository
1. Click the **+** in the top-right  
2. Select **New repository**  
3. Name your repo (example: `my-first-repo`)  
4. Choose **Public** or **Private**  
5. Check **Add a README**  
6. Click **Create repository**

---

## 💻 4. Clone a Repository

### Windows (Git Bash) & Mac (Terminal)
    git clone https://github.com/your-username/your-repo.git

This creates a folder on your computer with all the repo files.

---

## 🌿 5. Create a Branch
    git checkout -b my-new-branch

---

## ✏️ 6. Make Changes
Edit files using your preferred editor (VS Code recommended).

---

## 📥 7. Stage Your Changes
    git add .

`.` means “add everything you changed.”

---

## 💾 8. Commit Your Changes
    git commit -m "Added new feature"

---

## ⬆️ 9. Push Your Branch to GitHub
    git push -u origin my-new-branch

---

## 🔄 10. Pull Changes
    git pull

Always pull before starting new work.

---

## 🔀 11. Create a Pull Request (PR)
1. Go to your repo on GitHub  
2. Click **Compare & pull request**  
3. Add a title + description  
4. Click **Create pull request**

---

## ✔️ 12. Merge Your PR
1. Click **Merge pull request**  
2. Delete your branch (optional but recommended)

---

## 🗑️ 13. Delete Local Branch (Optional)
    git branch -d my-new-branch

---

## 🔧 14. Common Commands (Cheat Sheet)

| Action | Command |
|--------|---------|
| Check Git version | `git --version` |
| See current branch | `git branch` |
| Switch branches | `git checkout branch-name` |
| Create branch | `git checkout -b branch-name` |
| Add changes | `git add .` |
| Commit changes | `git commit -m "message"` |
| Push branch | `git push` |
| Pull updates | `git pull` |
| View status | `git status` |

---

## 🖥️ 15. Recommended Tools
- VS Code  
- GitHub Desktop (optional GUI)  
- Terminal / Git Bash  

---

## 🎉 You’re Ready to Use GitHub!

---

# ❗ Common Git Errors & Fixes

### 1. "fatal: not a git repository"
**Cause:** You’re running Git commands outside of a project folder.  

**Fix:**
    cd your-project-folder

Or clone the repo:
    git clone https://github.com/your-username/your-repo.git

---

### 2. "error: failed to push some refs"
**Cause:** Your local branch is behind the remote.  

**Fix:**
    git pull origin main
    git push

---

### 3. "permission denied (publickey)"
**Cause:** SSH key issue.  

**Fix:**
    git clone https://github.com/your-username/your-repo.git

---

### 4. "fatal: remote origin already exists"
**Cause:** Remote already configured.  

**Fix:**
    git remote -v
    git remote set-url origin https://github.com/your-username/your-repo.git

---

### 5. "nothing to commit, working tree clean"
**Cause:** No changes made.  

**Fix:**
    git add .
    git commit -m "your message"

---

### 6. "branch already exists"
**Fix:**
    git branch
    git checkout branch-name

---

### 7. "Updates were rejected..."
**Cause:** Remote has new changes.  

**Fix:**
    git pull
    git push

---

### 8. Merge Conflicts (Quick Fix)
**Fix:**
1. Open the file and resolve conflicts:
    <<<<<<< HEAD
    your changes
    =======
    their changes
    >>>>>>> branch-name

2. Then run:
    git add .
    git commit -m "resolved merge conflict"

---

### 9. "fatal: could not read Username"
**Fix:**
    gh auth login

---

### 10. Committed to the wrong branch
**Fix:**
    git branch new-branch
    git checkout new-branch

---

## ⚔️ Merge Conflicts — What They Are & How to Fix Them

Merge conflicts happen when Git can’t automatically combine changes from two branches.  
This usually means **two people edited the same part of the same file**, or you edited something locally that changed on GitHub.

Don’t worry — merge conflicts are normal and easy to fix once you understand the layout.

---

## 🧩 What Merge Conflicts Look Like

When a conflict happens, Git marks the file like this:

    <<<<<<< HEAD
    your changes
    =======
    their changes
    >>>>>>> branch-name

Here’s what each part means:

- **`<<<<<<< HEAD`** → Your version  
- **`=======`** → Divider  
- **`>>>>>>> branch-name`** → Their version  

---

## 🎨 What the Colors Mean (in VS Code)

- Green = Your changes  
- Red = Their changes  
- Blue highlights = Conflict markers  

Buttons:
- Accept Current Change  
- Accept Incoming Change  
- Accept Both Changes  
- Compare Changes  

---

## 🔍 How to Compare Versions

- Compare Changes → side-by-side diff  
- Accept Current → keep yours  
- Accept Incoming → keep theirs  
- Accept Both → combine  

---

## 🛠️ How to Resolve (Step-by-Step)

1. Open the file  
2. Find conflict markers  
3. Choose:
   - Yours  
   - Theirs  
   - Both  
4. Remove markers  
5. Save file  
6. Stage:
    git add .
7. Commit:
    git commit -m "resolved merge conflict"
8. Push:
    git push

---

## 🧠 Tips to Avoid Conflicts

- Run:
    git pull
  before starting work  
- Communicate with teammates  
- Make small commits  
- Use branches  

---

## 🎉 After Resolving

Once pushed, GitHub will show:

“This branch has no conflicts with the base branch.”

You’re good to merge!
---

## 🚀 Example Workflow

1. Pull latest code  
2. Create branch  
3. Make changes  
4. Commit  
5. Push  
6. Open PR  
7. Merge  

---

## 🎯 Team Flow

1. Pick an issue  
2. Branch from issue  
3. Work locally  
4. Push changes  
5. Open PR  
6. Team reviews  
7. Fix feedback  
8. Merge  

---

## 🧭 Final Tips

Do not memorize everything.  
Remember: **Clone → Branch → Edit → Commit → Push → Pull Request**  
Everything else builds from this workflow.
