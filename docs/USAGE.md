# Usage

## Table of contents

- [Form type](#form-type)
  - [Upload and suggestion hooks (1.6)](#upload-and-suggestion-hooks-16)
- [Frontend script](#frontend-script)
  - [Optional global API](#optional-global-api)
- [Toolbar and variants](#toolbar-and-variants)
- [Examples hub parity](#examples-hub-parity)
- [Overriding templates (REQ-TWIG-001)](#overriding-templates-req-twig-001)
- [Using it from a DDD / hexagonal application](#using-it-from-a-ddd--hexagonal-application)
- [Scrollbars](#scrollbars)
- [Browser console](#browser-console)

## Form type

```php
use Nowo\TiptapEditorBundle\Form\TiptapEditorType;
use Nowo\TiptapEditorBundle\TiptapExample;

$builder->add('body', TiptapEditorType::class, [
    'label' => 'Content',
    // Optional: pick a YAML profile from nowo_tiptap_editor.profiles
    'config' => 'simple',
    // Optional: load extra extensions (tables, tasks, code blocks, …)
    'example' => TiptapExample::Tables,
    // Optional overrides (defaults come from the profile)
    'toolbar' => true,
    'min_height' => '320px',
    'theme' => 'light',
    'placeholder' => 'tiptap_placeholder', // key in NowoTiptapEditorBundle translations
]);
```

Submitted data is an **HTML string** (store in `TEXT` / `LONGTEXT` / similar).

### Upload and suggestion hooks (1.6)

```php
$builder->add('body', TiptapEditorType::class, [
    // Drop / paste files: POST multipart "file" + header X-CSRF-Token; answer 2xx {"url", "name", "image"}
    // or 4xx {"error": "<reason>"} (announced to the user).
    'upload_url'        => $urlGenerator->generate('app_upload', ['id' => $page->getId()]),
    'upload_csrf_token' => $csrfTokenManager->getToken('upload_' . $page->getId())->getValue(),
    // Candidates: GET <url>?q=<query> answering [{"id", "label", "hint"?, "token"}]; the token is inserted as text.
    'suggestions' => [
        ['trigger' => '@', 'url' => '/mentions/candidates'],
        ['trigger' => '#doc', 'url' => '/pages/candidates'],
    ],
]);
```

The endpoints are the host's: authorize the upload and return only candidates the user may see. The editor inserts
the upload answer's `url` as an image `src` / link `href` and its `name` as text without further checks (any valid
http(s) or relative URL), so the endpoint must return a URL it built itself (e.g. its own download route) and a
sanitized name; the host's HTML sanitizer still runs on save. Candidate tokens are inserted as plain text.

**Forms (REQ-TWIG-003 / REQ-TWIG-005):** host pages and the demo render the form that contains this field only through a PHP Form Type and the Twig form helpers, with the rendered-aware child loop:

```twig
{{ form_start(form) }}
    {% for child in form %}
        {% if not child.rendered %}
            {{ form_row(child) }}
        {% endif %}
    {% endfor %}
    <button type="submit">Save</button>
{{ form_end(form) }}
```

Hosts and demos must not reintroduce raw `<form>` / `<input>` / `<textarea>` / `<select>` markup; `make check-no-raw-html-form` (part of `make release-check`) fails when bundle or demo Twig contains them.

## Frontend script

Include the compiled widget **after** your layout loads (once per page):

```twig
<script src="{{ asset(nowo_tiptap_editor_asset_path('tiptap-editor.js'), nowo_tiptap_editor_asset_package()) }}"></script>
```

The script finds `[data-tiptap-root="1"]` and `<nowo-tiptap-editor>` nodes (including fragments attached later) and mounts Tiptap. The form field remains a real `<textarea>` in the light DOM so Symfony receives HTML on submit as before.

On each **`submit`** (capture phase), the bundle syncs **every** mounted editor under the submitting `<form>` into its hidden textarea so the POST body reflects the latest document (in addition to syncing on editor `update`). If you build forms without a native submit event, call `window.NowoTiptapEditor.syncTiptapTextareasIn(formElement)` before reading or sending field values.

The `<nowo-tiptap-editor>` host uses the **custom elements** lifecycle (`connectedCallback` / `disconnectedCallback`) so the editor boots when the node is inserted into the document (e.g. Turbo, modals, or content prefetched in a background panel) and is destroyed when the host is removed.

### Optional global API

`window.NowoTiptapEditor` exposes helpers such as `initTiptapRoot`, `destroyTiptapRoot`, **`syncTiptapTextareasIn`**, `runInit`, and `runInitAndObserve` for custom integrations.

## Toolbar and variants

When the resolved `toolbar` option is `true`, the bundle renders a compact bar (bold, italic, lists, undo/redo, etc.). The **`variant`** from the active YAML profile controls layout/CSS presets (`simple`, `notion`, `agent`, `headless`, …).

**`notion` variant:** bubble menu on text selection (formatting + link) and a floating **Insert** menu on empty paragraphs (link, image, embed iframe, bullet list). **Ctrl/Cmd+K** opens the link prompt. Double-click an **image** or **iframe** to edit its URL. Embed iframes in saved HTML are preserved when the document is loaded back into the editor (only `https://` embed URLs are accepted). Prompt labels are translated via the `NowoTiptapEditorBundle` domain (`tiptap_prompt_*` keys).

## Examples hub parity

Optional `example` values mirror categories from the [Tiptap examples docs](https://tiptap.dev/docs/examples) (open-source extensions bundled in this package’s build). Not every upstream demo has a 1:1 equivalent in PHP — see bundle demos under `demo/` for live routes.

## Overriding templates (REQ-TWIG-001)

The bundle registers the Twig namespace **`@NowoTiptapEditorBundle/`**. Application files under **`templates/bundles/NowoTiptapEditorBundle/`** **always win** over the copies inside the package (`TwigPathsPass` adds the bundle views path after application paths so your copies are tried first).

**Freeze rule:** a full-file override hides vendor updates for that `<subpath>` until you delete or manually merge it. Prefer selecting the matching form theme via **`nowo_tiptap_editor` profile `form_theme`** (see [CONFIGURATION.md](CONFIGURATION.md#top-level)) and only override the one theme file you customise.

**Procedure**

1. Identify the `<subpath>` from the table below (path relative to `src/Resources/views/`).
2. Create in your application: `templates/bundles/NowoTiptapEditorBundle/<subpath>` (same relative path and filename).
3. Clear the cache in dev if needed: `php bin/console cache:clear`.

Example — override the default form theme:

```text
templates/bundles/NowoTiptapEditorBundle/Form/tiptap_editor_theme.html.twig
```

Logical names look like `@NowoTiptapEditorBundle/Form/tiptap_editor_theme.html.twig`.

Shipped form themes wrap the widget in a **`<nowo-tiptap-editor>`** custom element (light DOM: the `<textarea>` stays a normal form control). Overrides should keep the `data-tiptap-*` contract expected by `tiptap-editor.js` unless you replace the mounting script.

**Overridable templates**

| Subpath | Purpose |
| --- | --- |
| `Form/tiptap_editor_theme.html.twig` | Default form theme (`form_div_layout`) |
| `Form/tiptap_editor_theme_table.html.twig` | Table form layout |
| `Form/tiptap_editor_theme_bootstrap3.html.twig` | Bootstrap 3 |
| `Form/tiptap_editor_theme_bootstrap3_horizontal.html.twig` | Bootstrap 3 horizontal |
| `Form/tiptap_editor_theme_bootstrap4.html.twig` | Bootstrap 4 |
| `Form/tiptap_editor_theme_bootstrap4_horizontal.html.twig` | Bootstrap 4 horizontal |
| `Form/tiptap_editor_theme_bootstrap5.html.twig` | Bootstrap 5 |
| `Form/tiptap_editor_theme_bootstrap5_horizontal.html.twig` | Bootstrap 5 horizontal |
| `Form/tiptap_editor_theme_foundation5.html.twig` | Foundation 5 |
| `Form/tiptap_editor_theme_foundation6.html.twig` | Foundation 6 |
| `Form/tiptap_editor_theme_tailwind2.html.twig` | Tailwind 2 |

Pick the row that matches the profile `form_theme` (or your app `twig.form_themes`). See also Symfony’s [How to Override Templates](https://symfony.com/doc/current/bundles/override.html).

## Using it from a DDD / hexagonal application

TiptapEditorBundle is a **presentation-layer** component: a form type (`TiptapEditorType`), its assets and an optional
HTML sanitizer. It has no entities, no persistence, no events and no Doctrine dependency.

- **Model value:** an HTML `string`. Bind the field to a command / DTO property (`public string $body = ''`) and let your
  application service build the domain object from it.
- **Uploads and mentions:** `upload_url` and `suggestions` point at your own controllers. Those controllers are adapters:
  authorise, call your application service, and answer the JSON contract described in
  [Upload and suggestion hooks](#upload-and-suggestion-hooks-16).
- **Sanitizing:** `TiptapHtmlSanitizerInterface::sanitize(string $html): string` is the port. Set
  `nowo_tiptap_editor.html_sanitizer: allowlist` (or your own service id) to sanitize on form submit. To cover every entry
  point (forms, API, imports), call the sanitizer in your application service as well:

```php
use Nowo\TiptapEditorBundle\Security\AllowlistTiptapHtmlSanitizer;

final readonly class PublishArticleHandler
{
    public function __construct(private AllowlistTiptapHtmlSanitizer $sanitizer, private ArticleRepository $articles) {}

    public function __invoke(PublishArticle $command): void
    {
        $this->articles->save(Article::publish($command->title, $this->sanitizer->sanitize($command->body)));
    }
}
```

Known limitations:

- `TiptapHtmlSanitizerInterface` is only aliased when `html_sanitizer` is configured. With the default (off), inject
  `AllowlistTiptapHtmlSanitizer` by class, as above, or set `html_sanitizer`.
- The form transformer only sanitizes form submissions. Content from other entry points is your application's
  responsibility.

## Scrollbars

Scrollable areas of this bundle (the toolbar strip and the suggestion list) use the same thin scrollbar as UiKit: 6px wide, thumb in the text colour at
28 % (45 % on hover), transparent track, no arrow buttons. Hosts restyle them **only** through the shared tokens
`--nowo-ui-scrollbar-size`, `--nowo-ui-scrollbar-thumb`, `--nowo-ui-scrollbar-thumb-hover` and
`--nowo-ui-scrollbar-track`; each has a fallback, so nothing is needed without UiKit. Do not set `scrollbar-width` or
`scrollbar-color` on these elements: on Chromium 121+ they disable the `::-webkit-scrollbar` rules (the standard
properties are only applied by the bundle where `::-webkit-scrollbar` is unsupported).

## Browser console

The bundle's script logs one line when it loads (`📦 [tiptap-editor] script loaded, build: 2026-11-23 14:05 UTC`) so a developer can tell which build a page runs. To silence it, set `<html data-nowo-console="quiet">` or `globalThis.NOWO_CONSOLE = 'quiet'` before the script loads; nothing is printed then. The default is unchanged.
