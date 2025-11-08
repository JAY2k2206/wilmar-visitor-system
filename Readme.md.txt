# Wilmar Visitor System - GitHub Setup Guide

This guide explains how to initialize your existing project folder as a Git repository and push it to GitHub.

---

## **Step 1: Install Git (if not installed)**

1. Download Git for Windows: [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Run the installer and keep default options.
3. Make sure to select **"Use Git from the command line"**.
4. Verify installation:

```bash
git --version
Step 2: Initialize Git in Your Project Folder
Open Command Prompt and navigate to your project folder:

bash
Copy code
cd "C:\Users\AP_PH_a_0004\Documents\Projects\Wilmar Visitor System"
git init
Step 3: Add Your Project Files to Git
bash
Copy code
git add .
git commit -m "Initial commit"
Step 4: Create a GitHub Repository
Go to GitHub and log in.

Click New repository.

Name it Wilmar-Visitor-System.

Choose Public or Private.

Don’t initialize with README, .gitignore, or license (we already have local files).

Step 5: Connect Local Repository to GitHub
bash
Copy code
git remote add origin https://github.com/yourusername/Wilmar-Visitor-System.git
git branch -M main
git push -u origin main
Replace yourusername with your GitHub username.

Step 6: Done!
Your project folder is now connected to GitHub. You can continue building your website and push changes anytime with:

bash
Copy code
git add .
git commit -m "Describe your changes"
git push
yaml
Copy code
