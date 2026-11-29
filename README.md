# Shariff — OJS/OMP plugin (OJSBR build with Portuguese translations)

[![OJS](https://img.shields.io/badge/OJS-3.5-brightgreen)](https://pkp.sfu.ca/ojs/)
[![Version](https://img.shields.io/badge/version-3.5.1.5-blue)](version.xml)
[![License](https://img.shields.io/badge/license-GPL--3.0-lightgrey)](LICENSE)

**⬇️ Install package:** [OJS/OMP 3.5](https://github.com/OJSBR/shariff/releases/download/3.5.1.5/shariff-3.5.1.5.tar.gz) — or browse all [Releases](../../releases).

The **Shariff** plugin adds social media buttons to OJS/OMP without compromising the privacy of
website users, using the [Shariff solution by heise online](https://github.com/heiseonline/shariff).
For the full feature and configuration documentation, see the original
[`README-upstream.md`](README-upstream.md).

> ⚠️ **Unofficial build.** This repository is maintained by [OJSBR](https://ojsbr.com) while the
> fixes below are pending upstream. It is the official
> [ojsde/shariff](https://github.com/ojsde/shariff) `stable-3_5_0` code plus the three commits sent
> in **[ojsde/shariff#54](https://github.com/ojsde/shariff/pull/54)** (merged upstream, not yet in
> an official release), the backend-URL fix (#4 below, the same as the open
> [ojsde/shariff#55](https://github.com/ojsde/shariff/pull/55)–[#57](https://github.com/ojsde/shariff/pull/57)
> by [Diego Abadan](https://github.com/diegoabadan)) and the fix for journals without services (#5) —
> nothing else.
> **Once both land upstream, use the official plugin.**

## What this build changes

| # | Change | Why |
|---|--------|-----|
| 1 | Adds `locale/pt_BR/locale.po` (complete, 55 keys) | The Brazilian Portuguese translation shipped in 3.3.1 was renamed to `pt_PT` in 3.4 and to `pt` in 3.5. OJS treats `pt` (Portugal) and `pt_BR` (Brazil) as different locales and never falls back between them, so journals running `pt_BR` got no translation at all. |
| 2 | Completes and fixes `locale/pt/locale.po` | 11 keys were missing compared to `en`, and 3 obsolete `publicationLink*` keys had been renamed to `publicationSharingLink*` in the code — those labels were broken in the settings form. Wording adjusted to European Portuguese. |
| 3 | Passes an ISO 639-1 code in `data-lang` | Shariff only knows two-letter language codes (`langFallback: "en"`), so `pt_BR`, `fr_CA`, `es_MX`, `zh_Hans`, … fell back to English button labels. Now `LocaleConversion::getIso1FromLocale()` is used in `ShariffPlugin.php` and `ShariffBlockPlugin.php`. |
| 4 | Only emits `data-backend-url` when the `shariff-backend` folder actually exists | The attribute was written on every page even with no backend installed. Shariff then requested `<base_url>/shariff-backend?url=…`, which matches no OJS route: OJS answered `302` to the site home and the page HTML, and the Shariff JS threw `SyntaxError: Unexpected token '<' … is not valid JSON` in every visitor's console. It also failed every Cypress test on the site, since Cypress fails a test on any uncaught application exception. Upstream documents the URL as *"read automatically if the folder exists"*, but no code ever checked; `ShariffPlugin::getBackendUrl()` now does. The same fix was proposed upstream earlier by [Diego Abadan](https://github.com/diegoabadan) in [ojsde/shariff#55](https://github.com/ojsde/shariff/pull/55)–[#57](https://github.com/ojsde/shariff/pull/57), still open. |
| 5 | Treats a journal without services as no buttons | A journal that enabled the plugin but never saved its settings has no `shariffServicesSelected` (the schema allows null). `array_map()` on null threw a `TypeError` on every article page (`Templates::Article::Details`, swallowed by the hook and written to the PHP log), and the sidebar block failed the same way. The list is now read as an empty array: no buttons below the article and no block, until services are chosen. Also initialises `$doiUrl`, read when the sharing link is not the DOI. |

The plugin release number was bumped above the official `3.5.1.1` so that OJS accepts the upload on
top of an existing official install.

## Compatibility & branches

| PKP version | Branch | Plugin release | Upstream base |
|-------------|--------|----------------|---------------|
| OJS/OMP 3.5.x | [`stable-3_5_0`](../../tree/stable-3_5_0) *(default)* | 3.5.1.5 | [`ojsde/shariff@140b457`](https://github.com/ojsde/shariff/commit/140b457) (3.5.1.1) |

> Running 3.4 or earlier? Use the official repository:
> [ojsde/shariff](https://github.com/ojsde/shariff). Note that the `pt_PT` folder there carries the
> same gaps described above.

## Installation

1. Install via **Settings → Website → Plugins → Upload A New Plugin**, or extract the folder into
   `plugins/generic/` so you get `plugins/generic/shariff/`.
2. Enable **Shariff Plugin** under the *Generic* plugins list.
3. Configure it in **Settings → Website → Appearance → Shariff**: services, theme, position
   (footer, sidebar or publication page), orientation and the sharing link (page URL or DOI URL).

To display share counters you also need the
[Shariff PHP backend](https://github.com/heiseonline/shariff-backend-php) in a `shariff-backend`
folder at the top level of the OJS installation — see the upstream documentation. Without that
folder the buttons simply show no counters; the plugin leaves `data-backend-url` out entirely.

## Credits & authorship

The Shariff plugin is developed by **Universitätsbibliothek Freie Universität Berlin** /
[OJS-de.net](https://www.ojs-de.net) — see [ojsde/shariff](https://github.com/ojsde/shariff). The
bundled [Shariff](https://github.com/heiseonline/shariff) library (v3.3.1) is by **heise online**
(MIT License). The backend-URL fix (#4) follows [Diego Abadan](https://github.com/diegoabadan)'s
[ojsde/shariff#55](https://github.com/ojsde/shariff/pull/55)–[#57](https://github.com/ojsde/shariff/pull/57).
OJSBR contributed the Portuguese translations and the language-code fix (submitted upstream) and
the fix for journals without services (#5). Distributed under the **GNU GPL v3** — see [`LICENSE`](LICENSE).

## Keeping in sync

Watch [ojsde/shariff#54](https://github.com/ojsde/shariff/pull/54) (translations) and the upstream
repository, and retire this build as soon as the changes land in an official release. The
backend-URL fix (#4) is the same as the open [ojsde/shariff#55](https://github.com/ojsde/shariff/pull/55)–[#57](https://github.com/ojsde/shariff/pull/57);
the fix for journals without services (#5) has not been submitted upstream. Both have to be
reapplied on top of any new upstream code until they land there.
