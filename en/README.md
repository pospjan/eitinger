# Leo Eitinger (English) – static archive of en.eitinger.cz

- **Source:** https://en.eitinger.cz/ (a separate WordPress 5.2.21 install from the Czech site)
- **Captured:** 2026-09-26
- **Why:** the live install is compromised. Every page carries an injected, obfuscated
  `<script data-sc="…">`. This archive is a self-contained copy that makes no requests to the
  live site.
- **Served at:** https://eitinger.cz/en/ (part of the Czech site's repository; see `../README.md`).

## Scope

- The homepage, the 3 main-menu pages, the 7 pages in the "100th anniversary" sidebar menu
  and the 2 footer pages (Partners, Contacts): 13 pages in total.
- **No blog articles.** The homepage is a landing page, and the only post is the default,
  unlinked "Hello world!". So there is no `clanky/` directory and no article rewrite rule.
- Root-relative links were prefixed with `/en/`, and the CZ|EN switch links to `/`.

## File map

Each page lives at `<original path>/index.html` under `en/`, for example `/100th-anniversary/bust`
→ `/en/100th-anniversary/bust/` (`en/100th-anniversary/bust/index.html`).

- `assets/…` mirrors `wp-content/`. The WP core block stylesheet is at `assets/wp-includes/…`.
- `assets/_ext/www.eitinger.cz/wp-content/…` holds images that the English pages hot-linked
  from the Czech site.
- Downloaded along with the pages: the linked PDF (conference participant profiles) and the
  full-size original of every `-WxH` thumbnail. Total: 37 files, about 8.6 MB.
- `<link rel="canonical">` and `shortlink` still point at the original URLs, for provenance.

## What was changed

- All JavaScript was removed (injected malware, WP emoji, wp-embed), along with `<noscript>`,
  inline `on*` handlers and `javascript:` links. The one exception, kept on purpose to match
  the Czech archive, is the Adobe Fonts (Typekit) loader `use.typekit.net/unl6raz.js`. It is
  the only external request the pages make.
- WordPress head cruft pointing at the live install was removed: feed/oEmbed alternates, REST
  API, xmlrpc/EditURI, wlwmanifest and the `s.w.org` dns-prefetch.
- Navigation, logo and in-content links were rewritten to root-relative clean URLs, including
  a few `http://en.eitinger.cz/...` content links.

## Serving

See `../README.md`. Old en.eitinger.cz URLs work only if the subdomain is redirected to
`https://eitinger.cz/en/` with the path kept.

## Known gaps

- **Images restored from the Czech archive:** by capture time, www.eitinger.cz had already
  been replaced by its static archive, so its old `wp-content/` URLs returned 404. The
  English site's own `srcset` and links to these files had always been broken, because the
  files were never uploaded to en.eitinger.cz. Where the same file exists in the Czech
  archive (captured earlier the same day), it was copied from there. This applies to 9 images
  on the Book, Bust and Exhibition pages.
- **Missing everywhere**, so not archived. The files were checked on the live server, in the
  Czech archive and in the Wayback Machine:
  - `bysta-cerven-2011-pryskyrice-3-300x224.jpg` (and its full size): the photo "Model bysty,
    pryskyřice, červen 2011" on `/100th-anniversary/bust`. The `<img>` and its caption were
    removed. To restore it, put the file at
    `assets/_ext/www.eitinger.cz/wp-content/uploads/2012/09/` and re-add the figure.
  - `Leo-Eitinger_busta_autor-Nikos-Armutidis-2-644x1024.jpg`: dropped from a `srcset`. The
    188×300 thumbnail still displays.
- There are no forms, no iframes and no other JS-only widgets.
