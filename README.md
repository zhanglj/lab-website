# Lab Website

This is a static HTML/CSS/JS lab website example with the following pages:

- `index.html`: Home
- `about.html`: About
- `members.html`: Team
- `research.html`: Research / Publications
- `contact.html`: Contact

## Quick Preview

Open `index.html` directly in your browser to view the site.

## Local Testing

For best results, use a local web server. In PowerShell:

```powershell
cd C:\Users\AgenticAIOS\lab-website
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages Deployment

### 1. Create the GitHub repository

Create a new repository on GitHub, for example `lab-website`.

### 2. Install Git (if not installed)

Download Git from https://git-scm.com/download/win and install it. Then reopen PowerShell.

### 3. Initialize the local repository and push to GitHub

```powershell
cd C:\Users\AgenticAIOS\lab-website
git init
git add .
git commit -m "Initial lab website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repository>.git
git push -u origin main
```

### 4. Automatic deployment workflow

This project includes a GitHub Actions workflow at `.github/workflows/gh-pages.yml`.
When you push to the `main` branch, GitHub Actions will automatically deploy the site to GitHub Pages.

### 5. Check deployment status

Check the repository's `Actions` tab to see the deployment workflow status.
Once complete, view the site URL in `Settings > Pages`.

## Customize

- Edit `styles.css` to change colors and layout.
- Edit the HTML pages to update team members and research content.
- `scripts.js` currently provides the mobile menu toggle.
