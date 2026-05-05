# 🚀 How to Host Your Portfolio on GitHub Pages (FREE)

## Step 1 — Install Git & Create GitHub Account
- Download Git: https://git-scm.com/downloads
- Create a free account at: https://github.com

## Step 2 — Open Portfolio in VS Code
1. Unzip the `khushi-portfolio` folder
2. Open VS Code → File → Open Folder → select `khushi-portfolio`
3. You'll see all 4 HTML files + css/ js/ images/ folders ✅

## Step 3 — Create a GitHub Repository
1. Go to https://github.com/new
2. Repository name: **khushi-pathak** (or any name you like)
3. Set to **Public**
4. Click "Create repository"

## Step 4 — Push Your Files to GitHub
Open VS Code Terminal (Ctrl + ` ) and run these commands one by one:

```bash
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/khushi-pathak.git
git push -u origin main
```
> Replace YOUR_USERNAME with your GitHub username

## Step 5 — Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** tab
3. Scroll to **Pages** section (left sidebar)
4. Under "Source" → select **main** branch → folder: **/ (root)**
5. Click **Save**

## Step 6 — Your Site is Live! 🎉
After 1–2 minutes your site will be live at:
👉 **https://YOUR_USERNAME.github.io/khushi-pathak/**

---

## 🖼️ To Update Your Profile Photo
Replace `images/profile.jpg` with your preferred photo.
Make sure the file is named exactly `profile.jpg`.

## ✏️ To Edit Content
- All text is in the HTML files — open in VS Code and edit directly
- After editing, run: `git add . && git commit -m "Update" && git push`
- Changes go live in ~1 minute!

## 💡 Tips
- Add your LinkedIn certifications URL to the certifications section
- You can add a custom domain later (free with GitHub Pages)
- Test locally by opening `index.html` in your browser

---
Made with ❤️ for Khushi Pathak
