# GitHub Workshop Website

A small, dependency-free website for practising Git and GitHub in a beginner workshop.

## Open the project

1. Extract the project folder if it came as a ZIP file.
2. In VS Code, choose **File → Open Folder** and select `git-workshop-project`.
3. Open `index.html` in a browser. You can also use the Live Server extension, but it is optional.

## Files

- `index.html` — homepage
- `about.html` — second page for a branch and Pull Request exercise
- `style.css` — responsive visual styling
- `script.js` — updates the footer year

## Suggested workshop practice

### 1. Start locally

```bash
git init -b main
git status
git add .
git commit -m "Initial workshop website"
```

### 2. Make and inspect a change

Edit a heading or paragraph, then run:

```bash
git status
git diff
git add index.html
git commit -m "Update homepage content"
git log --oneline
```

### 3. Connect to GitHub

Create an empty repository on GitHub (do not initialize it with a README for this local-first exercise), then use its URL:

```bash
git remote add origin https://github.com/USERNAME/github-workshop.git
git remote -v
git push -u origin main
```

Replace `USERNAME` and the repository name with your own values.

### 4. Practise a feature branch

```bash
git switch -c feature/about-page
git add about.html
git commit -m "Add about page"
git push -u origin feature/about-page
```

Open a Pull Request on GitHub, review the changes, and merge it. Then update the local main branch:

```bash
git switch main
git pull origin main
```

### 5. Practise from VS Code

Open **Source Control** with `Ctrl+Shift+G`. Make a small edit, stage it with `+`, enter a commit message, and click **Commit**. Use **Sync Changes** or the Source Control menu to push/pull. Remember that Sync may perform both a pull and a push.
