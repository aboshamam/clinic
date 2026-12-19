# عيادة بَياض — نموذج تصميم

A one-page demo site for a fictional dental clinic in Zamalek, Cairo. Arabic first, with an English toggle. Built as a static page: one HTML file, no build step, no framework, no external requests.

**This is a design sample.** The clinic name, the doctors, the address, the phone number, the prices and the photographs are all invented or illustrative. Nothing on the page sends data anywhere: the request form shows a note instead of submitting.

## Files

```
index.html          the whole page — markup, CSS and JavaScript inlined
assets/hero-wide.jpg      reception photograph (illustrative)
assets/room-tall.jpg      treatment room photograph (illustrative)
assets/fonts/*.woff2      Amiri 700 and IBM Plex Sans Arabic 400/600, Arabic + Latin subsets
.nojekyll                 tells GitHub Pages to serve the files as they are
```

Total weight is about 1 MB, including both photographs.

## Viewing it locally

Open `index.html` in a browser. Nothing else is needed.

## Deploying on GitHub Pages

1. Create a repository. Public is the simplest option; Pages on a private repository needs a paid GitHub plan.
2. Upload everything in this folder, keeping the structure: `index.html` at the root, `assets/` beside it, and `.nojekyll` at the root too.
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder: `/ (root)` → Save.**
4. Wait a minute or two. The URL appears on the same Pages screen.

The address will be `https://<account>.github.io/<repository>/` for an ordinary repository, or `https://<account>.github.io/` if the repository is named `<account>.github.io`.

All links and asset paths in the page are relative, so it works from a subfolder.

## After the URL exists

Add one line inside `<head>` so the link shows a picture when it is sent on WhatsApp or posted anywhere:

```html
<meta property="og:image" content="https://<account>.github.io/<repository>/assets/hero-wide.jpg">
```

## Typefaces

Amiri and IBM Plex Sans Arabic, both under the SIL Open Font License, self-hosted here so the page makes no requests to Google Fonts.
