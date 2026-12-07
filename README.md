# Atreyu Food & Energy Planner

Version 11 — static, client-side HTML app.

## Deploy from GitHub to Vercel

1. Create a GitHub repository named `food-energy-planner`.
2. Upload `index.html` and this README to the root of the repository and commit to `main`. Do not upload the ZIP itself.
3. In Vercel, choose Add New > Project and import the repository.
4. Select Framework Preset: Other. Leave Root Directory at the repository root. Enable Build Command override and leave it empty. No install command or environment variables are required. Leave Output Directory at its default (root) or explicitly use `.`.
5. Deploy. Use the stable production domain, not a commit-specific preview URL, for embedding.

Future changes to `index.html` committed to the production branch automatically deploy.

## Strikingly

Add an Embed & HTML section and paste the following after replacing the placeholder domain with your production Vercel URL:

```html
<iframe src="https://YOUR-PROJECT.vercel.app/" title="Food and Energy Planner" style="display:block;width:100%;height:85vh;min-height:650px;border:0;border-radius:20px;" loading="lazy"></iframe>
<p style="text-align:center"><a href="https://YOUR-PROJECT.vercel.app/" target="_blank" rel="noopener noreferrer">Open full screen</a></p>
```

## Notes

- The app has no backend or database. Its settings and pantry inventory use local browser storage. Embedded and standalone browser storage may differ.
- Illustrations are embedded. Google Fonts are loaded externally with local font fallbacks.
- Nutrition and grocery prices are estimates. Clinical validation and live deployment testing remain outstanding.
- No license is supplied; choose a license only if you intend to grant reuse rights.
