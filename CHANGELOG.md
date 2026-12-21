# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- **Website: Google Analytics recorded almost nothing.** Visitors outside the EEA and the UK never see the cookie banner, and nothing granted analytics for them, so Google Analytics only sent cookieless pings, which its reports do not show; in the EEA and the UK the first page view went out before the banner's consent update even when the visitor had accepted. The banner now grants analytics where no consent is required (`outsideRegion: grant`), keeps it off for browsers that send Global Privacy Control (`gpc: honor`), and deletes the `_ga` cookies when analytics is rejected or withdrawn; the Consent Mode default waits up to 1 s for the banner (`wait_for_update`), and `check-site.mjs` fails a page without it. The cookie policy page says so.

### Changed

- **Website built with ssg 1.9.25** and its cookie-consent worker (consent update before gated scripts, `outsideRegion`, GPC, declared cookies, a geo answer that shows the banner when the country is unknown).

## [1.3.5] - 2026-11-13

### Fixed

- **The browser bundle did not load in Safari 15.4 to 16.3** ([#35](https://github.com/spagu/XSLT-Processor/issues/35)): `SyntaxError: Invalid regular expression: invalid group specifier name`. The check for unpaired surrogates of EXSLT `str:encode-uri()`/`str:decode-uri()` used a regex lookbehind, which Safari only parses from 16.4, and a syntax error stops the whole script. It is now a loop over the code units. The build targets the browsers of docs/BROWSER-SUPPORT.md (Chrome/Edge 93, Firefox 92, Safari 15.4) instead of plain ES2022, and `src/browserSupport.test.js` fails on any lookbehind, `v` flag or built-in newer than Safari 15.4 in the sources.
- **@tradik/xslt3 1.0.1 loads in Safari 15.4 to 16.3 as well** (issue #35): title-case number words (`format-integer($n, 'Ww')`) used a regex lookbehind, now a captured word start; the `m` flag's `^` still needs a lookbehind, which is now built at run time after a check of the engine, so Safari before 16.4 gets FORX0002 naming the cause for that one pattern instead of a bundle that does not load. The browser-support test scans `packages/xslt3/src` too.

### Added

- **`fetchOptions` for cross-origin requests** ([#34](https://github.com/spagu/XSLT-Processor/issues/34)): a `RequestInit` for the requests the processor makes itself with `fetch` (the asynchronous API's `xsl:import`, `xsl:include` and `document()` without a loader), e.g. `new XSLTProcessor({ fetchOptions: { credentials: "include" } })` for a server on another origin that needs cookies, the same opt-in as `crossorigin="use-credentials"`. `importStylesheetAsync()` and `transformAsync()` take `fetchOptions` for one call too; the call's `signal` still cancels the request, and a loader of yours is not affected. Documented in docs/LOADERS.md.

### Changed

- **Dependencies and CI**: development dependencies at their latest releases (jsdom 31.0.1, @playwright/test 1.65.0, ESLint 10.14.0, Prettier 3.10.1, linkedom 0.18.15) with minimatch held at 11.0.8 through `overrides` (GHSA-g3hv-75wg-m249 in ESLint's own dependency; `npm audit` is clean); actions/setup-node 7.1.0, actions/upload-artifact 7.0.2, actions/download-artifact 8.0.2; the website is built with ssg 1.9.7, which fixes the fingerprinting of CDN file names we reported (spagu/ssg#316), so the changelog page names the CDN bundle correctly again.

### Security

- **source-map-js 1.2.2** (CVE-2026-93749, GHSA-68fv-2mgg-jv7q, event-loop denial of service through indexed source-map section offsets): a development-only, transitive dependency (jsdom → css-tree), raised in the lockfile; the published packages never contained it. jsdom, the development DOM and the CLI's optional peer, goes to 30.1.3 at the same time.

### Documentation

- **LJ Create's logo on its reference card**, as LJ Create offered in #17: the card shows a logo on a light plate (a `--color-logo-plate` token, white in both colour schemes, since logos are drawn for light backgrounds) when its entry in `site/references/references.json` has one; only a complete logo (a file under `images/references/`, an alt text, its intrinsic size) is published. The approval filter moved to `site/scripts/approved-references.mjs`.
- **References: LJ Cloud, LJ Create's learning portal** (cloud.ljcreate.com), which renders its course menus and lesson content with the library, listed with the reporter's permission (issue #17). The references tests read the approved entries from the data file instead of a fixed list.

## [1.3.4] - 2026-10-12

### Fixed

- **Redundant `xmlns` declarations on copied elements in Firefox and with @xmldom/xmldom** ([#30](https://github.com/spagu/XSLT-Processor/issues/30)): XHTML content copied with `xsl:copy-of` into an XHTML result got its own `xmlns="http://www.w3.org/1999/xhtml"` on every copied element (`<p xmlns="…">` inside `<html xmlns="…">`). Whether the namespace was already in scope was asked of the DOM's `lookupNamespaceURI`, which in Firefox and xmldom only reads `xmlns` attributes and so answered "no" for an element whose own name carries the namespace. The library now resolves prefixes itself by the DOM Standard's algorithm (`namespaceLookup.js`), for copies, literal result elements and prefixed `cdata-section-elements`.

### Changed

- **html output writes `<meta charset="UTF-8">`** (the output encoding) as the first child of `head`, as Chrome 153's libxml2 does, instead of `<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">`; `new XSLTProcessor({ legacyContentTypeMeta: true })` (or `contentTypeMeta: "http-equiv"` for `serializeResult()`) keeps the old form, which the libxslt conformance runner uses. XHTML 1.0 documents written with the xml method keep the http-equiv form, as Chrome does.
- **`xsl:sort` without `lang` sorts text as Chrome does** ([#30](https://github.com/spagu/XSLT-Processor/issues/30)): English collation with upper case first, whatever the browser's language (measured in Chromium 153 under en-US, sv-SE and de-DE), instead of Unicode code points: "Earth’s Axis" now comes before "Earthquake", "Earth" before "earth", "Ångström" among the a's, "§112" and "100-00" before letters. `lang` and `case-order` work as before. The previous claim that Chrome sorts by code point came from `xsltproc`, which collates with the C library locale; the libxslt case `general/bug-166` is excluded as implementation-defined for that reason.
- **`transformToFragment()` of a stylesheet without `xsl:output method` into an HTML document parses the output as HTML whatever its root element**, as Chrome does: `<report>` becomes an `HTMLElement` named `report` in the XHTML namespace, `<html>` roots lose their `html`/`head`/`body` tags. A declared `method="xml"` keeps the nodes as before.
- **The "Cannot load @tradik/xslt3" message names `yarn add`, `pnpm add` and `bun add`** next to `npm install`; it also appears under Yarn Plug'n'Play, whose resolution error is different.

### Added

- **Installs with yarn, pnpm and bun, tested in CI** (task 0046): a `package-managers` job and `npm run test:package-managers` (`make test-package-managers`) pack the three packages and install them with npm, Yarn 1.22, Yarn 4 in Plug'n'Play mode, pnpm and bun, then check CommonJS, ESM with the `/polyfill` entry, `xsltVersion: "auto"` with and without `@tradik/xslt3`, `xslt --version` and `xslt-migrate-check --version`. The install sections of the READMEs, the website and the `/migrate/` wizard list `yarn add`, `pnpm add` and `bun add` (and `pnpm dlx`/`bunx` for the checker; Yarn 4 refuses packages published less than a day ago in `yarn dlx`).
- **Website: references** (`/references/`, a "Used by" band on the home page, a footer link): the projects that use the library, Schema Resume and Job Tailor (only entries with `approved: true` in the hand-maintained `site/references/references.json` are published); npm downloads of the last month and GitHub stars fetched at build time with a 5 s timeout, cached in the git-ignored `site/data/stats.json` and falling back to the committed `site/references/stats.json` (`SITE_OFFLINE=1` skips fetching), shown with their date; and the specifications and test suites the library is verified against (W3C XSLT 1.0, XPath 1.0, XSLT 3.0, XPath 3.1, Serialization 3.1, libxslt corpus 299/299, qt3tests 21,770/21,787, xslt30-test 7,772/7,914, Chrome's deprecation announcement). A test keeps the quoted numbers in step with docs/CONFORMANCE.md and docs/XSLT3.md.

### Documentation

- **README badges read their values live**: Node.js version and licence come from the published package (`engines`, `license`) instead of being typed in, the root README shows the current versions of `@tradik/xslt3` and `xslt-migrate-check` next to the library's, monthly npm downloads and the latest GitHub release; the package READMEs do the same for their own package.

## [1.3.3] - 2026-10-02

### Added

- **"Listen" on blog posts**: a player under the title reads the article aloud with the browser's own speech synthesis (Web Speech API), nothing sent anywhere and no dependency: Listen / Pause / Resume, Stop, speed 0.8× to 1.5×, the block being read highlighted and its position announced. Headings, paragraphs and list items are read; code blocks are announced as "Code sample", images by their alt text (so the charts are described), tables by their caption. Sentences are spoken in pieces of at most 220 characters, as Chrome stops long utterances. Hidden in browsers without speech synthesis.
- **Online check on the website** (`/check/`, "Will your XSLT survive Chrome 158?"): drop files, a folder or a `.zip` and get the xslt-migrate-check report in the browser, nothing uploaded: migration readiness (compatible automatically ÷ findings), whether `XSLTProcessor` and `<?xml-stylesheet?>` were found, stylesheets, compatible and to review, the recommended runtime and the steps with their commands, a findings table filtered and sorted by rating, "Copy report" (Markdown) and "Download HTML report" (the `--html` page). Zips are read without a library (`DecompressionStream`); caps 50 MB and 5,000 files, binary files and the CLI's ignored folders skipped. The analysis is the package's `xslt-migrate-check/analyze`, bundled to `vendor/migrate-check.browser.min.js` (27 kB, 10 kB gzip) by `site/scripts/vendor.mjs`. Linked from the home page, the wizard's first step, the how-to and docs/MIGRATE-CHECK.md; a Playwright spec drops a folder, a zip and a damaged zip and fails on any request to another origin, run by `site.yml` after the build.
- **xslt-migrate-check 0.3.0: `--fix`, `xslt-migrate-test` and a browser entry**. `--fix` writes `migration.patch` (unified diff, reviewed and applied with `git apply`) with the mechanical part of the migration: `import "@tradik/xslt-processor/polyfill";` (or `require`) at the top of scripts that use `XSLTProcessor`, the CDN `<script>` in pages with inline use, the XHTML loader `<script>` as the first child of `<?xml-stylesheet?>` documents, and the dependencies in package.json (`^1.3.3`, the first release with the polyfill entry, plus `@tradik/xslt3` for 2.0/3.0); line endings, BOM and encodings are kept, stylesheets are never changed, and `--fix --write` applies it in place on a clean git tree (or with `--force`). The second command, `xslt-migrate-test`, runs every XML + XSL pair (from `<?xml-stylesheet?>`, `--pairs` or `--xml/--xsl`) on a reference engine (Chromium's native XSLT through Playwright, else `xsltproc`) and on this library, compares the parsed output and reports MATCH / DIFFERENT OUTPUT / ERROR and the compatibility percentage, with the first difference shown (`--json`, `--html`, `--fail-under`); `@tradik/xslt-processor`, `@tradik/xslt3` and jsdom are optional peer dependencies it loads when present. `xslt-migrate-check/analyze` exports `analyzeFiles()`, the analysis without Node.js built-ins (7 kB gzip in a browser bundle). Documented in docs/MIGRATE-FIX.md and docs/MIGRATE-TEST.md.
- **Migration wizard on the website** (`/migrate/`, "Migrate" in the header, linked from the home page and the how-to): five steps (scan, install, add one line, test, deploy) adapted to three answers (how the project uses XSLT, which version, bundler or plain pages), shown with CSS alone so the page works without JavaScript; a small script remembers the answers in the browser.
- **xslt-migrate-check 0.2.0: a migration report instead of counts**. Every finding gets a rating and a reason (`HIGH  src/report.js  Uses native XSLTProcessor`, `MEDIUM  styles/report.xsl  Uses document()`, `LOW  styles/simple.xsl  Standard XSLT 1.0`); the terminal opens with a "Chrome 158 Migration Report" (risk, native usages, xml-stylesheet files, stylesheets, compatible automatically, manual review, recommended runtime, estimated difficulty with the reason), then "What to do": the recommendation for each kind of finding with the commands and the one-line fixes, ordered by how many files it covers. Detection now understands `DOMParser` as context, `setParameter`, EXSLT modules by name, MSXML (`msxsl:script` and functions, with `msxsl:node-set` rated LOW because the library implements it), other extension functions and namespaces, and `xsl:include`/`xsl:import` targets missing from the project; `xsltproc` in npm scripts counts as a server-side signal. `--html [path]` writes `xslt-migration-report.html`, a self-contained page (no external requests, light and dark) for a developer, a manager or a client, rendered from the same analysis as `--json`, which gains `findings`, `summary` and `recommendations` after the 0.1.0 keys. Checked on the libxslt conformance corpus: 584 stylesheets, 499 LOW, 85 MEDIUM, none HIGH.
- **`import "@tradik/xslt-processor/polyfill"`**: a second package entry for bundled code, imported for its effect: it installs this `XSLTProcessor` as the global one where the browser has no working native XSLT and applies an unapplied `<?xml-stylesheet?>`, the same as the browser bundle does on load; in browsers with XSLT it changes nothing. ESM `dist/polyfill.js` and CommonJS `dist/polyfill.cjs` call the package's own bundle, so the library loads once. Tested in Chromium without XSLT (`chromium-noxslt`).

### Changed

- **xslt-migrate-check risk levels are NONE, LOW, MEDIUM, HIGH** (0.1.0 had no LOW): a project with only standard XSLT 1.0 stylesheets is now LOW, not MEDIUM, so `--fail-on medium` no longer fails it; `--fail-on low` is new.
- **CI runs what the change touches**: `test.yml`, `browser.yml` and `conformance.yml` have `paths` filters for the code they check, and `site.yml` for the site, the docs and the code the site is built from; a website or documentation change no longer runs the library's tests, and the documentation link check moved into `site.yml` as well. The table is in docs/DEVELOPMENT.md (Continuous integration).

### Fixed

- **Vendor bundles keep their CDN URLs intact**: ssg rewrites asset file names inside scripts too (spagu/ssg#316), so `vendor.mjs` writes the dot before `js` in CDN URLs of a bundle as `\x2e` (the same string at run time), and the site check also scans the built scripts. The online check's bundle may not import any Node.js built-in (the build fails): the HTML report writer moved to `report/htmlFile.js` and the ignore list to `ignore.js` in xslt-migrate-check, so the pure modules bundle as they are. `check-site.mjs` is split into page, link (`check-links.mjs`) and CDN (`check-cdn.mjs`) checks.
- **xslt-migrate-check "What to do" counts files to change**: the polyfill step counted the stylesheets those scripts run (10 files for one script); it now counts the scripts and pages, and names the stylesheets in its explanation. An `<?xml-stylesheet?>` document that already loads the library counts as migrated, migrated pages keep their stylesheets rated as browser-side, and the loader text says where the line goes (first child of the document element).
- **The website's site check fails on a CDN URL with a fingerprinted file name**: ssg's fingerprinting rewrites an asset file name wherever it stands next to a quote, slash or parenthesis in a page, including code samples that point at jsDelivr, which then name a file the CDN does not have (reported as spagu/ssg#316). The wizard writes the quotes of its snippets as `&quot;`, and `check-site.mjs` now reports any jsDelivr or unpkg URL of these packages that carries an 8-digit hash.
- **Docker build failed since the `xslt-migrate-check` workspace**: `npm ci` in the image needs every workspace's package.json, and the Dockerfile copied only `packages/xslt3`'s. It copies `packages/migrate-check/package.json` too; `.dockerignore` leaves the local `tasks/` notes out of the build context.
- **`make publish` ended with "npm now has" and an npm 404 after a successful first publication**: the registry can take a minute to list a brand-new package, so the final check asked too early. It now retries the lookup for up to a minute and otherwise says plainly that the package was published and will show up shortly. The publication itself was never affected (`+ xslt-migrate-check@0.1.0`).

## [1.3.2] - 2026-10-02

### Added

- **`xslt-migrate-check`** (`packages/migrate-check`, `npx xslt-migrate-check .`): a dependency-free scanner that finds the XSLT a project runs in the browser (`XSLTProcessor` usages in JavaScript and templates, XML documents rendered with `<?xml-stylesheet?>`, HTML pointing at XSL, the stylesheets with their version and the features they use, MSXML extensions), rates the Chrome compatibility risk (HIGH, MEDIUM, NONE) and prints the one-line migration; `--json` for tools, `--fail-on high|medium` for pipelines. Documented in docs/MIGRATE-CHECK.md, published from the same release tag (`make publish-migrate-check`).
- **Migration how-to on the website** (`/blog/migrating-from-native-xslt/`): find what breaks with the checker, one line for pages that call `XSLTProcessor`, one line inside XML documents with `<?xml-stylesheet?>`, XSLT 2.0/3.0, testing today with `chrome --disable-blink-features=XSLT`, and rendering on the server instead. The home page gets a "Find out what breaks" section and a hero line for the checker; the docs navigation gets "Migration checker".
- **One line keeps `<?xml-stylesheet?>` documents rendering without native XSLT**: a browser without XSLT shows such an XML document raw but runs an XHTML `<script>` found in it, so `<script xmlns="http://www.w3.org/1999/xhtml" src="…/xslt-processor.browser.min.js"></script>` after the processing instruction makes the bundle fetch the stylesheet (and its imports) relative to the document, transform the document and replace it with the result, scripts of the result re-created so they run. New exports `findXmlStylesheet`, `needsXmlStylesheet`, `applyXmlStylesheet` and `autoApplyXmlStylesheet`; the browser bundles call the last one next to `installGlobal()`. Verified in Chromium with Blink's XSLT feature disabled (`--disable-blink-features=XSLT`, what Chrome 158 ships), which the browser tests now run as the `chromium-noxslt` project.

### Changed

- **`make publish` without an authenticator code**: pressing Enter at the one-time password prompt publishes with npm's approval in the browser (`npm publish` without `--otp`), for accounts whose second factor is a passkey or a security key, or when the authenticator is out of reach. A code still has to be 6 digits; `OTP=123456` still works for scripted runs.

### Documentation

- **Release steps corrected** (docs/DEVELOPMENT.md): the Release workflow starts when a GitHub release is published, not when a `v*` tag is pushed as the page said; the steps now include `gh release create` and the manual `make publish` from the tag.

## [1.3.1] - 2026-10-02

### Fixed

- **`transformToFragment()` with html output into an XML owner document** ([#17](https://github.com/spagu/XSLT-Processor/issues/17)): the fragment kept the result elements in no namespace with their names as written, so `XMLSerializer` wrote `<img .../>` and no `xmlns`. Chrome and Firefox return what the HTML parser makes of the output whatever the owner document (`document.implementation.createDocument("", "XmlTransform", null)` included): XHTML-namespace `HTMLElement`s with lower-case names, `tbody` in tables, `html`/`head`/`body` tags dropped. The processor now parses html output the same way for any owner document and adopts the nodes into it; `XMLSerializer` then writes `<div xmlns="http://www.w3.org/1999/xhtml" ...><img ... /></div>`, byte for byte as Firefox's on the reporter's stylesheet. DOMs without an HTML parser (xmldom) get the result nodes as XHTML elements with lower-case names instead. Same for @tradik/xslt3 through `xsltVersion: "auto"`.
- **`transformToFragment()` with `method="text"` returned the result elements** besides the text; Chrome and Firefox return one text node with the text output (an empty fragment for no text), and so does the processor now.

### Changed

- **`transformToFragment()` with xml output into an HTML document keeps the result nodes as they are**: elements in no namespace stay in no namespace, as Chrome and Firefox both return them (a comparison of the native `XSLTProcessor`s with this one over 26 output scenarios found it). Since 1.2.0 they became XHTML elements, on the belief that browsers did that; a page that relied on `<ul><li>` from `method="xml"` rendering as a list should declare `method="html"` (the default when the result starts with `html`), as it would have to in Chrome, or pass `new XSLTProcessor({ legacyXhtmlFragments: true })` (deprecated, like `legacyNameTests`) to keep the old behaviour while it does.
- `make publish` and `make publish-xslt3` ask for the npm one-time password after the build and the tests, just before publishing: a code is valid for about 30 seconds and the checks take minutes, so `make publish OTP=123456` expired before it was used. `OTP=…` still works for scripted runs.

### Documentation

- **Website wording for XSLT 2.0 and 3.0**: the home page said "XSLT 1.0 · XPath 1.0 · EXSLT" and the title "XSLT 1.0 in JavaScript"; they now name XSLT 1.0, 2.0 and 3.0 and XPath 3.1, with an install hint for `@tradik/xslt3` under the npm command. The playground mode is called "XSLT 2.0 / 3.0", because the 3.0 engine runs `version="2.0"` stylesheets as written (the page says so). "In development" is gone from the site, README.md, docs/README.md and docs/DEVELOPMENT.md, and the social card (og-card.png) is regenerated with the new text.
- **Benchmarks: every version in one chart** (docs/BENCHMARKS.md): the page opens with "All versions", one chart and two tables (median time, peak memory) with 1.1.3, 1.2.0, 1.3.0 and @tradik/xslt3 1.0.0 on the nine XSLT 1.0 scenarios both recorded runs share, and the geometric mean speed-up of each over 1.1.3 (1.40×, 1.49×, 2.89×). It is built from the existing results.json and results-xslt.json, so nothing was re-measured; each version has its own lane, colour and shape. The detailed runs follow under their own headings. `node scripts/benchmark/charts.mjs --suite overview` redraws it, and the release and xslt suites refresh it too.

## [1.3.0] - 2026-10-02

The first release of **`@tradik/xslt3` 1.0.0**, a separate XSLT 3.0 and XPath 3.1 engine (99.9% of the W3C qt3tests, 98.2% of xslt30-test), and an opt-in route to it from `XSLTProcessor` (`xsltVersion: "auto"`). The XSLT 1.0 behaviour of `@tradik/xslt-processor` is unchanged by default.

### Fixed

- **The standalone XPath API was very slow on @xmldom/xmldom** (task 0036): `evaluateXPath`, `selectXPath` and `XPathEvaluator` sorted node-sets with one `compareDocumentPosition` call per comparison whenever the DOM had the method, and xmldom's is written in JavaScript: `sum(//item/@price)` over 20,000 items took 27.9 s, now 30 ms. They now number the trees once per evaluation unless the DOM compares positions natively (browsers), as transformations already did; an `XPathEvaluator` reused across evaluations numbers the trees again for each one, so changes to the document between calls are seen.

### Documentation

- **ssg 1.8.64** for the website: it fixes the two ssg bugs we reported, spagu/ssg#309 (fingerprinting left ES module imports unrewritten) and #310 (heading ids differed from GitHub's for linked headings). CSS and JS are fingerprinted again (`fingerprint: true`) and cached for a year as immutable; the `max-age=0` workaround is gone. `check-site.mjs` finds `css/tokens.css` under its fingerprinted name.
- **Chrome's removal dates corrected**: README.md and docs/BROWSER-SUPPORT.md said Chrome 164 (August 2027). Chrome's announcement says XSLT stops working in stable Chrome 158 on 17 November 2026, and for everyone (origin trial and enterprise policy included) in Chrome 176 on 17 August 2027. Firefox and WebKit support the removal without dates.

### Added

- **XSLT 2.0 and 3.0 through the familiar API, opt-in** (task 0034): `new XSLTProcessor({ xsltVersion: "auto" })` runs stylesheets that declare version 2.0 or 3.0 with `@tradik/xslt3` (an optional peer dependency, loaded with `import()` only then); version 1.0 stylesheets stay on the XSLT 1.0 engine. The asynchronous API loads the engine by itself, the synchronous W3C API after `await XSLTProcessor.preload()`. CLI: `--xslt-version auto`; the standalone executables embed `@tradik/xslt3`. The default (`"1.0"`) is unchanged: a `version="2.0"` stylesheet still runs in XSLT 1.0 forwards-compatible mode, as in Chrome. The bridge adds about 4 kB to the minified browser bundle.
- `evaluateXPath`, `selectXPath` and `selectFirstXPath` accept the evaluator limits `maxResultSize`, `maxRecursionDepth` and `maxStringLength` in their options; the defaults are unchanged (10,000 nodes per step, see docs/SECURITY-LIMITS.md).
- **XPath benchmark** (`npm run bench:xpath`, docs/BENCHMARKS.md): XPath 1.0 in `@tradik/xslt-processor` against XPath 3.1 in `@tradik/xslt3` on the same 20,000-item document, with jsdom and @xmldom/xmldom, plus XPath 3.1-only scenarios; a pre-check confirms both engines return the same results. On jsdom the new engine is 1.10 times slower on geometric mean, on xmldom 27 times faster. It found that the 1.0 package's standalone XPath API sorts slowly on xmldom (7 to 33 s for 20,000 nodes; transformations are not affected), tracked as a separate fix.
- **@tradik/xslt3 XPath is faster than the 1.0 package on jsdom** (task 0037): about 3 times on geometric mean over the shared benchmark scenarios (it was 1.10 times slower). DOM walks use `firstChild`/`nextSibling` instead of jsdom's `childNodes` wrappers, attributes are looked up by name, document order numbers only tree nodes, `//T[P]` with positional predicates walks the tree once, descendant results are memoized per evaluation (the grouping scenario went from 7.5 s to 0.6 s), string comparisons skip casts, and `evaluateXPath` caches the 64 most recently compiled expressions.
- **XSLT benchmark** (`npm run bench:xslt`, docs/BENCHMARKS.md): the same XSLT 1.0 stylesheets on both engines (identical output after a pre-check; `@tradik/xslt3` is 2.1 times faster on jsdom and 1.9 times on xmldom on geometric mean), the same tasks rewritten idiomatically in XSLT 3.0 (a further 1.7 times), XSLT 3.0-only scenarios (grouping, regex, iterate, JSON, maps, higher-order functions, accumulators, merge), start-up and bundle size. The XPath benchmark: `@tradik/xslt3` 3.2 times faster than the 1.0 package's XPath on jsdom, 2.7 times on xmldom. SaxonJS can be measured locally with `--saxon-dir`; its numbers are not published because its licence does not clearly allow it.
- **@tradik/xslt3 fixes from the XSLT benchmark** (task 0038): `xsl:number level="any"` was quadratic (8,000 nodes: 42 s on jsdom, now 34 ms; `level="single"` sibling counting likewise); transformations without a source document no longer need `createDocument`; `method="html"` in version 1.0 and 2.0 stylesheets defaults to HTML 4.01 (no doctype), version 3.0 to HTML5; `json-to-xml` and `parse-json` build their results while parsing (peak memory for 5 MB of JSON about 25% lower).
- **@tradik/xslt3 conformance work**: xslt30-test **7,772 of 7,914 (98.2%)**, XSLT functions 88% → 99%. Raw results (`buildTree: false`, JSON and adaptive output deliver maps and arrays), `fn:transform`, `fn:snapshot`, memoized functions (`cache="yes"`), composite keys, resources in transformations (`textLoader`, `xmlParser`, `collections` options), external parameters as `xs:untypedAtomic` (`paramsAsUntyped`, exported `untypedAtomic()`), error locations (`error.location`, line in the message), German number words and ordinals, `xsl:try` that leaves errors of outer variables alone, the static stage loading modules in order (XTSE3450), package fixes, and loaders that receive the base URI as a second argument.
- **XSLT 3.0 packages and conformance** (task 0031, part B): `xsl:package`, `xsl:use-package` with version ranges, `xsl:expose`, `xsl:accept`, `xsl:override` and `xsl:original`, visibility rules and abstract components; packages come from a `resolvePackage(name, versionRange)` option of `compileStylesheet` (`versionMatches` is exported). Dozens of static error checks, XSLT 3.0 rules for version 2.0 stylesheets, the default output method, `parameter-document`, base URIs of constructed nodes, `xsl:number` `start-at`, and the backwards-compatible (version 1.0) mode in the W3C runner. The runner's per-test time limit is 30 s. W3C xslt30-test: **7,522 of 7,901 (95.2%)**.
- **XSLT 3.0 instructions** (task 0031, part A): `xsl:iterate` (with `next-iteration`, `break`, `on-completion`, on the work stack), accumulators (`accumulator-before`/`-after`, `use-accumulators`), `xsl:merge`, `xsl:on-empty`, `xsl:on-non-empty`, `xsl:where-populated`, `xsl:evaluate` (switch off with `transform({ dynamicEvaluation: false })` for untrusted input), `xsl:assert` (`assertions: false`), `xsl:fork`, `xsl:source-document`, enforced `xsl:context-item` and `xsl:global-context-item`, the full XSLT 3.0 pattern grammar, and text value template fixes. W3C xslt30-test: **6,759 of 7,787 (86.8%)**, up from 81.2%.
- **XSLT 2.0 and 3.0 transformations** in `@tradik/xslt3` (task 0030): `compileStylesheet()` and an `XSLTProcessor` facade. The static stage (`use-when`, static parameters, shadow attributes, include/import precedence, simplified stylesheets), all XSLT 2.0 instructions (`for-each-group`, `analyze-string`, `xsl:function`, tunnel parameters, `next-match`, `xsl:number`, keys, `result-document` with its own serialization, character maps, `xsl:message`) and from 3.0 `xsl:try`/`catch`, maps, mode `on-no-match`, text value templates and `initial-function`. Template recursion runs on an explicit work stack (10,000 levels). Against the W3C xslt30-test suite: **6,277 of 7,734 applicable tests (81.2%)**; CI runs it against a baseline.
- **Playground: XSLT 3.0 mode** (`?mode=xslt3`): run XSLT 3.0 and 2.0 stylesheets with `@tradik/xslt3` next to the XSLT 1.0 mode, with `xsl:output` honoured, `xsl:result-document` outputs listed by URI, `xsl:message` output and errors with their W3C code; twelve tested examples (grouping, `analyze-string`, typed functions, text value templates, `iterate`, JSON, `try`, `merge`, accumulators, result documents, a Muenchian 1.0 stylesheet rewritten); a link runs the same stylesheet in the other engine for comparison. XSLT 3.0 and XPath 3.1 share one engine bundle (111 kB gzip), loaded only in those modes.
- **Playground: XPath 3.1 mode** (`?mode=xpath`): evaluate XPath 3.1 with `@tradik/xslt3` against your XML, with variables and namespace prefixes; results listed with their types, item count and time, errors with their W3C code; nine examples (for/let, sort with a key, maps, regex, format-date, `=>`, fold-left, namespaces). The engine is a separate browser bundle (145 kB, 51 kB gzip) loaded only when the mode is opened.
- **Cookie consent on the website** with ssg's cookie-consent worker (`site/workers/cookie-consent/`): the banner opens by itself in the EEA and the UK (a Cloudflare Pages Function checks the visitor's country), offers *Reject all*, *Save choices* and *Accept all*, and can be reopened from *Cookie settings* in the footer. Google Analytics runs in Consent Mode v2 with storage denied until the visitor accepts analytics. New page `/cookie-policy/`. The site is deployed from `site/public`, where ssg puts the Functions.
- **`make publish OTP=123456`** (and `make publish-dry`): publish `@tradik/xslt-processor` to npm by hand from a clean checkout of the release tag, after the build, the tests and the conformance suite; see docs/DEVELOPMENT.md.
- **Google Analytics 4** on the website (`G-QX8Y8L1B20`, `variables.ga_id` in site/ssg.yaml) and on the redirect page of the old address; it is the site's only tracking: the Google Tag Manager placeholder (`GTM-XXXXXXX`) is removed, and `check-site.mjs` checks every page for Google Analytics and against Tag Manager.
- **Blog on the website** (`/blog/`) with RSS (`/blog/rss.xml`) and Atom (`/blog/feed.xml`) feeds, linked from the header and footer and announced to feed readers on every page. First articles: the 1.3.0 release (XSLT 3.0 one option away), ten XSLT 1.0 rules that surprise experienced developers (with the patterns that make stylesheets slow), a look back at 1.2.0 and 1.2.1 (libxslt parity, 3,000-level recursion, the macOS and Windows binary fix), why Chrome turns off XSLT on 17 November 2026, what that breaks and the options, and why XSLT 2.0/3.0 is a separate package (`@tradik/xslt3`), with SVG charts in light and dark colours. Posts are Markdown files in `site/posts/` (see docs/DEVELOPMENT.md).
- **XSLT 2.0 / 3.0 track started** ([docs/XSLT3.md](docs/XSLT3.md)): the repository is an npm workspace monorepo, and `packages/xslt3` holds `@tradik/xslt3`, a separate engine for XSLT 3.0 and XPath 3.1 that will also run 2.0 stylesheets and 1.0 ones in backwards-compatible mode. Not published yet. `@tradik/xslt-processor` is unchanged (same files, still zero dependencies); `npm run test:xslt3` runs the new package's tests.
- **XPath 3.1 parser** for the new engine (task 0026): the complete XPath 3.1 grammar (FLWOR `for`/`let`, quantifiers, maps, arrays, lookups, inline and partially applied functions, `=>`, `!`, sequence types) into an AST with W3C error codes. It accepts or rejects 21,232 of 21,787 applicable qt3tests expressions as expected (97.5%, no failures); the rest need static analysis.
- **XPath data model** for the new engine (task 0027): the 47 built-in XSD 1.1 atomic types with their hierarchy and facets, lexical and canonical forms, the complete casting table of F&O 3.1 section 19, value and general comparisons (including the XPath 1.0 backwards-compatible mode), numeric, date/time and duration arithmetic, atomization and effective boolean value. `xs:decimal` and `xs:integer` are exact (BigInt): decimal division keeps at least 18 fraction digits; years run to ±999,999,999.
- **XPath 3.1 evaluator** for the new engine (task 0028): `compileXPath` and `evaluateXPath` in `@tradik/xslt3`. Static analysis (unknown prefixes, variables, functions, types), compilation to closures, all axes over any DOM (jsdom, @xmldom/xmldom, browsers) with document order computed once per tree, FLWOR `for`/`let`, quantifiers, maps, arrays, lookups, inline functions, partial application, function coercion, higher-order functions (`for-each`, `filter`, `fold-*`, `sort`, `apply`), `map:` and `array:` modules, and the XPath 1.0 backwards-compatible mode. Against the W3C qt3tests suite it passes 20,778 of 21,787 applicable tests (95.4%); the parse stage passes 99.9%. CI runs both against baselines; the runner isolates each test in a worker with a time limit.
- **Serialization 3.1** for the new engine (task 0032): `serialize`, `serializeChunks` and `serializeToBytes` in `@tradik/xslt3`, and `fn:serialize`. Methods xml, xhtml, html (HTML 4.01 and HTML5 rules), text, json and adaptive; all 21 serialization parameters, character maps, Unicode normalization, encodings with character references for unencodable characters, namespace fixup, indentation that never touches significant whitespace, and an iterative tree walk (a 50,000-deep tree is written in chunks).
- **Function library, part 2** (task 0029): JSON (`parse-json`, `json-doc`, `json-to-xml`, `xml-to-json`), `unparsed-text`, `unparsed-text-lines`, `unparsed-text-available`, `parse-xml`, `parse-xml-fragment`, `parse-ietf-date`, `random-number-generator`, `id`, `element-with-id`, `idref`, `collection`, `uri-collection`, `collation-key`, and fixes found by the W3C suite (`resolve-uri` without base, `min`/`max` type promotion, UCA collation strengths, English date name abbreviations, `normalize-unicode` FULLY-NORMALIZED, relative collation URIs, `xs:duration` seconds without digits). New dynamic options `textLoader`, `xmlParser` and `collections`. **Expressions cannot read files by default**: `unparsed-text` and `json-doc` read nothing unless the host passes a `textLoader` (`readFileUri` reads `file:` URIs in Node.js, for trusted expressions), as `doc()` needs a `documentLoader`. qt3tests: **21,767 of 21,787 applicable tests (99.9%)**.
- **Function library, part 1** for the new engine (task 0029): 131 F&O 3.1 functions: strings and collations (codepoint, HTML case-insensitive, UCA via `Intl.Collator`), regular expressions (`matches`, `replace`, `tokenize`, `analyze-string`) with the XSD/XPath regex syntax translated to JavaScript (character class subtraction, `\p{Is...}` blocks, flags `s m i x q`), numeric and `math:` functions, `format-integer`, `format-number` and `format-dateTime/date/time` (English, Gregorian and ISO calendars), date/time components and time zones, URI resolution, sequences, `deep-equal` and aggregates. Fixed in the data model: equal infinities compared as unequal (`INF - INF` is NaN).
- **W3C test suite runners** for the new engine (task 0033): `npm run suites:fetch` downloads qt3tests and xslt30-test at pinned commits (SHA-256 checked) into the temp directory, and `npm run test:qt3:parse`, `test:qt3` and `test:xslt30` run them against a baseline of passing tests, so CI fails on a regression. 21,787 XPath 3.1 and 7,352 XSLT 3.0/2.0 test cases apply to a basic processor without schema awareness or streaming.

### Internal

- The release workflow's `release-binaries` job failed with `Cannot find package 'esbuild'`: `scripts/binaries/build.mjs checksums` loaded the bundler although that job installs no dependencies. esbuild is now loaded only when a binary is built. The v1.2.1 executables and `checksums.sha256` were attached by hand from the release run's artifacts, checked with `sha256sum --check` and `scripts/install.sh`.
- The Site workflow creates the Cloudflare Pages project `xslt-processor` on its first deployment (`preCommands` of `cloudflare/wrangler-action`), in the account the secrets point at; the first deploy failed with "The Pages project does not exist".

## [1.2.1] - 2026-09-30

Same library as 1.2.0, which was released on GitHub without its macOS and
Windows executables and was never published to npm. Upgrade from 1.1.x
straight to 1.2.1; everything listed under 1.2.0 applies.

### Fixed

- **Standalone executables for macOS and Windows** were missing from the 1.2.0 release: the tests of the binary build scripts failed on those runners, so the release workflow skipped every upload. On macOS the tests compared against the unresolved temporary directory (`/var/...`) while the scripts return real paths (`/private/var/...`); on Windows the test archive was built with GNU tar from Git Bash, which reads `C:\...` as a remote host, instead of the system tar the scripts use.

### Internal

- CI runs the binary build script tests on macOS and Windows for every pull request (`binary scripts` job), so a platform-only failure shows up before a release.

## [1.2.0] - 2026-09-30

### Changed

- **libxslt parity** (task 0021): the libxslt 1.1.45 conformance corpus passes completely (299 of 299 counted cases; 32 cases are skipped as DTD-dependent, implementation-defined or extension-only).
- `importStylesheet()` rejects duplicate named templates or global variables at the same import precedence, text between top-level elements, invalid or undeclared names of templates and attribute sets, and an attribute set that uses itself. An undeclared prefix in an XPath name test is an error instead of matching names in no namespace.
- `xsl:namespace-alias` keeps the literal prefix and supports `#default` without a default namespace; named templates, attribute sets and decimal formats are compared by expanded name, and attribute sets with the same name are merged across import precedence; `xsl:strip-space`/`xsl:preserve-space` resolve namespaces.
- HTML output writes namespace declarations and derives the doctype from `version` (`version="5"` gives `<!DOCTYPE html>`); XHTML 1.0 doctypes get libxml2's Content-Type meta and `xmlns`; generated prefixes are `ns_1`, `ns_2`, ... like libxslt.
- **Browser parity**: `transformToFragment` into an HTML document creates XHTML elements for xml output; `transformToDocument` returns an HTML document for html output and Blink's text page (XHTML doctype, `head`/`title`, `pre`) for text output. `engine.outputSettings.indent` defaults to `undefined`; `engine.stripSpace`/`preserveSpace` hold expanded names.
- **Unprefixed name tests are namespace-strict** (task 0003): `item`, `@a` and names in patterns match only nodes in no namespace (XPath 1.0 section 2.3), like Chrome/libxslt. Elements of HTML documents are still matched by unprefixed, case-insensitive names. Migration: bind a prefix to the namespace, or use `local-name()`; the deprecated `new XSLTProcessor({ legacyNameTests: true })` (also on `XsltEngine`/`XPathEvaluator`) restores the old matching for now.
- **`transformToFragment(source, htmlDocument)`** with html output (declared or detected) returns real HTML elements parsed by the owner document, like Chrome: `<a>` is an `HTMLAnchorElement` and scripts run when inserted. The markup is parsed as body content, so `html`/`head`/`body` tags are dropped. XML output keeps the XML DOM nodes.
- **Extension elements** (`extension-element-prefixes`) are no longer copied to the result: their `xsl:fallback` children run; without a fallback nothing is output and a warning is shown. New `XsltEngine#registerExtensionElement(uri, localName, handler)`; `element-available()` reports registered elements.
- **HTML URI attributes** are %-escaped like libxml2: only `href`, `action`, `src` and `a/@name` on elements in no namespace; spaces, control characters, DEL and non-ASCII characters are escaped (`a b` becomes `a%20b`).
- `id()`/`key()` in patterns accept only string literals (XSLT 1.0 section 5.2); other arguments are an import error.
- `xsl:number` numbers negative values as 0 with a warning; alphabetic and Roman formats fall back to decimals below 1, and Roman above 5000 (libxslt).

### Fixed

- **Deeply nested result trees** no longer overflow the call stack when serialized (task 0024): `transformToString`, `transformToStream`, `serializeResult` and `serializeChunks` walk the result tree on an explicit stack of open elements, so trees nested 50,000 elements deep serialize with the xml, html, xhtml and text methods. Output is byte-identical, and serialization is 10 to 30% faster on large documents.
- **Document order** is computed once per transformation (`DocumentOrderIndex`) instead of calling `compareDocumentPosition` for every comparison, except where that method is native (browsers). With xmldom a union-heavy transformation dropped from about 150 s to 0.7 s.
- **Muenchian grouping was about 12% slower than in 1.1.3** under jsdom: sorting `key(...)/@v` walked the attribute list of every element (now only for two attributes of the same element), unprefixed name tests read the owner document's content type for every node (now only for HTML-specific outcomes), and `key()` read properties of the jsdom Document proxy on each call. In the benchmark Muenchian grouping is now 1.09 times faster than 1.1.3 (157 ms to 144 ms), and the other scenarios gained 2 to 6%.
- **Deep template recursion** (task 0005): recursive `xsl:call-template` and `xsl:apply-templates` stopped at about 1,000 to 1,400 levels with `Template recursion too deep`. Templates now run from an explicit work stack, so the JavaScript stack no longer grows with template depth: libxslt's limit of 3,000 nested templates fits in Node.js and every browser, and more with a higher limit.
- **`transformToDocument()` returned `null`** when the result had whitespace text around its root element (common with built-in templates), found by the browser tests; document-level whitespace is dropped and a DocumentType node is created from `doctype-public`/`doctype-system`.
- A carriage return in XML text is written as `&#13;`; adjacent text nodes in `cdata-section-elements` form one CDATA section; `xsl:copy-of` declares the namespaces in scope; `xml:id` via `xsl:attribute`; `element-available()` with the default namespace; `format-number()` patterns `.`, `#.` and `.#`; `html:div` and other operator names as QName local parts; `xsl:number` on namespace nodes.
- **`xsl:number` hung on huge values** (`format="I"` or `"a"` with `9007199254740992`), a denial of service found by the conformance suite; conversion now takes logarithmic time. Values from 1e21 print as full digits, NaN and Infinity as `NaN`/`Infinity`.
- `xsl:number` format tokens of any Unicode digit family (`٠١`, `１`, ...) use that family's digits; `count="@*" level="any"` counts the attribute itself.
- A global `xsl:param` with higher import precedence wins over an imported `xsl:variable` of the same name (XSLT 1.0 section 11.4).
- `self::*` and other non-attribute axes no longer match attribute or namespace nodes.
- Node-sets holding an element and its own attributes are sorted in document order under jsdom.
- The release workflow ran twice per release (on the tag push and on the published release), including `npm publish`; it now runs once, on the published release.
- The CLI entry point handles an unexpected rejection from `main()` instead of leaving the promise unhandled (SonarCloud S9383).

### Security

- Updated the development dependency `brace-expansion` to 5.0.12 (GHSA-q2hr-2g5m-vwhr, GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p).
- Build, conformance and browser-test scripts confine paths from command line arguments and HTTP requests to the repository (or the temporary directory) after canonicalizing them, and run `tar`/`codesign` from fixed system directories instead of looking them up in `PATH` (SonarCloud S8707, S2083, S4036).
- CI, release and Docker builds install dependencies with `npm ci --ignore-scripts`, so lifecycle scripts of dependencies never run during builds (SonarCloud S6505).
- The GitHub Pages workflow grants `pages: write` and `id-token: write` only to the deploy job instead of the whole workflow (SonarCloud S8233).

### Added

- **DOM implementations other than jsdom** (task 0007): @xmldom/xmldom 0.9+ is supported in Node.js (optional peer dependency). The XML declaration and top-level whitespace xmldom keeps are ignored by every axis and by `xsl:number`, results are built without `append`/`remove`/`createRange`, and xmldom's `appendChild(DocumentFragment)` and `Document.doctype` bugs are worked around. linkedom (no namespace support) and xmldom 0.8 are not supported.
- **CLI DOM choice**: the CLI uses jsdom, or @xmldom/xmldom when jsdom is not installed; `XSLT_DOM=jsdom|xmldom` picks one. With xmldom, start-up takes 72 ms instead of 457 ms and an issue-#9-sized transformation 1.9 s instead of 4.9 s. The standalone executables bundle both.
- `npm run test:dom` runs the test suites, the CLI tests and the conformance suite with jsdom and with xmldom (298/298; one case needs internal-DTD entities that xmldom does not expand); CI job `dom-matrix`.
- `maxTemplateDepth` option for `XSLTProcessor` and `XsltEngine`, default 3000 (`XSLT_MAX_TEMPLATE_DEPTH`, libxslt's `xsltMaxDepth`); deeper nesting throws `Template recursion too deep`, as libxslt reports a potential infinite recursion.
- **Asynchronous and streaming API** (task 0010): `XSLTProcessor#transformToStream(source, { signal, chunkSize })` returns a `ReadableStream<string>` serialized on demand; `transformAsync(source, { signal, stylesheet, stylesheetUri, fetchStylesheet, fetchDocument })` returns a `Promise<string>`; `importStylesheetAsync(style, uri, { loader, documentLoader, signal })` loads the `xsl:import`/`xsl:include` tree and literal `document()` URIs with `fetch` or a custom loader. Sources may be nodes, strings, bytes, `ReadableStream`s or async iterables. New exports `serializeChunks()`, `DEFAULT_CHUNK_SIZE`, `transformToChunks()` and `transformToStream()`, with TypeScript types. The CLI writes its output in chunks with backpressure (byte-identical, about 27% less peak memory on a 100 MB result).
- **Project website** (task 0015) with the documentation, the changelog and an XSLT playground, built with spagu/ssg and deployed to GitHub Pages (`make site`, `.github/workflows/site.yml`); it replaces the Jekyll workflow. Pull requests build and check the site without deploying it.
- **Standalone `xslt` executables** (task 0008) for linux-x64/arm64, darwin-x64/arm64 and windows-x64, attached to each GitHub release with `checksums.sha256`. They are built as Node.js Single Executable Applications with jsdom bundled (`scripts/binaries/`) and smoke-tested on each operating system in CI; `scripts/install.sh` installs them with checksum verification.
- **Browser tests** (task 0009): `npm run test:browser` runs the built bundles in Chromium, Firefox and WebKit with Playwright, in CI on pull requests; an informational differential test compares the output with the browser's native `XSLTProcessor`.
- **`namespace::` axis** (task 0004): namespace nodes for every binding in scope (including `xml`), with `name()`, string value, parent, `generate-id()`, union deduplication, and `xsl:copy`/`xsl:copy-of` adding the declaration.
- `XSLTProcessor`/`XsltEngine` options `enableDynamicEvaluate` and `clock` for EXSLT `dyn:evaluate()` and reproducible current-time functions.
- **EXSLT** (task 0002): the common, math, sets, strings, dates-and-times and dynamic functions libexslt provides, with libexslt's behaviour (new `src/xslt/exslt/`). `dyn:evaluate` is opt-in through `engine.enableDynamicEvaluate` because it evaluates XPath built from data.
- **Conformance suite**: `npm run test:conformance` runs libxslt 1.1.45's test corpus (MIT, downloaded and checksum-verified) against the library, reports pass rates per spec section and fails CI only on regressions against `tests/conformance/baseline.json`. Initial result: 249 of 300 counted cases pass (83%).

### Internal

- The input decoding core moved from `bin/lib/decode.js` to `src/io/decode.js`, shared by the CLI and the asynchronous API; the serializer writes into chunks, and the string result joins them (one implementation).
- **Engine split** (task 0022): `src/xslt/engine.js` (2,537 lines) is now a thin `XsltEngine` facade of 243 lines; its methods live in 17 modules under `src/xslt/engine/` by concern (stylesheet loading, top-level declarations, template rules and invocation, instruction dispatch, control flow, variables and parameters, text and number instructions, node construction and copying, transformation entry points, function support) and are installed on the prototype. No API or behaviour change and no measurable slowdown; `splitUnionPattern` and `findMatchingTemplate` were simplified to stay under SonarCloud's cognitive complexity limit.

- **Repository hygiene** (task 0018): `LICENSE` and `LICENSE.md` named different copyright holders; `LICENSE.md` is now the only licence file ("spagu (tradik) and the XSLT-Processor contributors"). `npm test` fails when line or function coverage of the library (test files excluded) drops below 100% or branch coverage below 96% (Node.js 22.8+), so the coverage badge is enforced; README.md shows the SonarCloud quality gate. Private vulnerability reporting is enabled on GitHub.
- npm publishing uses Trusted Publishing (OIDC) only; the `publish` job no longer reads an `NPM_TOKEN` secret, as npm is retiring publishing with 2FA-bypass tokens.
- The benchmark headline no longer throws on an empty result list (`reduce()` without an initial value, SonarCloud S6959).

### Documentation

- **Benchmarks** (task 0023): `docs/BENCHMARKS.md` compares 1.1.3 and 1.2.0 on 14 scenarios with charts and tables (`npm run bench`, `node scripts/benchmark/charts.mjs`). 1.2.0 is faster than 1.1.3 in every scenario: 1.39 times on geometric mean, up to 1.81 times on a 100 MB result, with up to 58% less peak memory. The CLI with `XSLT_DOM=xmldom` is 2.6 times faster than with jsdom; jsdom stays the default for compatibility (internal DTD entities).
- The website publishes images embedded with `<img>` in `docs/*.md` (copied to `/assets/`), so the benchmark charts render there too.
- README.md shortened from about 1,080 to 220 lines; the details moved to `docs/` (API, loaders, examples, CLI, conformance and known deviations, security limits, development, browser support, style guide) with an index in `docs/README.md`.
- `npm run docs:check` (scripts/check-links.mjs) verifies every relative link and heading anchor in the Markdown files; CI runs it.
- **Website moved to <https://xslt-processor.tradik.com/>** on Cloudflare Pages (`wrangler.toml`, `make site-deploy`); the Site workflow deploys with `cloudflare/wrangler-action` instead of GitHub Pages and needs the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets. The site is built for the domain root, so ssg's link check now runs on the production build too. `package.json` `homepage` points to the site. CSS and JS are served with `max-age=0, must-revalidate` (ssg's default one-year `immutable` needs content-hashed names, and ssg's fingerprinting breaks ES module imports: spagu/ssg#309). Old links to `spagu.github.io/XSLT-Processor/...` keep working: GitHub Pages now serves a redirect page (`site/redirect/index.html`, also as `404.html`) that sends every path to the same path on the new domain.
- The home page hero has a photo background (layered coastal rock and sea, WebP at 640/1024/1420 px with a JPEG fallback, preloaded per breakpoint) under a scrim of the page colour that keeps every hero text colour at WCAG 2.2 AA in light and dark mode.

## [1.1.3] - 2026-09-29

### Fixed

- **Empty `xsl:param` / `xsl:variable` was true in boolean tests** ([#11](https://github.com/spagu/XSLT-Processor/issues/11)) - a variable-binding element with neither `select` nor content became an empty result tree fragment, which converts to `true`. XSLT 1.0 section 11.2 gives it the empty string, so `<xsl:param name="p"/>` followed by `<xsl:if test="$p">` is now false. This applies to global and template params, variables and `xsl:with-param`; a variable whose content produces no nodes is still a (true) result tree fragment, and `setParameter()` still overrides the default.
- **Empty XHTML elements were written as `<script/>` or `<div/>`**, which breaks when XHTML is parsed as HTML. Empty elements in the XHTML namespace now follow the XHTML compatibility guidelines like libxml2 (Chrome) and Firefox: void elements as `<br />`, all others with an explicit end tag (`<script src="a.js"></script>`). Elements in other namespaces keep `<x/>`.

- **Output `encoding` was ignored**: characters the declared encoding cannot represent are now written as character references (`&#8364;`, or HTML entity names such as `&euro;` with `method="html"`; CDATA sections are split around them). The CLI writes the file and stdout as bytes in the declared encoding (UTF-16 with a BOM; unknown multi-byte encodings fall back to UTF-8 with a warning). Previously an `ISO-8859-1` declaration was followed by UTF-8 bytes.
- **`name()`, `local-name()`, `namespace-uri()`** returned `#document`, `#text` and `#comment` for unnamed nodes; they return `""` (XPath 4.1), and a processing instruction's name is its target.
- **`id()` with a node-set argument** used only the first node and could return duplicates; every node's value is split and the result is a set in document order.
- **`/` and `key()` inside `exsl:node-set()` trees** resolved against the source document instead of the fragment containing the context node.
- **`lang()`** now works from text and attribute nodes and honours only `xml:lang`, not a plain `lang` attribute.
- **`cdata-section-elements`** compares expanded names (a prefix bound to the same namespace matches; a bare name no longer matches the same local name in any namespace).
- **HTML output method** now follows libxslt/Chrome: a `Content-Type` meta is added to `head`, `&{` and `<` stay unescaped in attribute values, and non-ASCII characters in URI attributes (`href`, `src`, ...) are %-escaped as UTF-8.
- **Node-set functions** (`count()`, `sum()`, `name()`, `local-name()`, `namespace-uri()`) given a number, string or boolean now raise a type error instead of returning a made-up value.
- **CLI**: `--method` accepts only `xml`, `html`, `xhtml` or `text`; the root directory `/` (or a drive root) works as base directory.

- **Computed names are validated** (XML 1.0 5th ed. QNames): `xsl:element`/`xsl:attribute` names such as `1a`, `x{` or `a:b:c`, undeclared prefixes and `xmlns` attribute names are reported with `console.warn` and skipped, as libxslt does, instead of producing malformed output. `xsl:element name="p:e" namespace=""` creates `<e/>` in no namespace.
- **`xsl:fallback`** is instantiated for unknown XSLT instructions (XSLT 15), and forwards-compatible mode (`version` other than 1.0) ignores unknown top-level elements.
- **`xsl:number` default count** compares expanded names and processing-instruction targets.
- **`xsl:output cdata-section-elements`** names are expanded with the namespaces in scope on `xsl:output`, including the default namespace for unprefixed names (XSLT 16.1); several `xsl:output` lists are united and undeclared prefixes are reported.
- **`isNativeXSLTSupported()`** no longer reports this polyfill as native after `installGlobal()`.
- **Loaders with non-jsdom DOMs** (e.g. xmldom): XML strings returned by loaders are parsed with the new `domParser` engine option, the global `DOMParser` or the stylesheet's window, and parse errors are detected without `querySelector`.
- **Warnings** for duplicate variable bindings (XSLT 11.4/11.5) and undeclared `exclude-result-prefixes` / `extension-element-prefixes`; behaviour is unchanged (the later binding wins).
- The broken `npm run test:browser` script (it pointed to a file that does not exist) was removed; `npm test` now expands `src/**/*.test.js` itself, so test files in nested directories are no longer skipped.

### Performance

- `axis::x[n]` steps (the common `following-sibling::x[1]` / `preceding-sibling::x[1]` idiom) stop walking the axis after the n-th match: 8,000 siblings in a loop dropped from 4.7 s to 0.09 s.

- `xsl:number` is linear per transformation: 8,000 nodes with `level="any" count="i[@k='1']"` dropped from 105 s to 0.09 s, `level="single"` from 5.5 s to 0.1 s.
- `key()`/`id()` patterns cache their anchor nodes per document.

### Changed

- `count(5)`, `sum('x')` and similar calls now throw a type error; `name(/)` returns `""`; `lang()` ignores a plain `lang` attribute; HTML output gains a `Content-Type` meta; the CLI's `runTransformation()` helper returns `{ output, encoding }`.

- **Invalid patterns** in `xsl:template match`, `xsl:key match` and `xsl:number count`/`from` now make `importStylesheet()` throw an error naming the pattern (XSLT 5.2), as Chrome's native processor rejects such stylesheets; previously the template silently never matched. A failed import leaves the processor's previous stylesheet in place.
- `engine.outputSettings.cdataSectionElements` holds `{ namespaceUri, localName }` objects instead of strings.

### Added

- `XsltEngine` option `domParser`; `XsltEngine.setStylesheetLoader()`/`setDocumentLoader()` return the engine for chaining; `XPathLimits` export.
- Complete TypeScript declarations in `scripts/xslt-processor.d.ts` (`DocumentLoader`, `XSLTProcessor.setDocumentLoader`, `XPathEvaluator` options, `XPathContext` `hostContext`, ...); a test fails when a runtime export is missing from the declarations.

### Documentation

- README: corrected the Custom Security Limits example (`parseXPath` instead of the non-exported `parse`) and the Node.js loader example (jsdom with a global `DOMParser`; the xmldom version failed).
- README: new table of contents and "Module exports", "TypeScript" and "Known Deviations" sections.
- README: conformance tables corrected (`namespace::` axis not supported, `xsl:fallback` and extensions partial, `xsl:number` ignores `lang`/`letter-value`, the DOM is consumed rather than implemented); invented per-spec test counts replaced by real figures.
- README: browser minimums corrected for the ES2022 bundle (Chrome/Edge 93, Opera 79, Samsung Internet 17); the `XsltProcessorLib` CDN global and auto-install behaviour documented; development setup, Docker commands and publishing notes fixed; style-guide success and warning colours now meet WCAG 2.2 AA contrast.
- SECURITY.md and CONTRIBUTORS.md rewritten for this project (they described a different project); security reports go through GitHub private vulnerability reporting.

## [1.1.2] - 2026-09-24

### Fixed

- **`(a) or (b)` failed with `Unexpected token FUNCTION`** ([#9](https://github.com/spagu/XSLT-Processor/issues/9)) - the tokenizer classified `or`, `and`, `div` and `mod` followed by `(` as function calls before applying the XPath 1.0 operator disambiguation rule (section 3.7). The rules now run in the order the specification lists them.
- **`xsl:sort` ordering** - text keys were upper-cased and compared with `localeCompare`, so `§112` sorted before `100-00` and `case-order` folded the whole string. Text now compares by Unicode code point like libxslt (the engine of Chrome's native `XSLTProcessor`); `lang` or `case-order` switch to an `Intl.Collator`, where `case-order` only breaks ties.
- **`xsl:sort data-type="number"`** - non-numeric keys were treated as 0 and `parseFloat` accepted `12abc`. Keys now use XPath `number()` and NaN sorts before every number, as section 10 requires.
- **`xsl:sort` attribute value templates** - `order`, `data-type`, `case-order` and `lang` were read literally, so `order="{$sortOrder}"` never took effect.
- **`match="/"` also matched the document element**, so the classic catalog stylesheet (`/` template wrapping `apply-templates`, plus `match="catalog"`) rendered its wrapper twice. `/` now matches only the root node (XSLT 5.2).
- **Multi-step patterns never matched**: `c/d`, `*/d`, `r//d`, `/r/c`, `c/d[2]`, `e/@a`, `id('x')/d`, `key('k','v')//d`. Patterns are now compiled once and matched right to left (new `src/xslt/patterns.js`, `src/xslt/patternCompiler.js`).
- **Template conflicts**: with equal priority and import precedence the last template now wins, like libxslt (XSLT 5.5 recovery).
- **Diamond imports** (two imported stylesheets importing the same third one) were rejected as circular; only real cycles are errors now. `xsl:call-template` now honours import precedence.
- **Default output method**: a result whose root element is `<html>` is serialized as HTML when the stylesheet has no `xsl:output method` (XSLT 16).
- **Simplified stylesheets** (`<html xsl:version="1.0">`) dropped their literal root element.
- **Keys**: several `xsl:key` elements with the same name now all feed the index, `key()` with several values returns document order without duplicates, and the index is rebuilt for every transformation instead of going stale after DOM changes.
- **`!=` on node-sets** is existential (`@n != 1` is true when some `@n` differs), and a node-set compared with a boolean uses `boolean()` (XPath 3.4).
- **XML whitespace** is only space, tab, CR and LF: `normalize-space()` and `number()` no longer treat a non-breaking space as whitespace.
- **`number()`** follows the XPath Number grammar: `1e3`, `0x10`, `+5` and `Infinity` are NaN; `5.` and `.5` are numbers.
- **`string()` of numbers** never uses exponent notation (`1e21` gives `1000000000000000000000`).
- **Prefixed function calls** such as `exsl:node-set($rtf)` failed to parse. EXSLT `exsl:node-set()` and `msxsl:node-set()` are now available.
- **`xml:` prefix** is predeclared, so `@xml:lang` works without a declaration.
- **`@*`** no longer includes `xmlns` namespace declarations.
- **Adjacent text and CDATA** form one text node in the XPath data model (`<r>a<![CDATA[b]]>c</r>`: one `text()` with value `abc`).
- **`string-length()`, `substring()`, `translate()`** count characters, not UTF-16 code units.
- **Template parameters**: a template's `xsl:param` default was overridden by any same-named parameter in scope (the caller's own params, global params, or undeclared `xsl:with-param`s). A param now takes a same-named `with-param` from its direct caller, otherwise its own default (XSLT 11.6).
- **Variable scoping** was dynamic: a called template saw its caller's local variables, and variables declared inside `xsl:if`, `xsl:choose` or `xsl:for-each` leaked out. Scoping is now lexical (XSLT 11.5).
- **Global variables and params** may reference ones declared later (XSLT 11.4); circular definitions report a clear error.
- **`xsl:copy-of select="/"`** copied nothing, and copying attribute nodes produced an empty text node instead of the attribute. Copied elements and attributes keep their namespaces.
- **Result namespaces**: namespace prefixes declared on `xsl:template` or literal result elements were ignored in XPath expressions; `xsl:element` ignored the default namespace in scope (`<p xmlns=""/>` inside XHTML); `xsl:attribute name="xl:href"` and `namespace=` lost the namespace; literal result elements did not carry their in-scope namespace declarations.
- **`&#160;` in stylesheets** was stripped as whitespace (`<td>&#160;</td>` became `<td/>`).
- **Attribute value templates** containing `{` or `}` inside a string literal (`{concat('{', 'x')}`) were split incorrectly.
- **`xsl:number`**: `grouping-separator` and `grouping-size` were ignored, and `format` was not an attribute value template.
- **`transformToDocument()` with `method="text"`** returned `null`; it now returns `<html><head/><body><pre>…</pre></body></html>` like Chrome.
- **`xsl:attribute` after child nodes** is ignored with a warning, as libxslt does, instead of being added.
- **Serialization**: comments containing `--` and processing instructions containing `?>` are made well-formed instead of producing broken XML or throwing.
- **Deep recursion**: a recursive named template overflowed the stack after about 700 levels; it now reaches about 1,200 levels (frames per level cut from 11 to 5) and reports `Template recursion too deep` instead of leaking a `RangeError`.
- **Long XPath expressions** such as a 120-term sum failed with `Maximum recursion depth exceeded (100)` inside stylesheets; transformations now allow 1000 levels (`XSLT_MAX_EXPRESSION_DEPTH`).
- **Reverse axes in predicates** - `preceding-sibling::*[1]` and `preceding::*[1]` selected the farthest node instead of the nearest one. Reverse axes now use proximity positions (XPath 1.0 section 2.4), while node-sets are still returned in document order.
- **Axes from attribute nodes** - `parent::`, `ancestor::`, `following::` and `preceding::` returned nothing for an attribute context node.
- **Transformations of documents with more than 10,000 matching nodes returned `null`** (`Result set exceeds maximum size`). The standalone XPath API keeps its 10,000 guard for untrusted expressions; `XsltEngine` now allows 5,000,000 nodes per step (`XSLT_MAX_RESULT_SIZE`, configurable with the `maxResultSize` engine option).
- **The `xslt` command crashed for every npm user** with `ERR_MODULE_NOT_FOUND: jsdom`: the CLI imported `jsdom`, which was only a devDependency. `jsdom` is now an optional peer dependency, loaded on demand; when it is missing the CLI prints how to install it. The library itself keeps zero runtime dependencies.
- The CLI used the private `processor._engine` field instead of the public `engine` getter.
- **CLI `xsl:include`, `xsl:import` and `document()`** did not work: no loaders and no base URI were set. They now resolve relative to the referencing stylesheet, confined to the base directory; `http:`/`https:` URIs are refused, and a `document()` that cannot be loaded yields an empty node-set with a one-line warning.
- **CLI input decoding** always assumed UTF-8, so an ISO-8859-1 document came out as `caf�`. Files are now decoded per XML 1.0 Appendix F: byte order mark, then the XML declaration's `encoding`, else UTF-8 (new `bin/lib/decode.js`).

### Performance

- Trimming XML whitespace in `normalize-space()` and `number()` used a regular expression that backtracks quadratically on long whitespace runs; it is now a linear scan (400,000 spaces: 4 ms).
- Template matching is linear: `apply-templates` over 8,000 children with `match="item[@id]"` dropped from 90 s to 0.1 s, Muenchian grouping over 8,000 items from 8.5 s to 0.3 s, key lookups from 7 s to 0.2 s.
- The transformation from issue #9 (3.4 MB of HTML output) dropped from 28 s to 8 s. Axes walk `firstChild`/`nextSibling` instead of indexing jsdom `NodeList`s (each index access crosses a Proxy), step results are merged without quadratic `concat`/`unshift`, sort keys are computed once per node instead of once per comparison, and name tests only read `namespaceURI` and the document content type when the result depends on them.

### Added

- `src/xpath/axes.js` (axis traversal) and `src/xslt/sort.js` (xsl:sort), each with a full test suite, plus `src/regressions.test.js` for reported issues.
- `XSLT_MAX_RESULT_SIZE` and `XSLT_MAX_EXPRESSION_DEPTH` exports and the `maxResultSize` / `maxRecursionDepth` / `documentLoader` engine options in the TypeScript declarations.
- New modules: `src/xpath/strings.js`, `src/xslt/{patterns,patternCompiler,variables,stylesheetNamespaces,resultNamespaces,copying,avt}.js`, `bin/lib/{decode,loaders,output}.js`.

### Changed

- CLI stdout no longer gets an extra trailing newline when piped or redirected, so it is byte-identical to `-o`; a newline is only added for an interactive terminal.
- Stylesheets without `xsl:output method` whose result root is `<html>` are now serialized as HTML (no XML declaration, `<br>`); `engine.outputSettings.method` is `null` unless declared.
- Behaviour that relied on the fixed bugs changes accordingly: `/` no longer matches the document element, equal-priority templates pick the last one, `number('1e3')` is NaN, `@*` skips `xmlns` declarations.
- Templates no longer see their caller's local variables, and variables declared inside `xsl:if`/`xsl:choose`/`xsl:for-each` are not visible after them; stylesheets that relied on this now fail with `Undefined variable`, as they do in libxslt.
- Namespace declarations in scope in the stylesheet now appear on result elements (list them in `exclude-result-prefixes` to suppress them), matching libxslt.
- `XsltContext` gained `globals` and `xpathVariables`; the internal `processElement`/`processXsltElement` methods were replaced by an instruction dispatch table.
- `engine.keys[name]` is now an array of `{ match, use }` definitions.
- `xsl:sort` without `lang`/`case-order` orders `B` before `a` (code point order), matching Chrome's native `XSLTProcessor`; previously the order was case-insensitive. Add `lang="en"` to get locale collation.

### Dependencies

- `eslint` 10.10.0 -> 10.11.0, `prettier` 3.9.6 -> 3.9.9, `jsdom` 29.1.1 -> 30.1.1 (dev; jsdom is also an optional peer dependency `>=25.0.0` for the CLI).
- GitHub Actions: `docker/setup-buildx-action` 4.4.1; the Pages workflow moved from `checkout@v4`, `configure-pages@v5`, `upload-pages-artifact@v3`, `deploy-pages@v4` to the current releases, all pinned to commit SHAs, with `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24`.

## [1.1.1] - 2026-09-10

### Fixed

- **npm packaging** - the `bin` entry used a `./` prefix, which npm 11 rejects ("script name bin/xslt.js was invalid and removed"), so the published package would have had no `xslt` executable. The entry is now `bin/xslt.js`.
- **npm packaging** - test files (`src/**/*.test.js`) are excluded from the tarball via negated `files` patterns (68 -> 48 files).

- **Release workflow** - the publish step now passes the `NPM_TOKEN` secret as `NODE_AUTH_TOKEN` when it is configured, falling back to Trusted Publishing (OIDC) otherwise. The README documents that the token must be a Granular Access Token or a classic Automation token; a classic Publish token fails in CI with `EOTP`.

Version 1.1.0 was tagged on GitHub but never reached npm (the publish job ran before npm Trusted Publishing was configured); 1.1.1 is the release to install.

## [1.1.0] - 2026-09-10

Minor release: new public API (`setStylesheetLoader`, `setDocumentLoader`, `transformToString`, `engine`), the `xsl:output` serializer and the XSLT 1.0 conformance fixes below. Versions 1.0.4-1.0.8 were tagged but never published to npm, so this is the first npm release after 1.0.3.

### Added

- **`XSLTProcessor.setStylesheetLoader(loader)`** - public API for configuring the loader used to resolve `xsl:import` and `xsl:include`. It can be called before `importStylesheet()` (required, since the engine is created during import) or after it (the live engine is updated). Passing anything other than a function or `null` throws a `TypeError`. Returns the processor for chaining.
- **`XSLTProcessor.engine`** - read-only getter exposing the underlying `XsltEngine` for advanced usage. Returns `null` until a stylesheet has been imported.
- **`importStylesheet(style, stylesheetUri)`** - the optional second argument is now forwarded to the engine and used as the base URI when resolving relative `xsl:import`/`xsl:include` hrefs.
- TypeScript declarations for the new API, including an exported `StylesheetLoader` type (synchronous: `(href, baseUri?) => Document | string`).
- **`dist/xslt-processor.d.cts`** - CommonJS-flavoured declarations, wired through nested `types` conditions in `package.json` `exports`, so `require()` consumers under TypeScript `node16`/`nodenext` resolution no longer get the ESM declarations for the CommonJS bundle ("Masquerading as ESM" reported by `@arethetypeswrong/cli`). Verified with TypeScript 7.0.2 in `strict` mode under `nodenext` and `bundler` resolution.
- **Release workflow** - `publish` job using npm Trusted Publishing (OIDC) with provenance; runs on `v*` tags after tests and build, and refuses to publish when the tag does not match `package.json`. Requires a one-time Trusted Publisher configuration on npmjs.com (documented in README).
- **XSLT-defined XPath functions** - `document()`, `key()`, `format-number()`, `current()`, `generate-id()`, `system-property()`, `function-available()`, `element-available()` and `unparsed-entity-uri()`. Calling any of them previously raised `Unknown function: X`, which made `transformToFragment()`/`transformToDocument()` return `null`.
- **`XSLTProcessor.setDocumentLoader(loader)`** (and `XsltEngine.setDocumentLoader(loader)`, plus a `documentLoader` engine option) - synchronous loader for the XSLT `document()` function, returning a `Document`, an XML string or `null`. Same validation and chaining contract as `setStylesheetLoader()`. Missing loader or a `null` result yields an empty node-set instead of failing the transformation; `document('')` returns the stylesheet, node-set arguments are unioned, fragment identifiers are ignored and relative URIs resolve against the stylesheet URI.
- **`XPathEvaluator.registerFunctions(map)`** - extension hook used to register the XSLT function library, keeping `src/xpath` a pure XPath 1.0 implementation. `XPathContext` gained an optional `hostContext` that is carried through predicate evaluation so host functions such as `current()` can reach the XSLT context.
- **`xsl:apply-imports`** - previously reported as `Unknown XSLT element`. Applies only templates of lower import precedence in the same mode, falling back to the built-in rules.
- **`xsl:strip-space` / `xsl:preserve-space`** - parsed since 1.0.0 but never applied. Whitespace-only text nodes are now removed from a copy of the source tree (the caller's document is never modified), honouring "most specific name test wins", `xsl:preserve-space` winning ties, and `xml:space="preserve"` on ancestors.
- New focused modules with full test suites: `src/xslt/functions.js`, `keys.js`, `formatNumber.js`, `number.js`, `numberFormat.js`, `whitespace.js`, `literalResult.js`, `resultTree.js`, `elements.js` and `uri.js`.
- CommonJS consumer smoke test (`tests/cjs-smoke.cjs`) exercising the built bundle through `require()` with jsdom, plus tests for the package entry point.

- **Output serializer (`xsl:output`, XSLT 1.0 section 16)** - new `src/xslt/serializer.js` exporting `serializeResult(node, outputSettings)` plus the focused modules in `src/xslt/serializer/` (`baseWriter`, `xmlSerializer`, `htmlSerializer`, `textSerializer`, `escape`, `indent`, `namespaces`, `settings`, `rawText`, `constants`).
  - `method="xml"` - XML declaration honoring `encoding`, `version` and `standalone`, `omit-xml-declaration`, `doctype-public`/`doctype-system`, minimal text and attribute escaping, `<x/>` for empty elements, namespace declarations emitted where first used and never twice, comments and processing instructions.
  - `method="html"` - no XML declaration, HTML doctype, void elements written as `<br>`, minimized boolean attributes, unescaped `script`/`style` content, `>`-terminated processing instructions, original element and attribute name case, no namespace declarations.
  - `method="xhtml"` - XML rules with void elements written as `<br />`.
  - `method="text"` - concatenation of all descendant text nodes, unescaped.
  - Automatic default method detection: `html` when the result document element is `html` in no namespace, `xml` otherwise.
  - `indent="yes"` - newline plus two-space indentation for element-only content; mixed content, `cdata-section-elements` and the HTML `pre`/`script`/`style`/`textarea` elements are left untouched.
  - `cdata-section-elements` - text children wrapped in `<![CDATA[...]]>`, split around any `]]>` terminator.
  - `disable-output-escaping="yes"` on `xsl:text` and `xsl:value-of` is now honored; text nodes can also be marked explicitly with the exported `markRawText()` helper.
- **`XSLTProcessor.transformToString(source)`** and **`XsltEngine.transformToString(sourceNode)`** - non-W3C convenience methods returning the serialized result. `transformToFragment()` and `transformToDocument()` are unchanged.
- **Public exports** - `serializeResult`, `markRawText`, `isRawText` and `resolveOutputSettings` are exported from the package entry point, and `transformToString`/`OutputSettings` are declared in the generated TypeScript declarations.
- **CLI** - `bin/xslt.js` now serializes through `transformToString()` instead of re-indenting with a regular expression, and gained `--indent`, `--method <m>` and `--no-declaration` flags that override the stylesheet `xsl:output` settings. Helpers were extracted to `bin/lib/options.js` and `bin/lib/transform.js`.
- **Tests** - `src/xslt/serializer.test.js`, `src/XSLTProcessor.serialization.test.js` and `src/cli.test.js` (119 new tests, 560 in total), including the `<xsl:output method="xml" indent="yes"/>` regression from DesignLiquido/xslt-processor#219.

### Fixed

- **`TypeError: Cannot read properties of undefined (reading 'setStylesheetLoader')`** ([#6](https://github.com/spagu/XSLT-Processor/issues/6)) - the README documented `processor.engine.setStylesheetLoader(...)`, but `processor.engine` was undefined and the engine did not exist before `importStylesheet()`. The documented workflow now works through `processor.setStylesheetLoader(...)`.
- **README** - rewrote the "Using xsl:import and xsl:include" section: the previous example used `await` inside a non-async callback and contained two unreachable "options". It now shows a correct synchronous loader, a browser pre-fetch pattern, and a Node.js filesystem example using `path.resolve(path.dirname(baseUri), href)`.
- **`xsl:copy` lost attributes** - the identity transform turned `<i k="a">1</i>` into `<i>a1</i>`. Attribute nodes were never matched by patterns such as `@*|node()` because attributes have no `parentNode`; patterns are now evaluated from the `ownerElement`, so `<xsl:copy>` on an attribute copies the attribute instead of falling back to the built-in text rule. The identity transform now round-trips elements, attributes, text, comments and processing instructions exactly.
- **CDATA sections were invisible** - the string-value of an element containing a CDATA section was empty. CDATA nodes now count as text everywhere: string-value, the `text()` node test, `xsl:value-of`, `xsl:copy-of` and the built-in text template.
- **`xsl:number level="any"`** always produced the same number (`I, I` instead of `I, II`). Counting was rewritten for `single`, `multiple` and `any`, including `count`, `from` and the `1`, `01`, `a`, `A`, `i`, `I` format tokens with prefixes, separators and suffixes.
- **`xsl:namespace-alias` produced wrong output** (`<ax:stylesheet xmlns:ax="xsl"/>`). Aliases are now resolved against the namespace declarations in scope, so literal result elements and their attributes are emitted in the result namespace with the result prefix (or the default namespace for `result-prefix="#default"`), which makes stylesheet-generating stylesheets work.
- **`xsl:use-attribute-sets` on literal result elements** was ignored. It now applies the same attribute sets as on `xsl:element`/`xsl:copy` (literal attributes still win), and `xsl:*` attributes (`xsl:version`, `xsl:exclude-result-prefixes`, `xsl:extension-element-prefixes`, `xsl:use-attribute-sets`) never leak into the result.
- **`transformToFragment(xmlDoc, htmlDocument)` lower-cased names and injected the XHTML namespace** (`<bar xmlns="http://www.w3.org/1999/xhtml">` for `<BAR>`). The result tree is now built in a neutral XML document and imported into the output document at the end, preserving names, namespaces and `disable-output-escaping` markers while keeping the W3C behaviour that the fragment is owned by the output document.
- **XPath function lookup** no longer resolves inherited `Object.prototype` members, so expressions such as `constructor()` report `Unknown function` instead of invoking an object built-in.
- **`setParameter()` broke every transformation** - the processor stored `{ value }` in `globalParameters`, but the engine only understood `{ select }` / `{ node }` definitions and called `processChildren(undefined)`, throwing `Cannot read properties of undefined (reading 'childNodes')` (so `transformTo*` returned `null`). A value set *before* `importStylesheet()` was silently overwritten by the `xsl:param` declaration. External values are now merged into the declaration and always win over the declared default. This also fixes the CLI `-p name=value` flag.
- **Union match patterns had the wrong default priority** - `match="@*|node()"` was treated as one "complex" pattern with priority 0.5, so the identity template beat every `match="name"` template (priority 0). Per XSLT 1.0 section 5.5 a union pattern is now registered as one template rule per alternative, each with its own default priority; `calculatePriority()` moved to `src/xslt/templatePriority.js` and also recognises `@name`, `@*`, `prefix:name`, `@prefix:*`, `child::`/`attribute::` axes and `processing-instruction('literal')`.
- **`transformToDocument()`/`transformToString()` failed in Node.js without a global `document`** (`Document creation not available in this environment`). The result document is now created from the DOM implementation of the source document when no global `document` exists, so jsdom/xmldom users no longer need to install a global.
- **`xsl:output` ignored `version` and `standalone`** - both attributes are now parsed into `outputSettings` (`version` defaults to `1.0`, `standalone` to `null`).

### Changed

- `reset()` keeps the configured stylesheet loader (it is processor configuration, not stylesheet state); pass `null` to `setStylesheetLoader()` to remove it. Documented in JSDoc and the README API table.
- Updated `VERSION` in `src/index.js` to `1.1.0`.
- Fixed the package name in the generated declaration header (`@tradik/xslt-processor`).
- `xsl:include`/`xsl:import` failures are rethrown with `{ cause }` so the original loader/parser error and stack are preserved (ESLint 10 `preserve-caught-error`).
- GitHub Actions bumped to `actions/checkout@v7`, `actions/setup-node@v7`, `actions/upload-artifact@v7`, `docker/setup-buildx-action@v4`; `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24` enabled.
- README "Publishing to npm" section rewritten to match the actual workflow (it previously claimed an `NPM_TOKEN`-based auto-publish that did not exist).
- `XsltEngine.namespaceAliases` is now a `NamespaceAliasMap` keyed by namespace URI instead of a plain prefix-to-prefix object (internal API; the previous shape never produced correct output).
- `XsltEngine.countNumber()` was replaced by `countXsltNumber()` in `src/xslt/number.js`; `XsltEngine.formatNumber()` and `XsltEngine.toRoman()` are kept as thin delegating wrappers.
- `XsltEngine.resolveUri()` delegates to `src/xslt/uri.js`, which also recognises URIs with any scheme (not just `http:`/`https:`) as absolute.
- `system-property('xsl:version')` returns the string `"1"` (previously the number `1`); XPath converts it for arithmetic and comparisons, so output is unchanged.
- Build targets raised from ES2020/Node 18 to ES2022/Node 20 (the code now uses `Object.hasOwn` and `Array.prototype.at`; browser bundle needs Chrome 92+, Firefox 92+, Safari 15.4+).
- `removeParameter()` and `clearParameters()` now restore the `xsl:param` default of the stylesheet instead of deleting the declaration (which made `$name` an undefined variable). New engine helpers `setParameterValue()`, `clearParameterValue()` and `clearParameterValues()` back this.

- `-f, --format` on the CLI is now an alias of `--indent` and drives the real serializer instead of the previous naive re-indentation.

### Security

- **CLI path validation** - input and output paths are resolved, canonicalized (`realpathSync`, so symbolic links cannot escape), confined to a trusted base directory (the working directory, or `XSLT_BASE_DIR`) and validated (regular file / existing parent directory, no NUL bytes) before any filesystem access (SonarCloud S8707). Paths outside the base directory are rejected with a hint.
- **Workflows** - every GitHub Action is pinned to a full commit SHA; the publish job installs with `npm ci --ignore-scripts`.
- **Docker** - the production image runs as the unprivileged `node` user.
- **js-yaml** (transitive via `eslint`) - GHSA-5p4m-2wfm-xmqj, vulnerable `>= 4.0.0, < 4.3.1`. Resolved by upgrading `eslint` to 10.x, which no longer pulls `@eslint/eslintrc`/`js-yaml` at all; `npm audit` reports 0 vulnerabilities.
- **brace-expansion** - GHSA-mh99-v99m-4gvg / GHSA-rgw5-rvv9-x895 (DoS), resolved via `npm audit fix` (now 5.0.9).

### Dependencies

- `eslint` `^9.0.0` -> `^10.10.0` (flat config unchanged; `@eslint/js` is now an explicit devDependency because ESLint 10 stopped bundling it).
- `jsdom` `^25.0.0` -> `^29.1.1`, `esbuild` `^0.28.0` -> `^0.28.2`, `prettier` `^3.4.0` -> `^3.9.6`.
- **Supported Node.js**: `engines.node` raised from `>=18.0.0` to `>=20.19.0` (Node.js 18 and 20 are end-of-life; jsdom 29 needs 20.19+). CI matrix is now Node.js 22, 24 and 26; Docker images use `node:26-alpine`.

## [1.0.8] - 2026-07-15

### Changed

- **Dependencies**: Bumped `esbuild` to `^0.28.0` (resolves security vulnerability CVE-2024-52317 / GHSA-67mh-4wv8-2f99 on esbuild < 0.25.0).
- Updated `VERSION` in `src/index.js` to `1.0.5`.

## [1.0.4] - 2026-07-15

### Fixed

- **Vite/Angular module resolution** - Changed `browser` targets in `package.json` to point to the ESM build (`dist/xslt-processor.js`) instead of the IIFE build (`dist/xslt-processor.browser.js`). This resolves a `SyntaxError: The requested module ... does not provide an export named 'default'` issue under bundlers like Vite (e.g. in Angular 19+).

### Changed

- Updated `VERSION` in `src/index.js` to `1.0.4`.
- Updated devDependencies (`eslint`, `prettier`, `esbuild`, `jsdom`) and fully synchronized `package-lock.json` with `package.json` specifications.

## [1.0.3] - 2026-01-27

### Changed

- **License**: Corrected license to BSD-3-Clause (was incorrectly marked as MIT in documentation)
- **Node.js compatibility**: Primary Node.js 25, with backward compatibility to Node.js 18+
  - Library runtime works with Node.js 14+
  - Tests require Node.js 18+ (native test runner)
  - CI now tests on Node.js 25, 22, 20, 18
- Dockerfile uses Node.js 25 as primary
- Updated GitHub Actions workflows for multi-version testing

### Fixed

- Fixed license badge in README (BSD-3-Clause, not MIT)
- Fixed license reference link in README

## [1.0.2] - 2026-01-27

### Fixed

- **XPath context bug** - Fixed initial context node in XSLT transformation
  - Previously used `documentElement` as initial context, breaking paths like `RootElement/child`
  - Now correctly uses document node as initial context for `/` template matching
  - XPath expressions like `Schema_Resume_v1.1.0/basics/name` now work correctly
  - This fix ensures XSLT templates that match `/` and use relative paths work as expected

## [1.0.1] - 2026-01-27

### Added

- CDN usage documentation in README (jsDelivr, unpkg)
- Complete browser integration examples with CDN

### Changed

- Disabled automatic npm publishing in GitHub Actions (requires manual publish with OTP)

## [1.0.0] - 2026-01-27

### Changed

- **BREAKING**: Package renamed from `xslt-processor` to `@tradik/xslt-processor`
- Repository moved to https://github.com/spagu/XSLT-Processor
- Version reset to 1.0.0 for the new scoped package

### Added

- GitHub Actions release workflow for npm publishing
  - Automated tests, linting, and format checks
  - Security audit with npm audit (high severity threshold)
  - Provenance-enabled npm publishing for supply chain security
  - Build artifact uploads
  - Triggers on GitHub releases and version tags (v*)
- Full support for `xsl:import` and `xsl:include` elements
  - Stylesheet loader API for loading external stylesheets
  - Proper import precedence handling (imported templates have lower precedence)
  - Include merges templates at same precedence level
  - Circular reference detection
  - Relative URI resolution
  - Support for both Document and XML string returns from loader
  - Nested imports/includes support
- 100% test line coverage for all source files
- 473 comprehensive tests

### Features (from previous development)

- Complete XPath 1.0 implementation
- Complete XSLT 1.0 implementation
- XSLTProcessor class with native-compatible API
- CLI tool (`xslt` command) for transforming XML
- Multiple bundle formats (ESM, CommonJS, Browser IIFE)
- TypeScript declarations
- Security hardening with configurable limits
- Docker support with Node 25+

---

## Previous Development History (as `xslt-processor`)

## [1.0.6] - 2026-01-27

### Added

- GitHub Actions CI/CD workflow for automated testing
  - Node.js test matrix
  - Lint and format checks
  - Docker-based testing
  - Test coverage reporting
- XSLT Engine comprehensive test suite (82 new tests):
  - XsltContext constructor, clone, getVariable, setVariable tests
  - XsltEngine constructor, importStylesheet tests
  - Template priority calculation tests
  - Transform and transformToDocument tests
  - xsl:apply-templates with mode, sorting, with-param tests
  - xsl:call-template with content parameters tests
  - xsl:value-of with disable-output-escaping tests
  - xsl:text and whitespace preservation tests
  - xsl:element with dynamic names and namespaces tests
  - xsl:attribute with dynamic names and namespaces tests
  - xsl:copy for elements, text nodes, with use-attribute-sets tests
  - xsl:copy-of deep copy and primitive values tests
  - xsl:comment and xsl:processing-instruction tests
  - xsl:number formatting (padding, letters, roman numerals) tests
  - xsl:message with terminate option tests
  - xsl:variable with select and content tests
  - sortNodes by number and case-order tests
  - splitUnionPattern with predicates and strings tests
  - processAttributeValueTemplate tests
  - Built-in templates tests
  - toRoman number conversion tests
  - deepCloneNode tests
  - shouldPreserveSpace xml:space handling tests
  - collectNamespaces tests
  - applyAttributeSets nested sets tests
  - Global variables, parameters, keys, decimal-format tests
  - namespace-alias, attribute-set, strip-space, preserve-space tests
- XSLTProcessor comprehensive test suite (39 new tests):
  - importStylesheet parse error handling
  - setParameter/getParameter/removeParameter validation
  - transformToFragment/transformToDocument error handling
  - clearParameters with engine synchronization
  - installGlobal edge cases
- W3C Specification Compliance tests:
  - XSLT 1.0 Specification (Sections 5, 7, 9, 10, 11, 12.4, 16)
  - XPath 1.0 Specification (Sections 2, 3, 4)
  - DOM Level 3 Core Compliance tests
- Additional edge case tests:
  - xsl:fallback element handling
  - xsl:with-param standalone handling
  - xsl:copy direct method calls for attribute and document nodes
  - xslApplyTemplates with non-array result
  - xslForEach with non-array result
  - createDocument without global document
  - namespace aliases in literal result elements
  - literal result element with namespace

### Changed

- Test suite expanded to 441 tests (from 293)
- XSLT engine coverage increased from 59.92% to 100%
- XSLTProcessor coverage increased from 83.18% to 93.58%
- Overall test coverage increased to 99.41% line, 92.77% branch
- Updated README with CI badge, enhanced browser compatibility table, and comprehensive W3C standards compliance documentation

## [1.0.5] - 2026-01-27

### Added Tests

- Comprehensive security test suite (34 new tests):
  - Prototype pollution prevention (`__defineGetter__`, `__defineSetter__`, `__lookupGetter__`, `__lookupSetter__`)
  - Object.prototype inheritance prevention (`hasOwnProperty`, `valueOf`, `toString`)
  - Prefixed forbidden variable names
  - Recursion depth reset after errors
  - Circular reference handling
- Strict mode validation tests:
  - AST validation (null type, undefined type, array input, primitive values, symbol types)
  - Context node validation
- Input sanitization tests:
  - Unicode characters and element names
  - Emoji in text content
  - Very long element names
  - Deeply nested XML structures
  - Many attributes handling
  - Whitespace-only text nodes
  - Special XML characters
- DoS prevention tests:
  - String concatenation limits
  - Union expression deduplication
  - Pathological predicate expressions
  - Ancestor axis traversal bounds
  - Large node set counting
  - Result size validation in location paths
- XPathLimits constants export and configuration tests

### Changed

- Test suite expanded to 293 tests
- Updated README with comprehensive security documentation
- XPath evaluator branch coverage improved to 91.28%

## [1.0.4] - 2026-01-27

### Added

- CLI tool (`xslt` command) for transforming XML from command line
  - Support for parameters via `-p name=value`
  - Output formatting with `-f` flag
  - File output with `-o` flag
- Complete usage examples in README

### Fixed

- Method name collision in XSLT engine (processTemplate vs registerTemplate)
- Null handling in `sortNodes` for `localeCompare`

### Changed

- Test suite now includes XSLTProcessor tests (259 total tests)
- Updated README with CLI documentation and security features

## [1.0.3] - 2026-01-27

### Fixed

- Tokenizer operator disambiguation per XPath 1.0 specification
  - `div`, `mod`, `and`, `or` are now correctly treated as element names when following operators like `//`, `@`, `(`, `[`, `,`
  - Example: `//div` now correctly selects `<div>` elements instead of throwing a parser error
- Removed dead code in tokenizer (unreachable `.5` number parsing branch)
- Removed dead code in parser (unreachable prefixed function call branch)

### Added Tests

- Token.toString() coverage
- Tokenizer error cases (unexpected character, unterminated string)
- Operator disambiguation tests (div/mod/and/or as element names vs operators)
- Document position sorting edge cases
- Parser error cases (trailing tokens, missing names, invalid syntax)
- Function edge cases (substring with negative start, infinity handling)
- Parser advanced features (descendant paths, prefixed variables)

### Changed

- Test coverage improved to 230 tests with 99.95% line coverage, 92.88% branch coverage
- evaluator.js: 100% line coverage
- tokenizer.js: 100% line coverage
- parser.js: 99.81% line coverage
- index.js: 100% line coverage

## [1.0.2] - 2026-01-27

### Added

- Security hardening with configurable limits:
  - `MAX_RECURSION_DEPTH` (default: 100) prevents stack overflow from deeply nested expressions
  - `MAX_RESULT_SIZE` (default: 10000) prevents memory exhaustion from large result sets
  - `MAX_STRING_LENGTH` (default: 1000000) limits string processing
- Prototype pollution protection for variable names (`__proto__`, `constructor`, `prototype`)
- Strict AST validation before evaluation
- Comprehensive test coverage (157 tests, 95% line coverage, 87% branch coverage)

### Added Tests

- Unary expressions (negation)
- Additional axes (ancestor-or-self, following, preceding, namespace)
- Relational operators (`<=`, `>=`)
- Node-set comparisons
- Boolean comparisons
- Additional functions (`id()`, `namespace-uri()`, `lang()`)
- Node type tests (text, comment, processing-instruction)
- Type conversion edge cases
- Security tests for prototype pollution and AST validation
- Security limits tests (recursion depth, string length, result size)
- Namespace prefix wildcard and prefixed name matching
- Filter expressions with predicates and path continuation
- Named processing-instruction test
- string() and substring() without args

## [1.0.1] - 2026-01-27

### Fixed

- XPath absolute paths now correctly start from document node instead of documentElement
- Null handling in `getFollowingSiblings` and `getPrecedingSiblings` methods
- Test expectation for wildcard selector (corrected count from 4 to 5)

## [1.0.0] - 2026-01-27

### Added

- Initial release of xslt-processor
- Complete XPath 1.0 implementation
  - Tokenizer for XPath expressions
  - Parser generating Abstract Syntax Trees
  - Evaluator for XPath expressions against DOM nodes
  - All core XPath functions (node-set, string, boolean, number)
  - All XPath axes (child, parent, ancestor, descendant, sibling, etc.)
  - Predicate filtering
  - Variable references
- Complete XSLT 1.0 implementation
  - Template matching with priority calculation
  - Named templates with call-template
  - All XSLT instructions (apply-templates, for-each, if, choose, etc.)
  - Parameters and variables
  - Sorting with xsl:sort
  - Attribute value templates
  - Copy and copy-of
  - Comments and processing instructions
  - Number formatting
  - Output method configuration
- XSLTProcessor class with native-compatible API
  - importStylesheet()
  - transformToFragment()
  - transformToDocument()
  - setParameter() / getParameter() / removeParameter() / clearParameters()
  - reset()
- Multiple bundle formats
  - ESM module (dist/xslt-processor.js)
  - CommonJS module (dist/xslt-processor.cjs)
  - Browser IIFE bundle (dist/xslt-processor.browser.js)
  - Minified browser bundle (dist/xslt-processor.browser.min.js)
- TypeScript declarations (dist/xslt-processor.d.ts)
- Auto-install as global XSLTProcessor in browser environments
- Utility functions
  - isNativeXSLTSupported()
  - installGlobal()
- Comprehensive test suite
  - XPath tokenizer tests
  - XPath evaluator tests
  - XSLTProcessor tests
  - XSLT feature tests
- Docker support with Node 25+
  - Development container with hot reload
  - Test container
  - Build container
  - Production container
- Documentation
  - Complete README with usage examples
  - API reference
  - XSLT elements support matrix
  - XPath functions support list
  - Style guide with WCAG 2.2 compliant colors

### Technical Details

- Based on W3C specifications:
  - XPath 1.0: http://www.w3.org/TR/1999/REC-xpath-19991116
  - XSLT 1.0: http://www.w3.org/TR/1999/REC-xslt-19991116
  - DOM Level 3: http://www.w3.org/TR/2004/REC-DOM-Level-3-Core-20040407/
- Inspired by libxslt architecture (https://gitlab.gnome.org/GNOME/libxslt)
- Zero runtime dependencies
- Native test runner (Node.js 25+)
- esbuild for bundling

[1.0.3]: https://github.com/spagu/XSLT-Processor/releases/tag/v1.0.3
[1.0.2]: https://github.com/spagu/XSLT-Processor/releases/tag/v1.0.2
[1.0.1]: https://github.com/spagu/XSLT-Processor/releases/tag/v1.0.1
[1.0.0]: https://github.com/spagu/XSLT-Processor/releases/tag/v1.0.0
