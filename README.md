# Personal Site Redirect

This repository serves as a lightweight static redirect entry for GitHub Pages.

- **Target URL**: https://lains.msbank.icu
- **Purpose**: Redirect visitors from GitHub Pages to the main site hosted privately on Cloudflare Pages.

## Files

- `index.html`: Root entry with instant JavaScript redirect (`window.location.replace`), `<meta http-equiv="refresh">`, canonical link, and fallback UI.
- `404.html`: Fallback redirect page for any unmatched subpaths on GitHub Pages.
- `.nojekyll`: Disables Jekyll processing on GitHub Pages for faster static deployment.
