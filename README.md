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
  default "Hello world!" from 2012), which nothing links to, so `clanky/` does not exist and
  `.htaccess` has no article rule.
- Not archived: the English version (http://en.eitinger.cz, linked as an absolute URL),
  feeds, and category/tag/author archives.

## File map

| Clean URL (original path) | File |
|---|---|
| `/` | `index.html` |
| `/leo-eitinger` | `leo-eitinger.html` |
| `/leo-eitinger/eitingerovi` | `leo-eitinger-eitingerovi.html` |
| `/leo-eitinger/leo-eitinger-110` | `leo-eitinger-leo-eitinger-110.html` |
| `/leo-eitinger/100-vyroci/{program,bysta,konference,kolokvium,filmovy-cyklus,knizka,vystava,media}` | `leo-eitinger-100-vyroci-<x>.html` |
| `/100-vyroci/<x>` (old path; the live site 301'd it) | same files as above |
| `/holocaust-na-tisnovsku` | `holocaust-na-tisnovsku.html` |
| `/holocaust-na-tisnovsku/{soa,zide-na-tisnovsku-ve-40-letech,baro-murdaripen,romove-na-tisnovsku-ve-40-letech,vystava-zapomenuta-sousedstvi,zprava-o-zapomenutych-sousedstvich}` | `holocaust-na-tisnovsku-<x>.html` |
| `/velka-valka` | `velka-valka.html` |
| `/velka-valka/{seznam-obeti,fotografie,kronika-valecnych-let,vystava-velka-valka}` | `velka-valka-<x>.html` |
| `/nansenhjelpen` | `nansenhjelpen.html` |
| `/nansenhjelpen/vystava-nansenova-nadace` | `nansenhjelpen-vystava-nansenova-nadace.html` |
| `/partneri`, `/kontakty` | `partneri.html`, `kontakty.html` |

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

Serving requires **Apache** with `mod_rewrite` and `AllowOverride All`, **at the domain
root**, because links are root-relative. `.htaccess` rewrites clean URLs internally, with
`[END]` and no redirects. Unknown URLs return 404.

`file://` and `php -S` will **not** work: neither resolves the clean URLs, because `php -S`
ignores `.htaccess`.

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

`en/` is a separate archive of https://en.eitinger.cz/ (a separate WordPress install), meant
to be deployed as the document root of en.eitinger.cz. See `en/README.md`. Do not deploy it
inside this site: it has its own root-relative links and its own `.htaccess`.
