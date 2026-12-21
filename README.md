# AM Motors Sales Dashboard

Maruti Suzuki Arena, Varangode. A static site with two pages:

- `index.html`: showroom photo. Clicking it opens the dashboard.
- `dashboard.html`: model wise sales report (all data embedded).

No build step. Only Google Fonts load from the internet.

## Publish to GitHub

```bash
cd am-motors-dashboard
git init -b main
git add .
git commit -m "AM Motors sales dashboard"
git remote add origin https://github.com/<your-username>/am-motors-dashboard.git
git push -u origin main
```

## Deploy on Cloudflare Pages

1. Cloudflare dashboard, Workers & Pages, Create, Pages, Connect to Git.
2. Pick the `am-motors-dashboard` repository.
3. Framework preset: None. Build command: leave empty. Build output directory: `/` (or leave empty).
4. Save and Deploy. You get `https://am-motors-dashboard.pages.dev`.

Every `git push` to `main` redeploys automatically.

Command line alternative: `npx wrangler pages deploy . --project-name am-motors-dashboard`

Add a custom domain under the project's Custom domains tab.
