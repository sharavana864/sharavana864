# Quick Setup Guide — VLSI × Quantum GitHub Profile

Follow these 4 steps to publish your profile on GitHub in under 3 minutes.

## 1. Create Your Special Profile Repository
1. Go to [github.com/new](https://github.com/new).
2. Set the **Repository name** to match your exact GitHub username (case-sensitive, e.g., `alexchen/alexchen`).
3. Set visibility to **Public** and click **Create repository**.

## 2. Personalize Placeholders
Open this folder in VS Code (or any editor) and run a global Find & Replace:
- Replace `YOUR_GITHUB_USERNAME` with your GitHub username (activates all live stats, activity graphs, streak cards, and the contribution snake).
- Replace `[YOUR NAME]` in both `README.md` and `assets/vlsi-quantum-hero.svg` (line 161).
- Replace `YOUR_LINKEDIN`, `YOUR_PORTFOLIO_DOMAIN`, `YOUR_EMAIL@example.com`, `YOUR_SCHOLAR_ID`, `YOUR_X_HANDLE`, and `REPO_NAME_1`–`REPO_NAME_4` in `README.md`.
- Update your location and current project inside the `module engineer_profile` block in `README.md`.

## 3. Push to GitHub
```bash
git init
git branch -M main
git add .
git commit -m "feat: add VLSI x Quantum animated GitHub profile"
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME.git
git push -u origin main
```

## 4. Activate the Animated Contribution Snake
1. In your profile repo on GitHub, open **Settings → Actions → General**.
2. Scroll to **Workflow permissions**, select **Read and write permissions**, and click **Save**.
3. Open the **Actions** tab, select **Generate Contribution Snake**, and click **Run workflow**.
4. Within ~60 seconds, the workflow will create the `output` branch with dark/light animated snake SVGs and refresh them automatically every 12 hours.
