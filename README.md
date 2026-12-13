# Ashrant Constructions — Website

A responsive, static multi-page website for Ashrant Constructions. It is ready to publish on GitHub Pages.

## Pages
- `index.html` — Home
- `about.html` — About
- `services.html` — Services
- `capabilities.html` — Construction capabilities
- `leadership.html` — Proprietor
- `news.html` — News and updates
- `contact.html` — Contact and project inquiry forms

## Publish on GitHub Pages
1. Create a GitHub repository (for example, `ashrant-constructions`).
2. Upload **the contents of this folder** to the repository root. `index.html` must be at the repository root, not inside another nested folder.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. After deployment, add your custom domain in the Pages settings and configure the DNS records requested by GitHub. Enable HTTPS once domain verification is complete.

## Contact forms
The two forms currently use a no-backend `mailto:` fallback. On submit, the visitor's default email application opens with the inquiry addressed to `info@ashrant.com.np`. The visitor must press Send. This works without a server or secret key, but it does not silently deliver form submissions.

To enable direct browser-to-inbox delivery later, create a Formspree form and replace the email-fallback handler in `assets/main.js` with your Formspree endpoint integration. Do not put private API keys in this public repository.

## Before launch
- Confirm the company email inbox is active.
- Check the WhatsApp number and email links.
- Replace illustrative stock photographs with company-owned images when available.
- Review all company details and wording before publication.
- Add DNS records for `ashrant.com.np` / `www.ashrant.com.np` as instructed by GitHub Pages.

## Notes
- The site does not claim completed projects, certifications, or additional staff.
- Gallery/hero imagery is illustrative and must not be presented as completed Ashrant projects.
- This is a static website; no database or server-side runtime is required.
