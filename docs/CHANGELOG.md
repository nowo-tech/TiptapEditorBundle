# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.10.2] - 2026-12-13](#1102---2026-12-13)
- [[1.10.1] - 2026-11-26](#1101---2026-11-26)
- [[1.10.0] - 2026-11-23](#1100---2026-11-23)
- [[1.9.0] - 2026-11-19](#190---2026-11-19)
- [[1.8.0] - 2026-11-17](#180---2026-11-17)
- [[1.7.2] - 2026-11-16](#172---2026-11-16)
- [[1.7.1] - 2026-11-12](#171---2026-11-12)
- [[1.7.0] - 2026-10-31](#170---2026-10-31)
- [[1.6.0] - 2026-10-29](#160---2026-10-29)
- [[1.5.2] - 2026-10-25](#152---2026-10-25)
- [[1.5.1] - 2026-10-20](#151---2026-10-20)
- [[1.5.0] - 2026-10-13](#150---2026-10-13)
- [[1.4.0] - 2026-10-13](#140---2026-10-13)
- [[1.3.11] - 2026-10-13](#1311---2026-10-13)
- [[1.3.10] - 2026-10-09](#1310---2026-10-09)
- [[1.3.9] - 2026-09-27](#139---2026-09-27)
- [[1.3.8] - 2026-09-25](#138---2026-09-25)
- [[1.3.7] - 2026-08-24](#137---2026-08-24)
- [[1.3.6] - 2026-08-20](#136---2026-08-20)
- [[1.3.5] - 2026-08-20](#135---2026-08-20)
- [[1.3.4] - 2026-08-19](#134---2026-08-19)
- [[1.3.3] - 2026-08-19](#133---2026-08-19)
- [[1.3.2] - 2026-08-19](#132---2026-08-19)
- [[1.3.1] - 2026-08-18](#131---2026-08-18)
- [[1.3.0] - 2026-08-04](#130---2026-08-04)
- [[1.2.3] - 2026-08-03](#123---2026-08-03)
- [[1.2.2] - 2026-07-30](#122---2026-07-30)
- [[1.2.1] - 2026-07-29](#121---2026-07-29)
- [[1.2.0] - 2026-07-18](#120---2026-07-18)
- [[1.1.2] - 2026-07-16](#112---2026-07-16)
- [[1.1.1] - 2026-07-13](#111---2026-07-13)
- [[1.1.0] - 2026-07-08](#110---2026-07-08)
- [[1.0.7] - 2026-07-08](#107---2026-07-08)
- [[1.0.6] - 2026-06-30](#106---2026-06-30)
- [[1.0.5] - 2026-06-30](#105---2026-06-30)
- [[1.0.4] - 2026-05-12](#104---2026-05-12)
- [[1.0.3] - 2026-05-12](#103---2026-05-12)
- [[1.0.2] - 2026-05-08](#102---2026-05-08)
- [[1.0.1] - 2026-05-07](#101---2026-05-07)
- [[1.0.0] - 2026-05-06](#100---2026-05-06)

## [Unreleased]

## [1.10.2] - 2026-12-13

### Changed

- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (both stable, no allowed failures).
- Demo: Symfony 8.2.

## [1.10.1] - 2026-11-26

### Fixed

- The `📦 [name] script loaded` console banner now prints once per page, even when the script is loaded twice: per-name once-guard (a `Set` on `globalThis`) in `logger.ts`, with a Vitest test and rebuilt assets (REQ-ASSETS-005).

### Security

- `AllowlistTiptapHtmlSanitizer`: a named `<a target>` (anything but `_blank`, `_self`, `_parent`, `_top`) becomes `_blank`, on every `symfony/html-sanitizer` patch version. Named targets can expose `window.opener` and navigate other frames; links with a target already got `rel="noopener noreferrer"`. symfony/html-sanitizer 7.4.23 / 8.1.x started rewriting named targets itself, which exposed the old test expectation (`target="evil"`).

## [1.10.0] - 2026-11-23

### Changed

- Rector (`make rector-dry` passes again): `AllowlistTiptapHtmlSanitizer::secureLinkRel()` (private) is a regular method; the kept-alive test controller is `readonly` and drops a string autocast. No behaviour change.
- CI: new `release-gates` job runs the four release gates (`make rector-dry`, `validate-phpdoc`, `validate-translations`, `check-twig-extra`) in full mode, so a gate failure shows on the PR instead of at release time (CI only, no change to shipped code).
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); its own masthead, theme toggle and vendored highlight.js stylesheet are gone. Demo only, no bundle change.
- **Console**: the script-loaded line of `tiptap-editor.js` now reads `📦 [tiptap-editor] script loaded, build: 2026-11-23 14:05 UTC`: a readable UTC build time instead of the opaque source hash. The time comes from the committed `build-info.json` (`{sourceHash, builtAt}`): the source hash stays the change detector, `builtAt` is reused while the sources are unchanged and renewed only when they change, so rebuilding unchanged sources never rewrites the committed assets (no wall-clock stamp, no git date).

### Added

- **Console**: quiet switch for the script-loaded line: `<html data-nowo-console="quiet">` or `globalThis.NOWO_CONSOLE = 'quiet'` prints nothing. The default is unchanged.

## [1.9.0] - 2026-11-19

### Changed

- Scrollbars: the toolbar strip and the suggestion list now use the UiKit thin scrollbar (6px, `::-webkit-scrollbar` rules with the `--nowo-ui-scrollbar-size`, `-thumb`, `-thumb-hover` and `-track` tokens and fallbacks, standard `scrollbar-width`/`scrollbar-color` only where `::-webkit-scrollbar` is unsupported). Behaviour of the content is unchanged; see the "Scrollbars" section of the docs.

## [1.8.0] - 2026-11-17

### Security

- 1.8 no longer keeps CSS injected through a highlight colour (`mark[data-color]`, `formatting` profile with `multicolor: true`), which in ≤1.7.2 let stored or pasted content make the browser fetch attacker URLs; no script execution.

### Changed

- Editor: **Tiptap 3** (`@tiptap/*` 3.34) replaces Tiptap 2.27 in the built `tiptap-editor.js`; supersedes the Dependabot
  PRs #64, #65 and #66. No PHP, Twig, form option or data attribute changes: hosts only run `assets:install` (or copy
  the new built asset). Behaviour is kept: the StarterKit 3 copies of Link and Underline are disabled (the bundle's
  `SafeLink`, with its `rel` hardening and `javascript:` refusal, stays), and the new StarterKit `ListKeymap` and
  `TrailingNode` are off, so lists edit as before and no empty `<p>` is appended after tables or code blocks.
  Packages: tables come from `@tiptap/extension-table` (named exports), task lists from `@tiptap/extension-list`,
  `CharacterCount` / `Placeholder` from `@tiptap/extensions`; `@tiptap/pm`, `@tiptap/extension-code-block`,
  `@floating-ui/dom` and `highlight.js` are explicit dependencies.
- Editor: bubble and floating menus are positioned by Floating UI instead of tippy.js (tippy.js is no longer bundled).
  Tiptap now inserts the menu element itself next to the editor surface when it is shown and removes it when hidden;
  there is no `.tippy-box` / `[data-tippy-root]` wrapper any more, and the example menus get a `z-index` like the
  Notion menus. The bundle's own `shouldShow` rules now also require focus on the editor (or the menu), because
  Tiptap 3 evaluates them on page load: menus stay hidden until the user interacts, as in 1.7. A menu also hides
  when keyboard focus leaves both the menu and the editor (Tab from the menu to another field).
- Editor: StarterKit 3's ordered list turns pasted plain text such as `1. a` / `2. b` into a list, even inside a code
  block. The bundle keeps the 1.7 behaviour (the text is pasted as text) with an ordered list without that paste rule;
  the list button, `Mod-Shift-7` and the `1. ` input rule are unchanged.
- Editor output (host-visible, same meaning): table cells no longer carry the default `colspan="1" rowspan="1"`
  attributes in the saved HTML (non-default spans are kept). Task-list checkboxes get an accessible label
  (`aria-label` in the editor only, not in the saved HTML; see below). The built `tiptap-editor.js` grows from about
  627 kB to 677 kB.
- Editor: task-list checkboxes get a translated accessible name, the new `tiptap_toolbar.task_checkbox` key (all seven
  bundle locales, `%task%` stands for the task text), passed through `data-tiptap-toolbar-labels-value`;
  `TiptapEditorType::TOOLBAR_COMMANDS` gains `task_checkbox`.
- Editor: images keep only http(s) and relative `src` values when HTML is parsed or rendered and from the image prompt;
  `javascript:`, `data:` in any case (`DATA:` bypassed `allowBase64: false`) and other schemes are dropped. Same rule as
  the server sanitizer; both were inert in `<img>`.
- Editor: no injected `<style data-tiptap-style>` when the widget links `tiptap-editor.css` (the default): the form
  theme renders `data-tiptap-stylesheet-value="1"`, the script runs Tiptap with `injectCSS: false`, and Tiptap's base
  rules now ship in `tiptap-editor.css`. A strict `style-src` no longer reports it. With
  `nowo_tiptap_editor.stylesheet: false`, Tiptap injects its rules as in 1.7.
- Demo: new Playwright spec `e2e/tests/editor.spec.ts` (menus, link `rel` and `javascript:` refusal, paste
  sanitising, tables, task lists, syntax highlighting); the e2e image is aligned with `@playwright/test` 1.65.0.
- Demo: the syntax-highlighting example loads a vendored copy of the highlight.js GitHub Dark theme from the demo's own `public/css/` instead of cdnjs (REQ-DEMO-014).

## [1.7.2] - 2026-11-16

### Security

- `AllowlistTiptapHtmlSanitizer` no longer keeps an arbitrary `rel` on links: only known link types are kept (`opener` and unknown tokens are dropped), and every `<a>` with a `target` gets `noopener noreferrer`, so stored content cannot give an opened page access to `window.opener` (reverse tabnabbing, audit RG2-L1). The editor applies the same rule when it renders links (`link-rel.ts`). Links that already had `noopener noreferrer` are unchanged.

### Changed

- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015).
- Demo `.gitignore` ignores `/.pnpm-store` (REQ-GITIGNORE-003)
- Canonical `.scrutinizer.yml` (PHP coverage + Vitest) (REQ-CI-002)
- Dependabot watches the root pnpm manifest and the demo Playwright `e2e/` npm manifest (REQ-GH-002)

## [1.7.1] - 2026-11-12

### Fixed

- Dependencies: require `symfony/translation` (`^7.4 || ^8.0`); the form theme template uses the `trans` Twig filter and the bundle ships a `translations/` catalogue, but the package was not declared.
### Tests

- Tests: kept-alive worker test `WorkerKeptAliveKernelTest` (one kernel or one kept set of services, never reset, 1,200 alternating iterations, memory bound) and `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed for v1.7.0; no runtime change.

### Documentation

- USAGE: new section "Using it from a DDD / hexagonal application" (where the bundle sits in a hexagonal host, the ports, events and DTOs to build an anti-corruption layer on, and the known limitations).

## [1.7.0] - 2026-10-31

Widget host polish: strict-CSP friendly (stylesheet asset instead of an inline `<style>`), the default placeholder translated in the bundle domain, translated toolbar labels and optional icon buttons with a host icon hook. See [UPGRADING](UPGRADING.md#to-170).

### Added

- **Stylesheet asset `tiptap-editor.css`** (`nowo_tiptap_editor` asset package): the widget styles move out of the form theme into `src/Resources/public/tiptap-editor.css` (source `src/Resources/assets/src/tiptap-editor.css`, copied by `pnpm run build`). The widget links it with the request attribute `csp_nonce` as `nonce` (new Twig function `nowo_tiptap_editor_csp_nonce()`). New root option **`stylesheet`** (default `true`): `false` when the host layout loads the file (or its own styles).
- **Toolbar labels:** every toolbar button gets a translated `aria-label` and `title` (tooltip) from the new `tiptap_toolbar.*` keys (7 locales; `tiptap_toolbar.toolbar` names the toolbar), toggle buttons expose `aria-pressed`; the Notion bubble / insert menu buttons get the same translated `aria-label` / `title` (they were hard-coded Spanish: "Negrita", "Insertar", …).
- **Icon buttons:** new profile / field option **`toolbar_display`** (`text` default = the 1.x glyphs, `icon`): built-in inline SVG icons (no icon font, nothing fetched). Hosts can supply their own icons by overriding the form theme block **`tiptap_editor_toolbar_icons`** with `<template data-tiptap-icon="<command>">…</template>` elements (e.g. `ux_icon('tabler:bold')`; an empty template falls back to the built-in icon); command ids in `TiptapEditorType::TOOLBAR_COMMANDS`.

### Changed

- **No inline styles (strict CSP):** the form theme no longer prints a `<style>` element; the synced textarea is hidden with the `hidden` attribute and the `tiptap-editor-hidden-input` class instead of `style="display:none!important"`, and the mount's `min-height` is set by the script only (no `style` attribute).

- **Tests (REQ-TEST-003 / REQ-TEST-007):** Vitest coverage now includes `tiptap-editor.ts` (new `tiptap-editor.test.ts`: variants, example recipes, toolbar / Notion / example menus, prompts, theme, upload and suggestion hook adapters, custom element, discovery). Gates: 100% for `logger`, `embed-iframe`, `upload`, `suggestion`; global 99% lines / statements, 100% functions, 97% branches. The README publishes the measured percentages.
- **Makefile (REQ-MAKE-001 / REQ-MAKE-004 / REQ-CS-001):** canonical `help` block; `validate-translations` checks YAML syntax and key parity against `en` (`.scripts/validate-translations.php`); new `validate-phpdoc` (`.scripts/complete-public-phpdoc.php`); both run in `release-check`.
- **Demos (REQ-DEMO-007):** `make -C demo release-check` runs the new `update-bundle-all` before the demo tests and the HTTP verify.
- **PHPDoc (REQ-CS-001):** every public method in `src/` has a docblock (no behaviour change).
- **Security docs (REQ-SEC-001):** `docs/SECURITY.md` gains scope, attack surface, threat model and mitigations, secrets, logging, exposure and dependency policy sections.

### Fixed

- **Default placeholder translated in the wrong domain:** the default `placeholder` key `tiptap_placeholder` is translated in `NowoTiptapEditorBundle` even when the field's `translation_domain` is another one (a parent form or a FormKit profile set it), so hosts no longer need to copy `tiptap_placeholder` into their own domain. A custom placeholder key is still translated in the field's domain.

### Removed

- **Assets (REQ-ASSETS-001):** stray root `package-lock.json` (pnpm is the package manager; `pnpm-lock.yaml` is the only lockfile, npm/yarn lockfiles are ignored).

## [1.6.0] - 2026-10-29

Editor: upload hook (drop / paste of files to a host URL) and suggestion hook (@ mentions, #doc references from host candidates). See [UPGRADING](UPGRADING.md#to-160).

### Added

- **Upload hook** (`upload_url`, `upload_csrf_token` options): files dropped or pasted into the editor are POSTed (multipart field `file`, header `X-CSRF-Token`) to the host URL, which answers `{url, name, image}`; images are inserted inline (as a link when the editor profile has no image extension, e.g. `simple`), other files as a link, at the position where they were dropped or pasted (mapped through edits made while the upload runs). Several drops upload one after the other. Progress and failures (the host's `{error}` reason) are announced in an `aria-live="polite"` status region next to the editor. Text-only drops and pastes are untouched; the hook is off unless `upload_url` is set. The host answer is trusted as is: the endpoint must return a URL and a name it validated.
- **Suggestion hook** (`suggestions` option: a list of `{trigger, url}`, e.g. `@`, `#doc`, `/doc`): typing a trigger fetches candidates from the host URL (`?q=`, debounced, latest query wins) and shows a `role="listbox"` list with the chat-mention keyboard pattern (Up / Down, Enter / Tab inserts, Escape closes; the editor carries `aria-autocomplete="list"` and points `aria-controls` / `aria-activedescendant` at the open list only). The picked candidate's `token` (e.g. `@ana`, `[[wiki:<uuid>]]`) is inserted as text. A one-character trigger takes a query without spaces; a longer one takes an optional query after a space.
- New translation keys `tiptap_upload_uploading`, `tiptap_upload_uploaded`, `tiptap_upload_failed`, `tiptap_suggestions_label`, `tiptap_suggestions_empty` (7 locales); classes `.tiptap-editor-suggestions*` and `.tiptap-editor-upload-status`.

### Changed

- Docs: USAGE states that host and demo forms are Symfony Form Types rendered with `form_start` / the `not child.rendered` child loop / `form_end`, and that raw `<form>` / `<input>` must not be reintroduced; `check-no-raw-html-form` enforces it in `release-check` (REQ-TWIG-005 rule 9).

[1.6.0]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.6.0

## [1.5.2] - 2026-10-25

Reproducible JS bundle: the build stamp is a hash of the sources instead of the build time. See [UPGRADING](UPGRADING.md#to-152).

### Changed

- **Assets:** reproducible bundle build. `__TIPTAP_EDITOR_BUILD_TIME__` now holds a build id (a hash of the TypeScript/CSS sources and `pnpm-lock.yaml`) instead of the build time, so rebuilding unchanged sources (`make assets`, `make release-check`) no longer rewrites the committed JS; the console line reads `script loaded, build: <id>`.
- Developer tooling: `make release-check` runs the full REQ-MAKE-002 chain with `ensure-up` first, then the
  Cursor co-author, open-PR, Twig `extra` and new `check-no-raw-html-form` (REQ-TWIG-005) gates, composer-sync,
  cs-fix, cs-check, rector-dry, phpstan, igor, test-coverage, the demo release-check and test-ts.
- Demo: `tiptap_demo/show.html.twig` and `examples_show.html.twig` render the form body through the child loop
  (`{% for child in form %}` + `not child.rendered` + `form_row(child)`); `configs.html.twig` (one section per editor)
  and `showcase.html.twig` (one tab per editor) keep their custom layout and end with the same loop, per
  REQ-TWIG-003.
- Internal: applied the pending Rector suggestions (`readonly` on the final classes `TiptapHtmlSanitizeTransformer`, `AllowlistTiptapHtmlSanitizer`, `EmbedIframeSrcAttributeSanitizer`; `instanceof` null check in `TiptapEditorType`; no-op `setAccessible()` dropped from a DI test); no behaviour change. `make rector-dry` is clean again.

[1.5.2]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.5.2

## [1.5.1] - 2026-10-20

Dependency refresh (bundle and demos), php-cs-fixer ParallelConfig(2). See [UPGRADING](UPGRADING.md#to-151).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19); shipped assets rebuilt.
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — README GitHub stars + Coverage badges, canonical FrankenPHP claim and documentation list order, canonical issue templates, CONTRIBUTING Cursor Agent settings (REQ-IDE-006), tables of contents, demo README links the FrankenPHP guide, commented demo `.env.example`, demo compose project name `tiptap-editor-bundle-demo-symfony-8`, Spec Kit inventory refresh (36/36, attribute sanitizers as FR-SEC-002).

[1.5.1]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.5.1

## [1.5.0] - 2026-10-13

### Changed

- **Requirements:** Symfony floor raised to **7.4** (`^7.4 || ^8.0`, was `^6.4 || ^7.0 || ^8.0`) so the lowest allowed version is the one CI tests (7.0 cell dropped; coverage runs on PHP 8.2 + Symfony 7.4).
- **Docs:** `docs/CONFIGURATION.md` documents the root `html_sanitizer` key (`null` / `allowlist` / service id, sanitizes on submit).
- **Dev:** Vitest 4 (`vitest` / `@vitest/coverage-v8` `^4.1.11`), Vite 8 and happy-dom 20 for the TS toolchain (shipped assets not rebuilt). The embed prompt tests stub `window.prompt`, which happy-dom 20 no longer provides.

[1.5.0]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.5.0

## [1.4.0] - 2026-10-13

### Security

- `AllowlistTiptapHtmlSanitizer` (`html_sanitizer: allowlist`) is now built on `symfony/html-sanitizer` (DOM parsing, per-element attribute allowlist). The former regex/`strip_tags` implementation could be bypassed with unquoted event handlers (`<img src=x onerror=…>`), unquoted or entity-encoded `javascript:` URLs, `style` attributes and `<iframe srcdoc>`. Links now accept only http/https/mailto (or relative) URLs, media only http/https (or relative), `style` only a plain `text-align`, and iframes only an https `src` on the embed host allowlist.
- Embed iframe node: `src` is validated (absolute `https:` only, no credentials) when parsing HTML, when rendering and in the embed prompt; the prompt now inserts the node through the editor API instead of an unescaped HTML string, so `javascript:` URLs and attribute injection are rejected.

### Added

- `symfony/html-sanitizer` is now a runtime dependency.
- `AllowlistTiptapHtmlSanitizer` accepts an optional list of embed hosts (defaults to `AllowlistTiptapHtmlSanitizer::DEFAULT_EMBED_HOSTS`: YouTube, youtube-nocookie and Vimeo).

### Fixed

- Link, image and embed URL prompts are translated (`tiptap_prompt_link_url`, `tiptap_prompt_image_url`, `tiptap_prompt_embed_url` in the `NowoTiptapEditorBundle` domain) and passed to the script via `data-tiptap-prompt-*-value` attributes instead of hard-coded Spanish labels.

[1.4.0]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.4.0

## [1.3.11] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.
- Repository: `.twig-cs-fixer.cache` is now git-ignored.

[1.3.11]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.11

## [1.3.10] - 2026-10-09

### Fixed

- Tests: drop a tautological `assertTrue` in `FrankenPhpWorkerSafetyTest` flagged by PHPStan.

### Changed

- Dev dependencies (Dependabot + lock refresh): PHPStan 2.3.1 (+ phpunit/symfony extensions 2.1), PHPUnit 11.5.57, Rector 2.7.0, `igor-php/igor-php` 0.10.1, `nowo-tech/phpstan-frankenphp` 1.2.3; Twig 3.30.0.
- Demo (Symfony 8): Twig 3.30.0, `twig/extra-bundle` 3.29.0, HotReloadBundle 1.5.5, TwigInspectorBundle 1.1.7; regenerated `config/reference.php`.

[1.3.10]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.10

## [1.3.9] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

[1.3.9]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.9

## [1.3.8] - 2026-09-25

### Added

- **FrankenPHP worker audit** ([`docs/FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md)): confirms **100%** compatibility with worker mode when the kernel is **not** reset between requests (scenario B).
- PHPUnit **`FrankenPhpWorkerSafetyTest`**: asserts shared services have no static / non-readonly instance properties (**FR-WORKER-001**).

### Changed

- Specs baseline: **FR-WORKER-001**, **FR-SEC-001**; code inventory updated for sanitizer classes (34 production sources).
- Docs: [`DEMO-FRANKENPHP.md`](DEMO-FRANKENPHP.md) aligned with `demo/symfony8` + `FRANKENPHP_MODE`; README links the worker audit.
- Dev **`composer.lock`**: refreshed tooling / Symfony patch versions.

### Notes

- **No PHP form type or YAML schema changes** for integrators.
- Custom `html_sanitizer` services remain host-owned: they must stay worker-safe (see audit).

## [1.3.7] - 2026-08-24

### Changed

- **QA:** add `phpstan-frankenphp` extension (REQ-CS-005).
- **Docs:** Flex recipe installation notes (REQ-RECIPE-001).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.3.7]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.7

## [1.3.6] - 2026-08-20

### Changed

- **Allowlist sanitizer:** keep `figure` / `figcaption` / `h5` / `h6` / `sub` / `sup` / `mark` / `caption` so production `html_sanitizer: allowlist` is less lossy for typical Tiptap markup.

### Documentation

- **UPGRADING.md:** production Flex recipe enables the sanitizer; list kept tags and how to supply a custom sanitizer.

[1.3.6]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.6

## [1.3.5] - 2026-08-20

### Documentation

- **SECURITY.md / REQ-SEC-004:** re-audit **Pass (good)** — Flex `when@prod` `html_sanitizer: allowlist` is the production default path.

## [1.3.4] - 2026-08-19

### Security

- **Flex recipe:** ship prod `html_sanitizer: allowlist` defaults and manifest (REQ-SEC-004). Prefer **`^1.3.4`** over `v1.3.3`.

## [1.3.3] - 2026-08-19

### Documentation

- Sync `CHANGELOG.md` and `UPGRADING.md` for v1.3.2 release notes.

[1.3.3]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.3

## [1.3.2] - 2026-08-19

### Security

- **Demo prod config:** enable `html_sanitizer: allowlist` in shipped `config/packages/prod/nowo_tiptap_editor.yaml`.
- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

[1.3.2]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.2

## [1.3.1] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).
- **Demos:** Symfony 8 only; Symfony 6/7 demo apps removed.

[1.3.1]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.1

## [1.3.0] - 2026-08-04

### Added
- **REQ-TWIG-004:** require `twig/extra-bundle` + `twig/string-extra`; `make check-twig-extra` in `release-check`; demos register `TwigExtraBundle`.
- **Twig-CS-Fixer:** `vincentlanglet/twig-cs-fixer`, `.twig-cs-fixer.php`, `composer twig:lint` / `twig:fix`.

[1.3.0]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.0

## [1.2.3] - 2026-08-03

### Fixed

- **Demo / FrankenPHP** — entrypoint waits for `vendor/autoload_runtime.php` before starting worker mode so `make demo-smoke` / `make up` work on a clean CI checkout (workers no longer exit before Composer).
- Demo Makefiles: wait until the `php` service accepts `exec` (up to 30s) instead of a fixed `sleep 5`.

### Added

- GitHub hygiene: Dependabot, stale issues/PRs (`actions/stale` v11), semantic PR title lint, Copilot instructions.

## [1.2.2] - 2026-07-30

### Documentation

- USAGE: **Overriding templates (REQ-TWIG-001)** — freeze rule, prefer profile `form_theme`, full form-theme `<subpath>` table, `<nowo-tiptap-editor>` / `data-tiptap-*` contract notes.
- CONFIGURATION: Twig overrides section points to USAGE (single source of truth).

## [1.2.1] - 2026-07-29

### Added

- Symfony asset package **`nowo_tiptap_editor`** (`framework.assets.packages`, base path `/bundles/nowotiptapeditor`) and Twig helper **`nowo_tiptap_editor_asset_package()`** (REQ-ASSETS-004).
- Root **`make demo-smoke`** + `.github/workflows/demo-smoke.yml` (REQ-TEST-011).
- `.scripts/check-open-prs.sh` wired into `release-check` (REQ-REL-003 tooling).
- FrankenPHP friendly banner image under `docs/images/` (REQ-DOCS-017 / DEMO-008).
- Composer keywords `php`, `frankenphp` (REQ-PKG-004).
- Require **`symfony/asset`** for the named package at kernel boot.
- **REQ-CS-005:** `nowo-tech/phpstan-frankenphp` in `require-dev` with classic + worker rulesets.

### Changed

- **`nowo_tiptap_editor_asset_path()`** returns a relative filename (e.g. `tiptap-editor.js`) for use with `asset(..., nowo_tiptap_editor_asset_package())` instead of a hard-coded `bundles/nowotiptapeditor/...` path.
- Demo Symfony 8 Dockerfile base image: `dunglas/frankenphp:1-php8.5-alpine` (REQ-DEMO-010).
- Demo Makefiles: absolute `DOCKER_BIN` so local `docker/` dirs do not shadow the CLI (REQ-MAKE-010).
- PHPUnit / CI: `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` (REQ-SF-005).
- PHPStan: explicit `ignoreErrors: []` (REQ-CS-006 soft).
- README Documentation order: Installation first; `GITHUB_CI` under Additional (REQ-DOCS-002).

## [1.2.0] - 2026-07-18

Minor release: YAML configuration keys renamed to AuditKit-style **`default_profile`** / **`profiles`**; legacy keys remain supported. **No published JS changes.** Form option `config` unchanged.

### Changed

- Configuration: renamed YAML keys **`default_config`** / **`configs`** to **`default_profile`** / **`profiles`** (AuditKit-style). Legacy keys still accepted via normalization; container parameters keep legacy aliases. Form option `config` unchanged. See [`UPGRADING.md`](UPGRADING.md) and [`CONFIGURATION.md`](CONFIGURATION.md).
- Docs (`CONFIGURATION`, `INSTALLATION`, `USAGE`, `UPGRADING`) and Spec Kit baseline (`FR-CFG-*`) aligned with the new keys.

### Demos (`demo/symfony7`, `demo/symfony8`)

- `config/packages/nowo_tiptap_editor.yaml` and Flex `config/reference.php` stubs use **`default_profile`** / **`profiles`**.
- Composer scripts: add **`test-coverage`** (aliases smoke **`test`**) so `make release-check` demo targets resolve.
- `demo/Makefile` healthchecks use `curl -L` so locale redirects (`/` → `/en/`) count as healthy.

## [1.1.2] - 2026-07-16

Maintenance release: git hygiene (**REQ-GIT-001**), Code of Conduct, and dependency refresh; **no PHP form type, YAML schema, or published JS changes**.

### Added

- **REQ-GIT-001**: CI job `git-hygiene`, `.scripts/check-no-cursor-coauthor.sh`, `.scripts/strip-cursor-coauthor-from-history.sh`, `.githooks/commit-msg`, Cursor rule `01-git-commits.mdc`, and Makefile targets `setup-hooks`, `check-no-cursor-coauthor`, `strip-cursor-coauthor-from-history`.
- [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) (Contributor Covenant) and [`docs/GITHUB_CI.md`](GITHUB_CI.md).

### Changed

- [`CONTRIBUTING.md`](CONTRIBUTING.md), [`RELEASE.md`](RELEASE.md), README: document CoC, hooks, and CI git-hygiene checks.
- `make release-check` runs `check-no-cursor-coauthor` first.
- Dev **`composer.lock`**: PHP-CS-Fixer **3.95.15**, Rector **2.5.7**.

### Demos (`demo/symfony7`, `demo/symfony8`)

- **`composer.lock`**: path-repo reference refreshed; **`nowo-tech/twig-inspector-bundle`** **1.0.36**.

## [1.1.1] - 2026-07-13

Maintenance release; **no PHP form type, YAML schema, or published JS changes**.

### Changed

- Cursor rules (`.cursor/rules/`): refined PHP/Symfony, tests, docs/release guidance; new Twig/public-assets rule (**REQ-IDE-005**).
- **`.gitignore`**: ignore local `.cursor/sandbox.json`.
- Dev **`composer.lock`**: PHP-CS-Fixer **3.95.13**, Rector **2.5.6**.

### Demos (`demo/symfony7`, `demo/symfony8`)

- **`composer.lock`**: path-repo reference aligned with bundle **1.1.0**; **`nowo-tech/twig-inspector-bundle`** **1.0.35**.

## [1.1.0] - 2026-07-08

Minor release: **notion** UX, embed iframes, translation locales, and maintainer Spec Kit baseline; **no PHP form type or YAML schema changes**.

### Added

- Tiptap **`embedIframe`** extension ([`embed-iframe.ts`](../src/Resources/assets/src/embed-iframe.ts)): preserves `<iframe>` nodes (YouTube, Vimeo, etc.) when loading and saving HTML.
- **`notion`** variant: bubble menu (bold, italic, underline, strike, code, link) and floating **Insert** menu (link, image, embed, bullet list); **Ctrl/Cmd+K** opens the link prompt.
- Double-click **image** or **iframe** in the editor to edit its URL.
- Bundle translations for **`tiptap_placeholder`**: **de**, **fr**, **it**, **nl**, **pt** (in addition to **en** / **es**).
- GitHub **Spec Kit** baseline: [`specs/001-baseline/`](../specs/001-baseline/), [`.specify/`](../.specify/), Cursor skills (`.cursor/skills/speckit-*`), and [`SPEC-KIT.md`](SPEC-KIT.md).

### Changed

- **`notion`** profile toolbar: adds link and image actions alongside heading presets.
- Twig form theme: styles for notion bubble/floating menus and embedded iframes.
- [`SPEC-DRIVEN-DEVELOPMENT.md`](SPEC-DRIVEN-DEVELOPMENT.md): documents Spec Kit layer and updated user stories.
- README: link to [`SPEC-KIT.md`](SPEC-KIT.md).
- Dev **`composer.lock`** and demo **`composer.lock`**: refreshed tooling and path-repo references.

### Demos (`demo/symfony7`, `demo/symfony8`)

- Docker images: install PHP **`intl`** extension (with `zip`).

## [1.0.7] - 2026-07-08

Patch release: stable CI **`cs-check`** for Flex-generated demo stubs; **no PHP form type, YAML schema, or published JS changes**.

### Fixed

- CI **`cs-check`**: exclude Flex auto-generated **`demo/symfony*/config/reference.php`** from PHP-CS-Fixer (Symfony regenerates them without `declare(strict_types=1)`).

### Demos (`demo/symfony7`, `demo/symfony8`)

- **`composer.lock`**: path-repo reference aligned with bundle **1.0.6**.
- **`config/reference.php`**: kept as Flex-generated stubs (no manual `declare(strict_types=1);`).

## [1.0.6] - 2026-06-30

Patch release: demo Symfony alignment and CI **`cs-check`** fix; **no PHP form type, YAML schema, or published JS changes**.

### Fixed

- Demo Symfony 7 and 8 **`config/reference.php`**: `declare(strict_types=1);` for PHP-CS-Fixer (CI `cs-check`).

### Demos (`demo/symfony7`, `demo/symfony8`)

- **`composer.lock`** refreshed for Symfony **7.4** and **8.1**.
- Symfony 7: Flex-generated **`config/reference.php`**; recipes for **form** (stateless CSRF in `config/packages/csrf.yaml`) and **property-info** (`config/packages/property_info.yaml`).
- Symfony 8: **`config/reference.php`** regenerated for Symfony 8.1 configuration shapes.

## [1.0.5] - 2026-06-30

Maintenance release: CI matrix, Makefile `update-deps`, demo Symfony versions, and documentation; **no PHP form type, YAML schema, or published JS changes**.

### Added

- Makefile targets **`update-deps`** (root bundle) and **`update-deps`** / **`update-deps-all`** (demos) via shared Nowo scripts (**REQ-MAKE-008**); demo Makefiles define `COMPOSE` and `SERVICE_PHP` so `docker-compose run` works correctly.
- [`SPEC-DRIVEN-DEVELOPMENT.md`](SPEC-DRIVEN-DEVELOPMENT.md): product spec, user stories, and `REQ-*` traceability guide.
- GitHub workflow **CodeRabbit** (`.github/workflows/coderabbit.yml`) and `.coderabbit.yaml`.

### Changed

- CI PHPUnit matrix: Symfony **7.4** and **8.1** in addition to 7.0 and 8.0 (PHP 8.2–8.5).
- README: Symfony badge **6.4 | 7.4+ | 8.0 | 8.1+**; link to spec-driven development doc.
- [`ENGRAM.md`](ENGRAM.md): cross-link to spec-driven development.
- Dev **`composer.lock`**: refreshed Symfony and tooling patch versions.

### Fixed

- Demo Symfony 8 **`config/reference.php`**: `declare(strict_types=1);` restored for PHP-CS-Fixer alignment (CHANGELOG 1.0.4 incorrectly documented its removal).

### Demos (`demo/symfony7`, `demo/symfony8`)

- Symfony Flex **`extra.symfony.require`**: **7.4.\*** (was 7.0.\*) and **8.1.\*** (was 8.0.\*); Symfony 8 demo pins **`symfony/translation`** to **8.1.\***.
- Demo controller Twig context key alignment (PHP-CS-Fixer).

## [1.0.4] - 2026-05-12

Form submit sync for correct POST bodies; demo pages show saved HTML after a valid submit. **No PHP form type or YAML schema changes.**

### Added

- **`syncTiptapTextareasIn(container)`** on `window.NowoTiptapEditor`: copies each mounted editor’s HTML into its Symfony `<textarea>` under `container`.
- **Capture-phase `submit` listener** on `document`: for the submitting `<form>`, runs the sync above so the request body matches the latest ProseMirror document (in addition to existing `onUpdate` sync).
- Vitest coverage: **`syncTiptapTextareasIn`** on a container with no widget roots (no-op).

### Changed

- README: demo screenshot of **Editor variants** (`docs/images/demo-editor-variants.png`).
- [`USAGE.md`](USAGE.md): documents automatic submit sync and the new global helper.

### Demos (`demo/symfony7`, `demo/symfony8`)

- After a **valid** form submit, pages show an HTML preview (`<pre>`) from the posted data (configs, showcase, simple demo, examples show); **`examples_show`** passes `saved_value` from the controller like the main demo route.
- Simple demo: preview is shown when the form is submitted and valid (including empty body), not only when the saved value is non-empty.

## [1.0.3] - 2026-05-12

Widget lifecycle and demo startup messaging; **no PHP API or YAML changes**. If your CSS targeted the old host element (`div.tiptap-editor-widget`), see [`UPGRADING.md`](UPGRADING.md).

### Added

- Autonomous custom element **`<nowo-tiptap-editor>`** for the form widget: `connectedCallback` mounts Tiptap when the node is attached; `disconnectedCallback` destroys the editor.
- **`destroyTiptapRoot`** on `window.NowoTiptapEditor` (and internal teardown via the custom element).
- Vitest **`tiptap-editor.lifecycle.test.ts`** (custom element registration + safe `destroyTiptapRoot` on uninitialized roots).

### Changed

- Form themes: outer host is `<nowo-tiptap-editor class="tiptap-editor-widget …">` instead of `<div>` (same classes and `data-*` attributes; textarea remains in the light DOM for unchanged form submission).
- Demo **`make up`** (Symfony 7/8): aligned with **REQ-DEMO-005** — `docker-compose up -d`, `sleep 5`, `composer install` via `exec`, cache/assets steps, then `PORT` from `.env` / `.env.example` with `tr -d '\r'` and final line `Demo started at: http://localhost:<PORT>`.
- Root `demo/Makefile`: `verify-*` and `release-verify` resolve `PORT` from `.env.example` when missing in `.env`.

## [1.0.2] - 2026-05-08

Maintenance release (CI and demo config style only); **no breaking changes** relative to 1.0.1.

### Fixed

- CI: Vitest job — `pnpm/action-setup@v4` no longer sets `version` when `package.json` already pins `packageManager`, avoiding the multiple-version / `ERR_PNPM_BAD_PM_VERSION` failure.
- PHP-CS-Fixer: demo Symfony 7 `config/bundles.php` and Symfony 8 `config/reference.php` updated for project rules (`declare(strict_types=1)` and operator alignment).

## [1.0.1] - 2026-05-07

Maintenance and documentation release; **no breaking changes** relative to 1.0.0.

### Added

- `scripts/verify-clover-100.php`: runs after PHPUnit+Clover and **fails** `composer test-coverage` if bundle PHP (`src/`) is not at **100%** statement coverage.
- GitHub issue templates (bug, feature, support), pull request template, `CODEOWNERS`, and `.github/SECURITY.md`.

### Fixed

- PHPUnit DI tests: pass **at least one** merged config chunk (`[[]]`) to `Processor` / extension `load()`, not `[]`, matching Symfony Kernel behaviour (fixes empty `configs` validation errors).
- Demo Symfony 8: **examples** routes load `tiptap-editor.js` on live recipe pages; example index cards use **`position-relative`** for Bootstrap `stretched-link`.
- Demo Symfony 7: `composer.lock` aligned with the path dependency `nowo-tech/tiptap-editor-bundle`.

### Changed

- PHPUnit: **100%** line coverage on `src/`; expanded unit tests (`EditorVariant`, `TiptapExample`, configuration validation, `TiptapEditorType` options and edge cases).
- `TiptapEditorType`: normalizers simplified (`theme` typed `string`; redundant invalid-type guards removed where Symfony already enforces `allowedTypes`).
- Documentation: `CONTRIBUTING.md`, `SECURITY.md`, `ENGRAM.md`, `DEMO-FRANKENPHP.md`, **`UPGRADING.md`** (this guide lives next to `CHANGELOG.md` under `docs/`); README badges and doc index; Twig/translation notes in `CONFIGURATION.md` where relevant.
- CI: PHP-CS-Fixer dry-run workflow; coverage job runs **`composer test-coverage`** (includes Clover verification).
- Automation: `.github/workflows/release.yml`, `sync-releases.yml`; Cursor rules under `.cursor/rules` and `.cursorignore`.

## [1.0.0] - 2026-05-06

First stable release published on GitHub.

### Added

- `TiptapEditorType` Symfony form type storing **HTML** in the underlying `TextareaType`.
- YAML configuration under `nowo_tiptap_editor`: **named profiles** (`configs`), optional **`default_config`**, plus **legacy flat keys** (normalized into `configs.default`).
- Per-profile options: `toolbar`, `min_height`, `form_theme`, `debug`, **`variant`** (`default`, `simple`, `notion`, `agent`, `headless`), **`theme`** (`light`, `dark`, `auto`).
- Form options: `config` (profile name), `example` ([`TiptapExample`](../src/TiptapExample.php) recipes: tables, tasks, syntax highlighting, etc.), `toolbar`, `min_height`, `placeholder`, `theme`.
- Twig form themes aligned with common Symfony layouts (Bootstrap 3–5, Foundation, Tailwind 2, table layout).
- Automatic prepending of bundle form themes via `PrependExtensionInterface` when Twig is configured.
- Twig function `nowo_tiptap_editor_asset_path()` for published assets after `assets:install`.
- Frontend: Vite-built IIFE bundle (`Resources/public/tiptap-editor.js`), Stimulus-style widget mounting, optional toolbar and extension recipes.
- Development workflow: Docker, Makefile, PHPUnit, PHPStan, PHP-CS-Fixer, Vitest on shared TS utilities.
- Demos: Symfony 7 and 8 sample apps under `demo/` (FrankenPHP).

[Unreleased]: https://github.com/nowo-tech/TiptapEditorBundle/compare/v1.10.2...HEAD
[1.3.8]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.3.8
[1.2.3]: https://github.com/nowo-tech/TiptapEditorBundle/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/nowo-tech/TiptapEditorBundle/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/nowo-tech/TiptapEditorBundle/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.2.0
[1.1.2]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.1.2
[1.1.1]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.1.1
[1.1.0]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.1.0
[1.0.7]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.0.7
[1.0.6]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.0.6
[1.0.5]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.0.5
[1.0.4]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.0.4
[1.0.3]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.0.3
[1.0.2]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.0.2
[1.0.1]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.0.1
[1.0.0]: https://github.com/nowo-tech/TiptapEditorBundle/releases/tag/v1.0.0
