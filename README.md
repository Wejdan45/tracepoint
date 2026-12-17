# TracePoint

An independent cybersecurity research publication built with Astro and deployed using GitHub Pages.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Astro.

## Configure GitHub Pages

1. Create a GitHub repository named `tracepoint`.
2. Upload/push this project to the repository's `main` branch.
3. Edit `astro.config.mjs`:
   - Set `site` to `https://YOUR_GITHUB_USERNAME.github.io`
   - Keep `base: "/tracepoint"` for a project repository.
   - If your repository is named `YOUR_GITHUB_USERNAME.github.io`, change `base` to `"/"`.
4. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
5. Push the changes. The workflow in `.github/workflows/deploy.yml` builds and deploys the site.

## Before publishing

- Replace the LinkedIn placeholder in `src/pages/about.astro` with your actual profile URL.
- Replace `hello@tracepoint.example` in `src/layouts/BaseLayout.astro` with a contact email you want to publish.
- Replace launch placeholders with completed, evidence-backed research.
- Add citations, lab scope, methodology, and responsible disclosure notes to each research article.
- Consider checking availability of the TracePoint name and domain before using it as a public brand.
