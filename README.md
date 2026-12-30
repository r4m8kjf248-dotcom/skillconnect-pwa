# SkillConnect PWA prototype

A mobile-first installable web-app prototype for SkillConnect.

## What is included
- SkillConnect branding and app icons
- Mobile-friendly home, service search, jobs, support and profile screens
- PWA manifest and service worker for Home Screen installation/offline shell
- Playwright smoke tests
- GitHub Actions workflow: tests on pushes/PRs and deploys `main` to GitHub Pages after tests pass

## Important limitations
This is a front-end prototype only. It does NOT include real accounts, authentication, SMS/WhatsApp/email OTP delivery, live provider listings, GPS tracking, payments, dispute case storage, or an admin database. Do not enter real personal data. A secure backend and provider credentials are required before production use.

## Run locally
Requires Node.js 20+ and Python 3.
```bash
npm install
npx playwright install chromium
npm test
python3 -m http.server 4173
```
Open http://localhost:4173

## Deploy automatically with GitHub Pages
1. Create a GitHub repository named `skillconnect-pwa`.
2. Upload the contents of this folder to the repository root and push to the `main` branch.
3. In repository Settings -> Pages, set the source to **GitHub Actions**.
4. The included workflow runs Playwright tests. If tests pass on `main`, it deploys the site to GitHub Pages.
5. Wait for the Pages deployment URL shown in the Actions run.

GitHub Pages provides HTTPS, which is required for service workers and iPhone PWA installation. Public deployment means the prototype is publicly accessible; do not publish private customer data or secrets.

## Install on iPhone
1. Open the deployed HTTPS URL in Safari (not an in-app browser).
2. Tap Share.
3. Choose **Add to Home Screen**.
4. Keep **Open as Web App** enabled if shown, then tap Add.

This installs the web app on the Home Screen. It is not an App Store binary. A native iOS App Store release will require a separate iOS build, Apple Developer account, signing and App Review.
