# Upgrade guide

## Table of contents

- [From 1.3.7 to 1.3.8](#from-137-to-138)
- [From 1.3.6 to 1.3.7](#from-136-to-137)
- [Unreleased](#unreleased)
- [To 1.10.2](#to-1102)
- [To 1.10.1](#to-1101)
- [To 1.10.0](#to-1100)
- [To 1.9.0](#to-190)
- [To 1.8.0](#to-180)
- [To 1.7.2](#to-172)
- [To 1.7.1](#to-171)
- [To 1.7.0](#to-170)
- [To 1.6.0](#to-160)
- [To 1.5.2](#to-152)
- [To 1.5.1](#to-151)
- [To 1.5.0](#to-150)
- [To 1.4.0](#to-140)
- [To 1.3.11](#to-1311)
- [To 1.3.10](#to-1310)
- [To 1.3.9](#to-139)
- [To 1.3.6](#to-136)
- [To 1.3.5](#to-135)
- [To 1.3.4](#to-134)
- [To 1.3.3](#to-133)
- [To 1.3.2](#to-132)
- [To 1.3.1](#to-131)
- [To 1.3.0](#to-130)
  - [Twig Extra Bundle (REQ-TWIG-004)](#twig-extra-bundle-req-twig-004)
  - [Twig-CS-Fixer (maintainers)](#twig-cs-fixer-maintainers)
- [General](#general)
- [To 1.2.3](#to-123)
- [To 1.2.2](#to-122)
- [To 1.2.1](#to-121)
- [To 1.2.0](#to-120)
- [To 1.1.2](#to-112)
- [To 1.1.1](#to-111)
- [To 1.1.0](#to-110)
- [To 1.0.7](#to-107)
- [To 1.0.6](#to-106)
- [To 1.0.5](#to-105)
- [To 1.0.4](#to-104)
- [To 1.0.3](#to-103)
- [To 1.0.2](#to-102)
- [To 1.0.1](#to-101)
- [To 1.0.0](#to-100)
- [Future major versions (placeholder)](#future-major-versions-placeholder)

## From 1.3.7 to 1.3.8

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/tiptap-editor-bundle
```

**Maintainers / operators:** the bundle is documented as FrankenPHP worker-safe with kernel **not** reset ([`FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md)). If you inject a custom `html_sanitizer` service, keep it stateless (or implement `ResetInterface`).

## From 1.3.6 to 1.3.7

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## Unreleased

## To 1.10.2

From **1.10.1**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.10.1

From **1.10.0**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.10.0

From **1.9.0**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.9.0

From **1.8.0**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.8.0

From **1.7.2**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

Tiptap 3 inside the built `tiptap-editor.js`. No PHP, Twig, form option or data attribute changes:

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console assets:install
```

Act only if one of these applies:

- **Custom menu CSS:** the bubble / floating menus are no longer wrapped in tippy.js markup. Rules that target
  `.tippy-box`, `.tippy-content` or `[data-tippy-root]` no longer match; style `.tiptap-notion-bubble`,
  `.tiptap-notion-floating`, `.tiptap-example-bubble` or `.tiptap-example-floating` instead.
- **Stored HTML compared byte for byte:** table cells are saved without the default `colspan="1" rowspan="1"`, so a
  re-saved document can differ from the stored one while meaning the same.
- **Overridden translations:** the new key `tiptap_toolbar.task_checkbox` (for example `"Task: %task%"`, where
  `%task%` is the task text) names task-list checkboxes; add it to your own `NowoTiptapEditorBundle.*` files if you
  replace the bundle's.
- **Stylesheet turned off** (`nowo_tiptap_editor.stylesheet: false`): nothing changes, Tiptap still injects its base
  `<style>`. With the stylesheet linked (the default), that `<style>` is gone and its rules ship in
  `tiptap-editor.css`; a strict `style-src` policy no longer needs an exception for it.
- **Code that reaches the Tiptap instance** (for example `element.querySelector('.ProseMirror').editor`, which is not a
  bundle API): it is now a Tiptap 3 `Editor`; see Tiptap's v2 to v3 upgrade guide (for example
  `setContent(html, { emitUpdate })`).

Content Security Policy: the bubble and floating menus need no new allowance. Floating UI positions them through the
CSSOM (`element.style`), which `style-src` does not restrict, and tippy.js is gone.

## To 1.7.2

From **1.7.1**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

From **1.7.1**: no change needed. The sanitizer (and the editor) now rewrite link `rel` values: known link types
(`nofollow`, `ugc`, `sponsored`, `noopener`, `noreferrer`, …) are kept, `opener` and unknown tokens are dropped, and
every link with a `target` gets `noopener noreferrer`. Stored HTML is rewritten the next time it goes through the
sanitizer (form submit or your own `sanitize()` call); sanitize stored values again if you render old HTML without it.

## To 1.7.1

From **1.7.0**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.7.0

From **1.6.0**:

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console assets:install public
```

`assets:install` publishes the new `tiptap-editor.css` (and the rebuilt `tiptap-editor.js`).

- **Styles:** the widget links `/bundles/nowotiptapeditor/tiptap-editor.css` (with the request attribute `csp_nonce` as `nonce`, when set) instead of printing an inline `<style>`. Nothing to do unless you load the styles yourself: then set `nowo_tiptap_editor.stylesheet: false` and add `<link rel="stylesheet" href="{{ asset(nowo_tiptap_editor_asset_path('tiptap-editor.css'), nowo_tiptap_editor_asset_package()) }}">` to your layout (or keep your own copy of the rules). Copies of the 1.6 inline rules in your app can be dropped.
- **Overridden `tiptap_editor_widget` blocks:** the stylesheet link, the toolbar labels and the icon hook are printed by the 1.7 block, so a copy of the 1.6 block does not link `tiptap-editor.css` and keeps its inline `<style>` (blocked by a strict CSP). Replace the copy with the 1.7 block (the textarea is hidden with `hidden` + `.tiptap-editor-hidden-input`, the mount has no `style="min-height: …"`: the script sets it), or keep the copy with its `<style>` and set `stylesheet: false`.
- **Placeholder:** the default key `tiptap_placeholder` is translated in `NowoTiptapEditorBundle` whatever the field's `translation_domain`: an app copy of `tiptap_placeholder` in another domain (e.g. the parent form's) is no longer read — override it in `translations/NowoTiptapEditorBundle.<locale>.yaml`.
- **Toolbar:** buttons now carry `aria-label` / `title` from `tiptap_toolbar.*` (override them like any bundle key). To show icons set `toolbar_display: icon` on a profile (or the field option); to use your icon set, override the block `tiptap_editor_toolbar_icons` in your form theme:

  ```twig
  {% use '@NowoTiptapEditorBundle/Form/tiptap_editor_theme.html.twig' %}
  {% block tiptap_editor_toolbar_icons %}
      {% for command, icon in {bold: 'tabler:bold', italic: 'tabler:italic', link: 'tabler:link'} %}
          <template data-tiptap-icon="{{ command }}">{{ ux_icon(icon) }}</template>
      {% endfor %}
  {% endblock %}
  ```

## To 1.6.0

From **1.5.2**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

From **1.5.2**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

No change is required: the upload and suggestion hooks are off until a form sets `upload_url` / `suggestions`. If you
override `tiptap_editor_widget`, copy the new `data-tiptap-upload-*` and `data-tiptap-suggestions-*` attributes from
`tiptap_editor_theme.html.twig`. The host endpoints decide who may upload and which candidates a user may see.

## To 1.5.2

From **1.5.1**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.5.1

From **1.5.0**:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.5.0

From **1.4.0** — html_sanitizer documented; Symfony >=7.4; vitest 4.

```bash
composer update nowo-tech/tiptap-editor-bundle
```

- **Symfony 7.4+ required** (`^7.4 || ^8.0`). Apps on Symfony 6.4 or 7.0–7.3 stay on 1.4.x until they upgrade Symfony.

## To 1.4.0

From **1.3.11** — security: allowlist sanitizer rebuilt on symfony/html-sanitizer, embed URLs validated, translated prompts.

```bash
composer update nowo-tech/tiptap-editor-bundle
```

- **Sanitizer (`html_sanitizer: allowlist`)**: stricter output. Unknown attributes (event handlers, `srcdoc`, `id`, arbitrary `data-*`, `style` other than `text-align: …`) are removed, `javascript:`/`data:` URLs are dropped, and unknown elements are removed (formatting wrappers such as `<section>`, `<label>` or `<font>` are unwrapped, keeping their text). Iframes need an https `src` on the YouTube/Vimeo allowlist; register your own `AllowlistTiptapHtmlSanitizer` service with a custom host list if you embed other providers. Content is re-sanitized only when the form is submitted again.
- **Embed iframes in the editor**: only `https://` URLs are accepted (existing non-https iframes are dropped when loaded into the editor).
- If you override the `tiptap_editor_widget` block, add the `data-tiptap-prompt-*-value` attributes to get translated prompts (English fallback otherwise).

## To 1.3.11

From **1.3.10** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/tiptap-editor-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.3.10

From **1.3.9** — dependency refresh only. No breaking changes. No application upgrade steps.

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.3.9

From **1.3.8** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

## To 1.3.6

From **1.3.5** — If production uses `html_sanitizer: allowlist` (Flex recipe `when@prod`, **not** applied automatically to YAML you already copied), submitted HTML is **lossy**.

**Kept tags:** `p`, `br`, `strong`, `b`, `em`, `i`, `u`, `s`, `del`, `h1`–`h6`, `ul`, `ol`, `li`, `blockquote`, `code`, `pre`, `a`, `img`, `table`, `thead`, `tbody`, `tr`, `th`, `td`, `caption`, `hr`, `span`, `div`, `figure`, `figcaption`, `sub`, `sup`, `mark`, `iframe` (YouTube / Vimeo hosts only).

**Stripped:** `<script>`, event handlers, `javascript:` URLs, unknown tags, iframes from other hosts.

1. Re-copying or merging the Flex recipe into an existing app **enables** the sanitizer in `prod` even if you previously had none — review stored HTML after the first prod deploy.
2. If the allowlist still drops markup you need, set `html_sanitizer` to your own service id implementing `TiptapHtmlSanitizerInterface` (do not disable sanitization for untrusted UGC).
3. Trusted-staff-only editors may keep `html_sanitizer` unset (PHP default) — document that choice.

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console cache:clear --env=prod
```

## To 1.3.5

From **1.3.4** — No application upgrade steps (SECURITY re-audit docs only).

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.3.4

From **1.3.3** — Review shipped Flex recipe prod `nowo_tiptap_editor.yaml` sanitizer defaults.

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.3.3

From **1.3.2** — No application upgrade steps. Documentation-only release.

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.3.2

From **1.3.1** — Review production HTML sanitization. Shipped demo prod config enables `html_sanitizer: allowlist`. Host apps should mirror this in `config/packages/prod/nowo_tiptap_editor.yaml` when rendering untrusted editor HTML.

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console cache:clear
```

## To 1.3.1

From **1.3.0** — No application upgrade steps. **Demos only:** Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`). Shipped demos are Symfony 8 only (Symfony 6/7 demo apps removed).

```bash
composer update nowo-tech/tiptap-editor-bundle
```

## To 1.3.0

From **1.2.3** — Adds required Twig Extra (REQ-TWIG-004) and Twig-CS-Fixer. Register TwigExtraBundle if Flex did not.

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console cache:clear
```

### Twig Extra Bundle (REQ-TWIG-004)

Hosts that render this bundle's Twig templates must install:

```bash
composer require twig/extra-bundle twig/string-extra
```

and enable `Twig\Extra\TwigExtraBundle\TwigExtraBundle`. Flex recipes usually register it automatically.

### Twig-CS-Fixer (maintainers)

Package maintainers: `composer twig:lint` / `composer twig:fix` use `.twig-cs-fixer.php` over `src/` (and `templates/` when present).

## General

- Follow [`CHANGELOG.md`](CHANGELOG.md) for each release.
- Pin versions in `composer.json` (e.g. `^1.0`) instead of relying only on `dev-main` for production apps.
- After upgrading, run `php bin/console cache:clear` and `php bin/console assets:install public` so Twig and published bundle assets stay in sync.

## To 1.2.3

Demo / FrankenPHP reliability only (entrypoint waits for Composer vendor; Makefile waits for `php` exec). **No bundle API or config migration.**

```bash
composer require nowo-tech/tiptap-editor-bundle:^1.2.3
```

Hosts already on **1.2.2** need no application changes. Local demos benefit from a clean `make -C demo/symfony8 up` / `make demo-smoke`.

## To 1.2.2

Documentation polish for Twig form-theme overrides (REQ-TWIG-001 freeze rule). **No config or API migration.**

```bash
composer require nowo-tech/tiptap-editor-bundle:^1.2.2
```

See [USAGE.md — Overriding templates](USAGE.md#overriding-templates-req-twig-001). Hosts already on **1.2.1** need no application changes.

## To 1.2.1

`nowo_tiptap_editor_asset_path()` now returns a **relative filename** (e.g. `tiptap-editor.js`). Update layouts to pass the package name:

```twig
{# Before #}
<script src="{{ asset(nowo_tiptap_editor_asset_path('tiptap-editor.js')) }}"></script>

{# After #}
<script src="{{ asset(nowo_tiptap_editor_asset_path('tiptap-editor.js'), nowo_tiptap_editor_asset_package()) }}"></script>
```

The Symfony asset package **`nowo_tiptap_editor`** is registered automatically (`base_path` `/bundles/nowotiptapeditor`). Requires **`symfony/asset`** (now a hard Composer dependency).

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console cache:clear
php bin/console assets:install public
```

## To 1.2.0

YAML keys **`default_config`** / **`configs`** were renamed to **`default_profile`** / **`profiles`** (AuditKit-style). Prefer the new names in app config. Legacy keys are still accepted via `beforeNormalization` when the new keys are absent. Container parameters `nowo_tiptap_editor.default_config` / `nowo_tiptap_editor.configs` remain as aliases of the new parameters. The form option key **`config`** is unchanged. **No published JS changes.**

Bump with:

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console cache:clear
```

Optional: rename keys in `config/packages/nowo_tiptap_editor.yaml` (and any Flex `reference.php` stubs) to the new names. See [`CONFIGURATION.md`](CONFIGURATION.md).

## To 1.1.2

No YAML or PHP form API changes versus **1.1.1**. Bump with:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

No upgrade steps beyond routine dependency update.

**Contributors / maintainers:** install git hooks once per clone (`make setup-hooks`). Commit messages must not include Cursor `Co-authored-by` trailers (**REQ-GIT-001**); see [`GITHUB_CI.md`](GITHUB_CI.md) and [`CONTRIBUTING.md`](CONTRIBUTING.md). Demo locks include Twig Inspector **1.0.36**.

## To 1.1.1

No YAML or PHP form API changes versus **1.1.0**. Bump with:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

No upgrade steps beyond routine dependency update.

**Maintainers / demos only:** Cursor rules and `.gitignore` updates; demo locks aligned with **1.1.0** and Twig Inspector **1.0.35**. Not part of the Packagist archive.

## To 1.1.0

No PHP form type or YAML configuration changes versus **1.0.7**. Bump and refresh published JS:

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console assets:install public
```

**JavaScript / UX**

- **`notion`** variant (YAML profile or form `config`): bubble and floating menus for inline formatting and inserts (link, image, embed iframe, bullet list). **Ctrl/Cmd+K** opens the link dialog.
- **Embed iframes:** existing HTML with `<iframe src="…">` round-trips through the editor; use the floating **Embed** action or double-click an iframe to change its URL.
- **Images:** double-click an image to edit its `src` (same prompt as the toolbar image action).

**Translations:** bundle ships **`tiptap_placeholder`** in **de**, **en**, **es**, **fr**, **it**, **nl**, **pt**. Override via your app `translations/NowoTiptapEditorBundle.<locale>.yaml` as before (see [`CONFIGURATION.md`](CONFIGURATION.md#translation-overrides)).

**Demos only:** Docker images install PHP `intl`. Spec Kit files under `.specify/` and `specs/` are maintainer tooling — not part of the Packagist archive.

## To 1.0.7

No YAML or PHP form API changes versus **1.0.6**. Bump with:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

No upgrade steps beyond routine dependency update.

**Maintainers only:** demo **`config/reference.php`** files are Flex-generated without `declare(strict_types=1);` and are excluded from PHP-CS-Fixer so CI `cs-check` stays green after lock updates.

## To 1.0.6

No YAML or PHP form API changes versus **1.0.5**. Bump with:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

No upgrade steps beyond routine dependency update.

**Demos only:** Symfony 7/8 sample apps refreshed `composer.lock`, Symfony 7 gained Flex **`reference.php`** plus form/property-info recipes. See [`CHANGELOG.md`](CHANGELOG.md) for 1.0.6; **`cs-check`** stability for those stubs landed in **1.0.7**.

## To 1.0.5

No YAML or PHP form API changes versus **1.0.4**. Bump with:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

No asset reinstall required unless you ship bundle JS from `vendor/` and want to stay in sync with patch releases.

**Maintainers / demos only:** `make update-deps` and `make -C demo update-deps-all` refresh bundle and demo Composer dependencies via Docker one-off containers (see **REQ-MAKE-008** in [`SPEC-DRIVEN-DEVELOPMENT.md`](SPEC-DRIVEN-DEVELOPMENT.md)). Demo Symfony versions now target **7.4** and **8.1**; CI matrix documents supported Symfony lines.

## To 1.0.4

No YAML or PHP form API changes versus **1.0.3**. Bump and refresh published JS:

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console assets:install public
```

**JavaScript:** the bundle registers a **capture-phase** `submit` listener on `document` that syncs every Tiptap widget inside the submitting form. If you maintain a custom build or fork of `tiptap-editor.js`, port the same behaviour or call `window.NowoTiptapEditor.syncTiptapTextareasIn(formElement)` before serializing the form. Integrations that already called `sync` manually should not break; duplicate writes set the same HTML.

**Demos only:** Symfony 7/8 sample apps gained post-submit HTML previews; no impact on the Composer package archive (see `composer.json` `archive.exclude`).

## To 1.0.3

No YAML or PHP API changes versus **1.0.2**. Rebuild or reinstall published assets if you ship the bundle JS from `vendor/`:

```bash
composer update nowo-tech/tiptap-editor-bundle
php bin/console assets:install public
```

**Markup / CSS:** the widget host is `<nowo-tiptap-editor class="tiptap-editor-widget …">` instead of `<div>`. Prefer `.tiptap-editor-widget` in selectors; if you used `div.tiptap-editor-widget`, use `nowo-tiptap-editor.tiptap-editor-widget` or drop the element qualifier.

**Demos (`demo/symfony8`):** `make up` follows the canonical startup messages and ends with `Demo started at: http://localhost:<PORT>` (see [`CHANGELOG.md`](CHANGELOG.md) for 1.0.3).

## To 1.0.2

No YAML, PHP API, or asset filename changes versus **1.0.1**. Bump with:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

No upgrade steps beyond routine dependency update.

## To 1.0.1

No YAML, PHP API, or asset filename changes versus **1.0.0**. Bump with:

```bash
composer update nowo-tech/tiptap-editor-bundle
```

Re-run `php bin/console assets:install public` if you publish bundle assets into `public/` (optional if nothing else changed).

## To 1.0.0

This is the **first tagged stable release**. There is no prior semver migration path within this repository.

- **Composer**: `composer require nowo-tech/tiptap-editor-bundle:^1.0`
- **Configuration**: prefer explicit **`profiles`** + **`default_profile`** (see [`CONFIGURATION.md`](CONFIGURATION.md)). Legacy keys `default_config` / `configs` and **flat** YAML under `nowo_tiptap_editor` are still accepted and normalized into a single default profile.
- **Bootstrap**: ensure your layout loads the bundle script once per page:

  ```twig
  <script src="{{ asset(nowo_tiptap_editor_asset_path('tiptap-editor.js'), nowo_tiptap_editor_asset_package()) }}"></script>
  ```

## Future major versions (placeholder)

When `2.0.0` exists, this section will document breaking changes (constructor/DI, YAML keys, removed options, asset filenames).
