# GitHub Pages Deployment Workflow

Static website automatically deployed to GitHub Pages using GitHub Actions.

Roadmap.sh project: https://roadmap.sh/projects/github-actions-deployment-workflow

**Website:** https://YOUR-USERNAME.github.io/gh-deployment-workflow/

## Structure
- `index.html`: website page
- `.github/workflows/deploy.yml`: deployment workflow
- `README.md`: this file

## How it works
Every push to the `main` branch that modifies `index.html` triggers the workflow, which packages the files and deploys them to GitHub Pages.

## How I configured it
1. Enabled GitHub Pages with Source = GitHub Actions
2. Created the workflow
3. Tested it: changing `index.html` triggers deployment; changing only the README does not

## Lessons learned / issues encountered