# 📘 Git & GitHub Notes (For Students)

Welcome to the world of **Git & GitHub** 🚀
Think of GitHub as **Facebook for code** – where you post, update, and share your code with the world.
And Git is like your **diary/notebook** that saves every change you make.

---

## 🔑 What is Git?

* Git is a **tool** that tracks changes in your code (like keeping versions of your assignment).
* Example: You’re writing an essay →

  * Draft 1
  * Draft 2 (with corrections)
  * Final Copy
* Git saves all these versions.

🖼️ Screenshot Idea: Show **Git logo** or a **project folder before Git**.

---

## 🔑 What is GitHub?

* GitHub is a **website** where you upload your Git projects so others can see, use, or collaborate.
* Example: You wrote a recipe in your diary (Git). Now, you share it with friends online (GitHub).

🖼️ Screenshot Idea: Open **github.com homepage**.

---

## ⚙️ Setup Git (Login / Configuration)

### 1. Set Your Name

```bash
git config --global user.name "Your Name"
```

👉 Tells Git who you are (like signing your diary).

---

### 2. Set Your Email

```bash
git config --global user.email "your@email.com"
```

👉 Email should be the same one you use for **GitHub**.

---

### 3. Check Configuration

```bash
git config --list
```

👉 Shows your saved name and email.

🖼️ Screenshot Idea: Show `git config --list` result.

---

## ⚙️ Basic Git Commands

### 1. Initialize a repository

```bash
git init
```

👉 Like creating a new diary for your project.

🖼️ Screenshot Idea: Show `git init` in CMD/Terminal.

---

### 2. Check status

```bash
git status
```

👉 See what’s changed in your project.

🖼️ Screenshot Idea: Show **untracked files** in terminal.

---

### 3. Add changes

```bash
git add filename
```

👉 Mark a page in your diary to be saved.

Or add all files:

```bash
git add .
```

🖼️ Screenshot Idea: Highlight command `git add .`

---

### 4. Commit changes

```bash
git commit -m "Your message"
```

👉 Save the version with a note (like writing a date on your diary entry).

🖼️ Screenshot Idea: Show **commit message in terminal**.

---

### 5. Connect to GitHub

```bash
git remote add origin https://github.com/username/repo.git
```

👉 Tell Git: “This is my online diary location.”

🖼️ Screenshot Idea: Copy repo URL from GitHub → Paste in terminal.

---

### 6. Push to GitHub

```bash
git push -u origin main
```

👉 Send your local diary (Git) to the online world (GitHub).

🖼️ Screenshot Idea: Show **code uploaded on GitHub repo**.

---

### 7. Clone a repository

```bash
git clone https://github.com/username/repo.git
```

👉 Copy someone else’s diary into your notebook.

🖼️ Screenshot Idea: Clone a repo & show folder created.

---

## 🌳 Branches

* Branch = different versions of your project.
* Example: You want to try a new hairstyle but don’t want to cut your main hair.
  You wear a wig → that wig is a **branch**.
  If you like it, merge it with your main style. If not, remove it. 😅

🖼️ Screenshot Idea: Show GitHub’s **branch dropdown menu**.

---

## 📝 README File

* A `README.md` is like the **cover page** of your project.
* It tells people what your project is about, how to use it, and any notes.

🖼️ Screenshot Idea: Open a sample repo and highlight `README.md`.

---

## 🎯 Why use Git & GitHub?

* Never lose code (backup always online).
* Work together with friends (collaboration).
* Show your work to the world (portfolio).

---

💡 **Tip:** Always write small commit messages → like short diary notes.
✅ `Added login button`
❌ `asdfghjkl`

⚡ **Quick Workflow Recap**

1. `git init` → Start project
2. `git add .` → Stage changes
3. `git commit -m "Message"` → Save version
4. `git branch -M main` → Set main branch
5. `git remote add origin URL` → Connect to GitHub
6. `git push -u origin main` → Upload to GitHub

