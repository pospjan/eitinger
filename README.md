# Leo Eitinger – static archive of www.eitinger.cz

- **Source:** http://www.eitinger.cz/ (https://eitinger.cz/ redirects there; WordPress 5.2.3)
- **Captured:** 2026-09-26
- **Why:** the live WordPress install is compromised. Every page carries an injected,
  obfuscated `<script data-sc="…">` that beacons to a third-party host. This archive is a
  self-contained, JavaScript-free copy that makes no requests to the live site.

## Scope

- The homepage, every main-menu page and every page in the per-section left sidebar menus
  (the site's submenus), plus the two footer pages (Partneři, Kontakty): 28 pages in total.
- **No blog articles.** The homepage is a landing page. The site has exactly one post (the
  default "Hello world!" from 2012), which nothing links to, so `clanky/` does not exist.
- Not archived here: feeds and category/tag/author archives. The English version is in `en/`.

## File map

Each page lives at `<original path>/index.html`, so the original clean URLs work on any static
host (for example `/leo-eitinger/100-vyroci/bysta` → `leo-eitinger/100-vyroci/bysta/index.html`;
GitHub Pages redirects the URL without a trailing slash to the one with it).

- `100-vyroci/<x>/index.html`: old paths that the live site 301'd to `/leo-eitinger/100-vyroci/<x>`.
  GitHub Pages can't send HTTP redirects, so these are `<meta http-equiv="refresh">` stubs.

- `assets/…` mirrors `wp-content/` (for example `wp-content/uploads/2012/09/x.jpg` becomes
  `assets/uploads/2012/09/x.jpg`). The WP core block stylesheet is at `assets/wp-includes/…`.
- `assets/_ext/i.creativecommons.org/…` holds the Creative Commons licence badge.
- Downloaded along with the pages: the site's own linked documents (3 PDFs, 2 DOCs) and the
  full-size original of every `-WxH` thumbnail. Total size is about 30 MB (133 files).
- `<link rel="canonical">` and `shortlink` still point at the original URLs, for provenance.
  Links to other websites are left absolute.

## What was changed

- **All JavaScript removed:** every `<script>` (including the injected malware), `<noscript>`,
  inline `on*` handlers and `javascript:` links. The one exception was re-added on purpose
  afterwards: the Adobe Fonts (Typekit) loader, see *Webfonts* below.
- WordPress head cruft pointing at the live install removed: feed/oEmbed alternates, REST API,
  xmlrpc/EditURI, wlwmanifest and the `s.w.org` dns-prefetch.
- Navigation, logo and in-content links rewritten to root-relative clean URLs. Assets use
  root-relative `/assets/…`.

## Serving

Hosted on **GitHub Pages** at **https://eitinger.cz/** (branch `main`, folder `/`; `CNAME` holds
the domain). `.nojekyll` turns Jekyll off, which is required: Jekyll would skip `assets/_ext/`.
Links are root-relative, so the site must be served at the domain root. Locally:
`php -S localhost:8000` (or `python3 -m http.server`) from the repository root.

## Known gaps

- **Webfonts:** the site uses Adobe Fonts (Typekit kit `unl6raz`: *futura-pt*, *calluna*).
  Adobe's licence doesn't allow self-hosting them, so each page loads the original
  `use.typekit.net/unl6raz.js` loader in `<head>`. This is the archive's only script and its
  only external request (to Adobe, not to the live site). If the kit is ever disabled or
  unreachable, text falls back to `"futura-pt", sans-serif`.
- **YouTube embed** on `/holocaust-na-tisnovsku`: the iframe was replaced with a plain link to
  https://www.youtube.com/watch?v=BMnHSktPJps, because keeping the iframe would load a third
  party.
- **Third-party documents** (for example PDFs on zob.cz and metropolitan.brno.cz) remain
  external links and were not downloaded.
- Nothing 404'd on the live server during capture. There are no forms and no other JS-only
  widgets.
- Pre-existing broken link, kept as-is: an external link to hlsenteret.no with `http://`
  accidentally appended to the URL.

## English version

`en/` is the archive of https://en.eitinger.cz/ (a separate WordPress install), served at
https://eitinger.cz/en/. Its root-relative links were prefixed with `/en/`, and the CZ|EN switch
on both versions links to `/` and `/en/`. See `en/README.md`.
