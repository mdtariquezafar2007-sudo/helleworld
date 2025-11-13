
name: CI/CD — Build and Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./build
          node_modules/
build/
.DS_Store
.env
.env.local
.env.*.local
.vscode/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
# My App

This repository is built and deployed automatically to GitHub Pages using GitHub Actions.

- Workflow: `.github/workflows/ci-cd.yml`
- Build output directory: `build/` (for React)
- # 1. Create folders and files (you can also create them in your editor)
mkdir -p .github/workflows

# 2. Create the workflow file (choose one of the two blocks above and paste its content)
# Example using Option A:
cat > .github/workflows/ci-cd.yml <<'YAML'
# (paste Option A workflow content here)
YAML

# 3. Add .gitignore and README
cat > .gitignore <<'TXT'
node_modules/
build/
.DS_Store
.env
.env.local
.env.*.local
.vscode/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
TXT

cat > README.md <<'MD'
# My App

This repository is built and deployed automatically to GitHub Pages using GitHub Actions.

- Workflow: .github/workflows/ci-cd.yml
- Build output directory: build/ (for React)
MD

# 4. Commit and push
git add .github .gitignore README.md
git commit -m "Add CI/CD workflow for GitHub Pages, .gitignore and README"
git push origin main
