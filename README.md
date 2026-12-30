# meet-olsi.github.io

The permanent link behind the QR code and NFC tag on the OLSi card: **https://meet-olsi.github.io/**

- Right now it shows an "OLSi is getting ready" page.
- When the real site is live, open `index.html`, paste its link into `const SITE = "";`, and commit.
  From then on, scanning the QR code opens the real site straight away. The printed QR code never has to change.
- `404.html` sends any wrong or old link back to the home page, so it redirects too.

## First-time setup

1. Upload `index.html`, `404.html` and `README.md` to the **main** branch.
2. **Settings → Pages → Source: Deploy from a branch → main → / (root) → Save.**
3. Wait 1–2 minutes, then open https://meet-olsi.github.io/.

After changing the link, give it up to 10 minutes: GitHub Pages and phones keep the old page for a short time.
