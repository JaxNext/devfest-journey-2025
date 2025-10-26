# Deployment Guide

This guide will help you deploy your DevFest website to GitHub Pages.

## 📋 Prerequisites

- A GitHub account
- Git installed on your computer
- Your website files ready

## 🚀 Deployment Steps

### Step 1: Initialize Git (if not already done)

```bash
git init
```

### Step 2: Add All Files

```bash
git add .
```

### Step 3: Make Your First Commit

```bash
git commit -m "Initial commit: DevFest 2025 website"
```

### Step 4: Create or Rename Branch to Main

```bash
git branch -M main
```

### Step 5: Add Your GitHub Repository

Replace `YOUR_USERNAME` and `YOUR_REPO` with your actual GitHub username and repository name:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
```

### Step 6: Push to GitHub

```bash
git push -u origin main
```

### Step 7: Enable GitHub Pages

1. Go to your GitHub repository
2. Click on **Settings** (gear icon in the top right)
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select **"GitHub Actions"**
5. Save the settings

### Step 8: Wait for Deployment

- The GitHub Action will automatically start running
- You can see the progress under **Actions** tab in your repository
- Once complete, your site will be live at:
  ```
  https://YOUR_USERNAME.github.io/YOUR_REPO/
  ```

## 🎉 You're Done!

Your website is now live! The GitHub Action will automatically redeploy your site whenever you push changes to the main branch.

## 📝 Making Updates

Whenever you want to update your website:

1. Make changes to `index.html`
2. Commit and push:
   ```bash
   git add index.html
   git commit -m "Update website content"
   git push
   ```
3. The site will automatically redeploy

## 🔍 Troubleshooting

### Issue: "Pages build and deployment" fails
- Check that your branch is named `main` or `master`
- Verify that `index.html` exists in the root directory
- Check the Actions tab for specific error messages

### Issue: Site not updating
- Wait a few minutes for the deployment to complete
- Check the Actions tab to ensure the workflow succeeded
- Clear your browser cache

### Issue: 404 error
- Ensure GitHub Pages source is set to "GitHub Actions"
- Verify the repository is public (or you have GitHub Pro)
- Check that the workflow file exists at `.github/workflows/deploy.yml`

## 📚 Additional Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

