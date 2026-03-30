# Push CS4318 to GitHub - Step by Step

This guide walks you through creating a GitHub repo for the CS 4318 DBMS Study Suite.

## Step 1: Create GitHub Repository

1. Go to **github.com** and log in
2. Click the **+** icon in top right → **New repository**
3. Fill in:
   - **Repository name**: `cs4318-dbms-study`
   - **Description**: `Interactive DBMS study platform with brain dump notes, test yourself exercises, mock exams, and SQL drills`
   - **Public** (so recruiters can see it)
   - **Add .gitignore**: No (we'll use our own)
   - **Add a README**: No (we have README.md)
4. Click **Create repository**

## Step 2: Prepare Your Files

Copy all three HTML files to a dedicated folder structure:

```
cs4318-dbms-study/
├── CS4318_Interactive_Study_Guide.html
├── CS4318_Mock_Exam.html
├── CS4318_SQL_Drill.html
├── README.md
└── .gitignore
```

## Step 3: Open Terminal/Command Prompt

Navigate to your study files folder:

```bash
cd "path/to/cs4318-dbms-study"
```

## Step 4: Initialize Git & Make First Commit

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: CS 4318 DBMS Study Suite with interactive guide, mock exams, and SQL drills"

# Rename branch to main
git branch -M main
```

## Step 5: Connect to GitHub

Replace `YOUR_USERNAME` with your GitHub username:

```bash
git remote add origin https://github.com/YOUR_USERNAME/cs4318-dbms-study.git
```

Example:
```bash
git remote add origin https://github.com/droxiium/cs4318-dbms-study.git
```

## Step 6: Push to GitHub

```bash
git push -u origin main
```

It will ask for your GitHub credentials:
- **Username**: Your GitHub username
- **Password**: Your personal access token (see note below)

### Personal Access Token

If you don't have one:
1. Go to GitHub → Settings → Developer settings → Personal access tokens
2. Click **Generate new token**
3. Check `repo` (under "Full control of private repositories")
4. Click **Generate token**
5. Copy the token and paste when Git asks for password

## Step 7: Verify on GitHub

1. Go to **github.com/YOUR_USERNAME/cs4318-dbms-study**
2. You should see all three HTML files + README
3. Click on README.md to verify it displays properly

## Done! 🎉

Your DBMS study suite is now on GitHub. You can:
- Share the link with classmates
- Add a demo GIF to your README
- Continue updating with future improvements

## Common Commands Going Forward

```bash
# After making changes
git add .
git commit -m "Describe your changes"
git push

# View your repository
git log          # See all commits
git status       # See what changed
```

---

**You now have TWO study apps on GitHub!**
- cs3321-study-app
- cs4318-dbms-study

This shows consistent quality across multiple projects.
