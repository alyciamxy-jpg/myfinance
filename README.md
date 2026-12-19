# MyFinance — Free local-first PWA

## Included
- Responsive personal finance web app
- Local browser storage (no account or cloud service required)
- Income and expense records, account balances, monthly budget
- Transaction search, edit and delete
- JSON backup/restore and CSV export
- PWA manifest and service worker for install/offline support

## Important privacy and storage notes
Your records are saved in the browser's local storage on the device/browser where you use the app. They do not sync between devices. Browser data clearing, private browsing, or device loss can erase records. Export JSON backups regularly and keep them somewhere safe. This starter app does not provide encryption or authentication, so use a device passcode and do not use a shared device.

## Free deployment with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new public repository, e.g. `myfinance`.
3. Upload all four files in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) to the repository root.
4. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your site URL will look like `https://YOUR-USERNAME.github.io/myfinance/`.
6. On iPhone, open that URL in Safari → Share → Add to Home Screen → Add.

Use HTTPS for service worker/PWA support. GitHub Pages provides HTTPS. Exact GitHub menus may change.

## Local preview
Open `index.html` in a browser for basic use. PWA installation and offline caching require serving it over HTTPS or localhost.
