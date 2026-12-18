# Yash Gudiyal — Portfolio

This is the standalone source of the latest portfolio, including the supplied illustrated portrait and expanded technical skills. It uses HTML, CSS and vanilla JavaScript. No backend, npm dependencies, API keys or environment variables are required.

## Files
- index.html: portfolio content and links
- styles.css: responsive design
- main.js: mobile menu interaction
- profile-portrait.webp: current profile illustration
- portrait.svg: original ASCII portrait (optional asset)
- .nojekyll: serves static files directly on GitHub Pages

## Run locally
Extract this ZIP, open the extracted folder and open index.html in a browser. Alternatively, from inside the folder run:

    python -m http.server 8000

Open http://localhost:8000/.

## Deploy using GitHub Pages
1. Create a public repository named YZO-BIT.github.io (for the account-level site), or use another repository named portfolio.
2. Add the extracted files to the root of the main branch. Do not upload the ZIP as a single file.
3. Open the repository's Settings > Pages. Under Build and deployment, choose Deploy from a branch, then main and /(root). Save.
4. Wait for the published URL in Settings > Pages. For the account-level repository this is normally https://yzo-bit.github.io/; for a project repository it is normally https://yzo-bit.github.io/portfolio/.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Other static hosting
Use your preferred static web host. Serve the folder containing index.html directly, without a build or install command. The site works with relative asset paths.

## Editing
Change content or links in index.html, style in styles.css, and interactions in main.js. Replace the WebP image to change the displayed portrait. The contribution count is a manual snapshot, not a live API feed.

The export does not include ChatGPT hosting configuration or private access controls. Publishing on a public static host exposes the portfolio content, photo, and contact information to visitors.
