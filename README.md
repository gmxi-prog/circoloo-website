# Circoloo — Public Website

A static, mobile-first marketing site for Circoloo: Home, Privacy Policy, Terms of Service, and Support.

## Structure

```
index.html      Home
privacy.html    GDPR-compliant Privacy Policy
terms.html      Terms of Service (lend / borrow / give marketplace)
support.html    Support & FAQ (48-hour response commitment)
styles.css      Shared stylesheet (design tokens, layout, components)
script.js       Mobile nav toggle (vanilla JS, no dependencies)
robots.txt      Search engine crawl rules
sitemap.xml     XML sitemap for the four pages
```

No build step, no dependencies, no backend — plain HTML/CSS/JS. Works locally by opening `index.html`, or on any static host.

## Before you launch

Replace these placeholders throughout the site:

- **Emails:** `support@circoloo.com`, `privacy@circoloo.com`, `hello@circoloo.com`
- **Legal entity & address:** `[Legal entity name]`, `[Registered address, City, Country]` in `privacy.html`
- **Governing law:** `[Governing jurisdiction]` in `terms.html`
- **Domain:** `https://circoloo.com` in the `canonical`, Open Graph, `robots.txt`, and `sitemap.xml` — swap for your real domain
- Have the Privacy Policy and Terms reviewed by a lawyer for your specific jurisdiction(s) before publishing — this content is a strong starting point, not legal advice.

## Deploy on Cloudflare Pages

1. Push this folder to a GitHub/GitLab repo (or drag-and-drop deploy via the dashboard).
2. In Cloudflare Pages, create a project from the repo.
3. Build command: *(none)*. Build output directory: `/` (repo root, or wherever this folder lives).
4. Deploy. Add your custom domain under **Custom domains**.

## Deploy on GitHub Pages

1. Push this folder to a GitHub repo.
2. Repo **Settings → Pages** → Source: deploy from branch → select `main` (or your branch) and `/ (root)`.
3. Save. Your site will be live at `https://<username>.github.io/<repo>/`.
4. For a custom domain, add a `CNAME` file with your domain name and configure DNS per GitHub's docs.

## Apple App Store readiness

- Privacy Policy (`privacy.html`) and Support (`support.html`) are both linkable, standalone URLs — use these as your **Privacy Policy URL** and **Support URL** in App Store Connect.
- The Privacy Policy documents data types collected, purposes, retention, and an in-app account deletion path, matching Apple's App Privacy and Account Deletion requirements.
- Update the Privacy Policy's data categories if your app's actual data collection (e.g. analytics SDKs, push tokens) differs from what's listed.
