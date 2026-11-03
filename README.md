# Zozo public website

Only public support and privacy information belongs in this repository. Never add application source, credentials, user data, or environment files.

- Support: https://joshnah.github.io/zozo-support/support.html
- Privacy: https://joshnah.github.io/zozo-support/privacy.html
- Contact: support@zozo-connect.com (maintainer-confirmed receiving address)

Edit files in `public/` and push to `main`. GitHub Actions deploys only that directory to GitHub Pages. Configure repository Settings → Pages → Source: GitHub Actions. No custom-domain DNS is required; the backend domain is unchanged.

For a local preview, run `python3 -m http.server 8080 --directory public`. The website has no JavaScript, forms, analytics, or external assets. GitHub handles hosting and connection logs. Keep the privacy policy aligned with actual production practices; the operator must review legal accuracy and provider retention settings.
