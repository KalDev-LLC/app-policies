# app-policies

Public pages for KalDev LLC apps: an about page, privacy policy and support page for each app. Served by GitHub Pages at https://apps.dakotakallas.dev.

The app code lives in private repos. This repo holds only these pages.

## Layout

```
index.html                  List of apps
assets/site.css             Shared styles (light and dark)
<app-slug>/index.html       About the app
<app-slug>/privacy/         Privacy policy  → URL for App Store Connect and Google Play
<app-slug>/support/         Support page    → Apple's Support URL
<app-slug>/terms/           Terms of service (optional) → EULA link for the stores
<app-slug>/icon.png         256 px app icon
404.html                    Not-found page
CNAME                       Custom domain for GitHub Pages (keep this file)
```

Each page is plain HTML: no build step and no Jekyll (`.nojekyll`).

## Domain

The site lives on `apps.dakotakallas.dev`, not a `github.io` address, so the repo can be renamed or moved without breaking the links in the app stores. DNS has one record: a `CNAME` from `apps` to `kaldev-llc.github.io`. Links in the pages start with `/`, so they only work at the domain's root.

## Adding another app

1. Copy `sheepshead/` to a new folder named after the app, for example `flip-tally/`.
2. Replace `icon.png` with a 256 px export of that app's icon.
3. In each of the three pages, change the app name, the links in the header, and the `--accent` colours in the `<style>` block.
4. Rewrite the privacy policy to match what that app actually does. It must cover any data the app collects or sends (accounts, analytics, crash reports, ads, network services), any third parties that receive it, and how users can delete it. Set the effective date.
5. Rewrite the support questions for that app.
6. Add the app to the list in `index.html`.

## Updating a policy

Edit the page, change the effective date, and push. GitHub Pages republishes in about a minute. If an app starts collecting data, update its policy **before** releasing that version, and update the privacy answers in App Store Connect and Google Play to match.
