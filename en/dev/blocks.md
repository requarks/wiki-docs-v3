---
title: Custom Blocks
description: Create your own content blocks
published: true
date: '2027-01-01T20:06:48.720Z'
tags:
  - dev
editor: markdown
dateCreated: '2026-09-19T03:07:35.984Z'
---

# Overview

Write your own custom content blocks for use in your personal wiki, your organization or to be shared with the community.
Content blocks are built using web standards and offer infinite flexibility.

# Getting Started

::block-steps
1. Clone the [repository](https://github.com/requarks/wiki)
    > [!IMPORTANT] Requirements
    > Either open the project inside the [devcontainer](/dev)
    > **or** install **Node.js 26.x or later** on your system
2. Open the `blocks` directory.
3. Run `npm ci` to install dependencies.
4. Create a new directory named `block-xyz` *(where `xyz` is the name of your custom block)*.
5. Inside this new directory, create a file named `component.js`.
6. Use one of the base templates below to write your block.
::

# Base Templates

:::block-tabs
::block-tab{label="Minimal Example" header="2"}
```js title=component.js
import { css, html, LitElement } from 'lit'

export class BlockExampleElement extends LitElement {
  /**
   * Read out of this file's AST at build time, so every value has to be a plain literal.
   *
   * `props` are the attributes an author may set: the picker builds its form from them, and anything
   * NOT listed here is stripped out of the page when it is saved.
   */
  static definition = {
    block: 'example',
    version: '1.0.0',
    name: 'Example',
    description: 'A minimal block.',
    icon: 'plugin',
    props: [
      {
        name: 'title',
        type: 'string',
        label: 'Title',
        default: ''
      }
    ]
  }

  static get styles() {
    return css`
      /* -> Custom elements are inline by default, which is almost never what a block wants */
      :host {
        display: block;
      }

      /*
        The block's bottom margin goes on an element inside the shadow root, never on :host -- the app
        resets the margin on every element, and a page rule beats a :host rule whatever its
        specificity.
      */
      .box {
        margin-bottom: 16px;
      }
    `
  }

  static get properties() {
    return {
      title: { type: String }
    }
  }

  constructor() {
    super()
    this.title = ''
  }

  render() {
    return html`
      <div class="box">
        ${this.title ? html`<h3>${this.title}</h3>` : null}
        <!-- -> Where the body the author wrote between the block's opening and closing lines lands -->
        <slot></slot>
      </div>
    `
  }
}

window.customElements.define('block-example', BlockExampleElement)
```
::

::block-tab{label="Full Annotated Example" header="2"}
```js title=component.js
/**
 * A starting point for a block of your own.
 *
 * **The key is the identity, and three names have to agree**: the directory `block-example`, the
 * `block: 'example'` in the definition, and the element `<block-example>`. The packager refuses a
 * mismatch, since everything else is derived from that one word — so renaming the block is a matter
 * of replacing `example` and `Example` throughout, the element's name and this class's included.
 *
 * A block is a Lit component in a shadow root, which is what keeps the page's stylesheet out of it
 * and its own styles off the page. It loads only once its tag turns up in a page, so pulling in a
 * heavy library is fine — nobody who is not reading a page that uses it ever downloads it.
 *
 * Nothing here is required beyond `static definition` and `render()`. Delete the rest as you go.
 */

import { css, html, LitElement } from 'lit'
import { unsafeSVG } from 'lit/directives/unsafe-svg.js'

// Resolves an Iconify reference (`mdi:home`) to inline SVG, from this instance's own `/_icons` —
// never from Iconify itself, so a wiki that is offline still draws the icons it has been asked for
// before. `iconImageUrl` picks off an `img:` reference, which names a file rather than an icon.
// Only needed by a block that shows an icon the author picked.
import { fetchIcon, iconImageUrl } from '../shared/icons.js'

// Keeps a `dark` attribute on this element in step with the app's theme — see STYLES below. Always
// this, never `:host-context()`: only Chromium ever shipped that selector, so elsewhere a block
// silently stayed light on a dark page.
import { DarkMode } from '../shared/theme.js'

/**
 * Reads a boolean prop the way the editor writes it.
 *
 * A switch turned off is written in the page as `showBorder="false"`, and Lit's own Boolean type reads
 * any string at all as true, that one included. Needed by every boolean prop that defaults to true.
 */
const boolean = {
  converter: {
    fromAttribute: (value) => value !== null && value !== 'false',
    toAttribute: (value) => (value ? 'true' : null)
  }
}

/**
 * Block Example
 */
export class BlockExampleElement extends LitElement {
  /**
   * ── DEFINITION ────────────────────────────────────────────────────────────────────────────────
   *
   * Metadata for the admin area and the editor's block picker. It is read out of this file's AST at
   * build time — the component itself cannot be imported outside a browser — and collected into the
   * manifest, or into the package.
   *
   * **Values must be plain literals.** No imports, no computed keys, no template interpolation; a
   * backtick string with nothing in it is fine and is the readable way to write a multi-line
   * template. Anything else fails the build.
   */
  static definition = {
    /** The key. Must match this directory's name, minus `block-`. Lowercase, digits and dashes. */
    block: 'example',

    /** Version of the content block. Must be semver format. */
    version: '1.0.0',

    /** What the admin area and the picker call it. */
    name: 'Example',

    /** One line, shown under the name in both places. */
    description: 'A starting point for a block of your own.',

    /**
     * An icon name from the app's bundled `ultraviolet-*` set, drawn in the editor's picker.
     * A block installed from a package always shows the generic `plugin` icon instead, since a
     * package cannot bring an icon with it — so this only matters for a block shipping with the wiki.
     */
    icon: 'plugin',

    /**
     * Whether the content block is used inline or on multiple lines as a block.
     */
    // inline: true,

    /**
     * Whether the block's body is always page content, edited in place in the Visual editor,
     * even when it is empty or a single code block.
     */
    // container: true,

    /**
     * What the editor writes BETWEEN the opening and closing lines when inserting the block — the
     * starter body, for a block that takes content. Leave it out for one that does not.
     */
    template: 'Your content here.',

    /**
     * The same starter body written in AsciiDoc, for a template that spells STRUCTURE — nested
     * blocks, or a list with paragraphs hanging off its items — since AsciiDoc writes both
     * differently. Almost every block leaves this out, and leaving it out is a complete answer: a
     * body that is one fenced source is rewritten mechanically, and plain prose reads the same in
     * both syntaxes.
     */
    // asciidocTemplate: '...',

    /**
     * Names an editor for the block's BODY, which the markdown editor then offers as an
     * "Edit Content" lens beside "Edit Block Parameters". For a body that is a fenced source the
     * props form has nothing to say about — a diagram, a drawing. Most blocks name none.
     */
    // contentEditor: 'code',

    /**
     * Whether the body `contentEditor` edits is drawn (`canvas`: folded away in the source editors,
     * editor opened as soon as the block is inserted) or read (`text`: left as it is). Leave it out
     * unless the default is wrong: `text` for the `code` editor, `canvas` for any other.
     */
    // contentBody: 'text',

    /**
     * Hosts the block loads from, added to the Content-Security-Policy of every site that has it
     * switched on — by fetch directive, up to 20 sources each. Only `https://` and `wss://` origins
     * are kept, plus `{{origin:prop}}`: the origin of the URL in that prop, as the site sets it.
     * Leave it out for a block that loads nothing from another host.
     */
    // csp: {
    //   'img-src': ['https://images.example.com'],
    //   'frame-src': ['{{origin:server}}']
    // },

    /**
     * The authorable attributes, which the picker turns into a form and the server turns into the
     * sanitiser's allow list for this tag. **A prop that is not declared here is stripped out of the
     * page when it is saved**, so every attribute an author may set has to be in this list.
     *
     * Eight types: `string`, `number`, `boolean`, `select`, `icon` (a string holding an Iconify
     * reference, offered with the app's icon picker), and `file`, `page` and `folder` (the address of
     * a file, or the path of a page or folder, offered with the File Manager).
     *
     * `default` is worth stating even where it repeats the constructor: it is what the editor treats
     * as "unset", so a field put back to its default writes nothing into the page.
     */
    props: [
      {
        name: 'title',
        type: 'string',
        label: 'Title',
        hint: 'Heading shown above the content. Leave empty for none.',
        default: ''
      },
      {
        name: 'count',
        type: 'number',
        label: 'Count',
        hint: 'How many times to say it.',
        default: 1
      },
      {
        name: 'showBorder',
        type: 'boolean',
        label: 'Show Border',
        hint: 'Draw a border around the block.',
        default: true
      },
      {
        name: 'tone',
        type: 'select',
        label: 'Tone',
        // -> Plain strings where the value IS the wording. Use `{ label, value }` where they differ:
        //    `{ label: 'Heading 3', value: '3' }`.
        options: ['neutral', 'info', 'warning'],
        default: 'neutral'
      },
      {
        name: 'icon',
        type: 'icon',
        label: 'Icon',
        hint: 'Drawn to the left of the title.',
        default: ''
      }
      // -> A few more, to copy from. Each one you keep also needs an entry in `properties` below.
      // {
      //   name: 'src',
      //   type: 'file',
      //   label: 'Document',
      //   // -> What can be picked in the File Manager. Any file when left out.
      //   accept: 'application/pdf',
      //   // -> The block cannot be inserted until this is filled in
      //   required: true
      // },
      // {
      //   name: 'server',
      //   type: 'string',
      //   label: 'Server',
      //   // -> An address that is not one of the wiki's files: has its scheme checked on save
      //   url: true,
      //   default: 'https://example.com'
      // },
      // {
      //   name: 'path',
      //   type: 'page',
      //   label: 'Page',
      //   // -> The prop that receives the locale of the page that was picked
      //   localeProp: 'locale',
      //   default: ''
      // },
      // {
      //   name: 'locale',
      //   type: 'string',
      //   label: 'Locale',
      //   hint: "This page's own locale when empty.",
      //   default: ''
      // }
    ]
  }

  /**
   * ── STYLES ────────────────────────────────────────────────────────────────────────────────────
   *
   * Scoped to this shadow root, so class names cannot collide with the page or with another block.
   * Nothing from the article's stylesheet reaches in here either — which is the point, and also why
   * a block has to draw everything it needs.
   */
  static get styles() {
    return css`
      /* -> Custom elements are inline by default, which is almost never what a block wants */
      :host {
        display: block;
      }

      /*
        Theme colours come from the app as CSS custom properties -- var(--q-primary) below. The
        --q- prefix is historical; they are declared in frontend/src/css/tailwind.css and rewritten
        at runtime for per-site theming, so a block reading them follows the wiki it is installed on.
        Always give a fallback: the block is also drawn in the editor's preview.
      */
      .box {
        padding: 16px 20px;
        border-radius: 6px;
        background-color: var(--example-bg);
        color: var(--example-fg);
      }
      .box.has-border {
        border: 1px solid var(--example-border);
      }

      /*
        The gap below a block lives on this element, not on :host.

        The app resets the margin on every element, and a rule in the page beats a :host rule in the
        shadow tree whatever its specificity -- so a margin set on the host is simply dropped. Set
        inside the shadow root it is out of that rule's reach, and collapses out through the host,
        which carries no padding or border of its own.
      */
      .box {
        margin-bottom: 16px;
      }

      .title {
        display: flex;
        align-items: center;
        gap: 8px;
        margin-bottom: 8px;
        font-weight: 500;
        color: var(--q-primary, #1976d2);
      }

      .title svg,
      .title img {
        width: 20px;
        height: 20px;
      }

      /*
        Dark mode. The DarkMode controller in the constructor puts a "dark" attribute on this element
        whenever the app is dark, and takes it off again -- so the two rules below are the whole of
        it, and the rest of the stylesheet never mentions the theme.

        Declaring the colours as custom properties in one place, rather than restating every rule
        under :host([dark]), is what keeps those two rules the only thing to keep in step.
      */
      :host {
        --example-bg: #f5f5f5;
        --example-fg: #424242;
        --example-border: #e0e0e0;
      }
      :host([dark]) {
        --example-bg: #161b22;
        --example-fg: rgba(255, 255, 255, 0.75);
        --example-border: rgba(255, 255, 255, 0.15);
      }

      /* -> A prop that changes appearance rather than content is a class, not a second render() */
      .box.tone-info {
        --example-border: #1976d2;
      }
      .box.tone-warning {
        --example-border: #f57c00;
      }
    `
  }

  /**
   * ── PROPERTIES ────────────────────────────────────────────────────────────────────────────────
   *
   * One entry per prop above, plus whatever internal state the block keeps. Lit re-renders when any
   * of them changes.
   *
   * Names are declared in camelCase and written in the page in camelCase, and Lit observes the
   * lowercased form (`showborder`) — which is the same attribute as far as HTML is concerned, so
   * there is nothing to configure. Don't set `attribute:` to work around it.
   *
   * `{ state: true }` marks a property as this block's own business: it is not an attribute, does not
   * appear in the page, and is where the results of a fetch or a click belong.
   */
  static get properties() {
    return {
      /** @type {string} */
      title: { type: String },
      /** @type {number} */
      count: { type: Number },
      /** @type {boolean} */
      showBorder: { type: Boolean, ...boolean },
      /** @type {string} */
      tone: { type: String },
      /** @type {string} */
      icon: { type: String },

      // Internal state
      _iconSvg: { state: true }
    }
  }

  constructor() {
    super()
    // -> Defaults, matching the definition's. An attribute the author did not write is absent from
    //    the markup entirely, so this is what the block is actually drawn with.
    this.title = ''
    this.count = 1
    this.showBorder = true
    this.tone = 'neutral'
    this.icon = ''
    this._iconSvg = ''

    // -> Puts `dark` on this element for the styles above to key off. A block that has to ACT on the
    //    change rather than restyle for it passes `{ onChange: (dark) => … }`, or reads
    //    `this._darkMode.isDark` at the moment it needs it — redrawing a library's canvas in its own
    //    dark theme, say.
    this._darkMode = new DarkMode(this)
  }

  /**
   * ── LIFECYCLE ─────────────────────────────────────────────────────────────────────────────────
   *
   * `connectedCallback` runs when the element enters the page, `disconnectedCallback` when it
   * leaves — anything started in the first has to be stopped in the second, since a reader moving
   * between pages is a router transition and this element is thrown away without a reload.
   *
   * `willUpdate(changed)` runs before each render, for work that depends on a prop: recomputing a
   * derived value, or kicking off a fetch when the prop it reads has actually changed. Guard on
   * `changed.has('...')` or it runs on every keystroke in the editor's preview.
   */
  connectedCallback() {
    super.connectedCallback()
    // this._timer = setInterval(() => this.requestUpdate(), 1000)
  }

  disconnectedCallback() {
    super.disconnectedCallback()
    // clearInterval(this._timer)
  }

  willUpdate(changed) {
    // -> Guarded, or this runs on every keystroke in the editor's preview
    if (changed.has('icon')) {
      // -> Resolving an icon is a fetch, so it lands in state and draws on the render after this
      //    one. `fetchIcon` answers '' for anything it cannot serve: a missing icon is a block
      //    without one, not a block that breaks.
      this._iconSvg = ''
      if (this.icon && !iconImageUrl(this.icon)) {
        fetchIcon(this.icon).then((svg) => {
          this._iconSvg = svg
        })
      }
    }
  }

  /** The chosen icon: an `<img>` for an `img:` reference, the fetched SVG for everything else. */
  _icon() {
    const image = iconImageUrl(this.icon)
    if (image) {
      return html`<img src="${image}" alt="" />`
    }
    // -> `unsafeSVG` because this markup is an SVG document, not a value. It came from this wiki's
    //    own icon endpoint; never reach for it with a string built out of a prop.
    return this._iconSvg ? unsafeSVG(this._iconSvg) : null
  }

  /**
   * ── RENDER ────────────────────────────────────────────────────────────────────────────────────
   *
   * Runs on every property change. Keep it a function of the properties and nothing else — no
   * reading the DOM, no side effects — and Lit patches only what actually differs.
   *
   * `<slot></slot>` is where the block's BODY goes, i.e. whatever the author wrote between the
   * opening and closing lines in the page. Leave it out for a block that takes no content.
   *
   * `unsafeHTML` and `unsafeSVG` exist and are almost always the wrong answer: a string built out of
   * a prop and inserted as markup is an injection, and the wiki's sanitiser never saw it. Interpolate
   * values as values — `${this.title}` escapes — and keep the unsafe directives for markup you
   * produced yourself, such as the SVG that came back from `fetchIcon` above.
   */
  render() {
    const classes = ['box', `tone-${this.tone}`, this.showBorder ? 'has-border' : ''].join(' ')

    return html`
      <div class="${classes}">
        ${
          this.title || this.icon
            ? html`<div class="title">${this._icon()}${this.title}</div>`
            : null
        }
        <div class="content">
          <slot></slot>
        </div>
        ${this.count > 1 ? html`<p>Said ${this.count} times.</p>` : null}
      </div>
    `
  }
}

/**
 * ── REGISTRATION ────────────────────────────────────────────────────────────────────────────────
 *
 * The tag is `block-` plus the definition's key, and registering it is what makes the file do
 * anything — the wiki loads this module by URL and nothing else calls into it.
 */
window.customElements.define('block-example', BlockExampleElement)

/*
  ── TWO MORE FILES, IF YOU NEED THEM ──────────────────────────────────────────────────────────────

  `worker.js` beside this one is compiled as a second entry point, to `block-example.worker.js`, for
  work that must come off the page's thread. A worker is loaded by URL rather than imported, so it
  cannot be part of the bundle that starts it:

      new Worker(new URL('block-example.worker.js', import.meta.url), { type: 'module' })

  `assets.json` beside this one lists directories of runtime data files to copy to
  `block-example/…` — for a library that deliberately keeps part of itself out of the bundle and
  fetches it only when a document turns out to need it. A package subpath, or `./something` for a
  directory of your own, mapped to the name it should have:

      { "somelib/cmaps": "cmaps", "./data": "data" }

  Both end up inside the package, and are served beside the block at `/_blocks/`.
*/

```
::

::block-tab{label="Inline Example" header="2"}
```js title=component.js
/**
 * An inline block sits in a line of text, and is written with its value between brackets:
 *
 *   Markdown:  This feature is :block-example[New]{color="positive"} in this release.
 *   AsciiDoc:  This feature is block-example:[New, color="positive"] in this release.
 */

import { css, html, LitElement } from 'lit'

import { DarkMode } from '../shared/theme.js'
import { toneColor } from '../shared/tones.js'

export class BlockExampleElement extends LitElement {
  static definition = {
    block: 'example',
    version: '1.0.0',
    name: 'Example',
    description: 'A minimal inline block.',
    icon: 'plugin',

    /** Sits in a line of text, rather than on a line of its own. */
    inline: true,

    /** The value an editor starts it with, between the brackets. */
    template: 'New',

    props: [
      {
        name: 'color',
        type: 'select',
        label: 'Color',
        hint: "Taken from the site's theme.",
        options: [
          { label: 'Primary', value: 'primary' },
          { label: 'Positive', value: 'positive' },
          { label: 'Negative', value: 'negative' }
        ],
        default: 'primary'
      }
    ]
  }

  static get styles() {
    return css`
      /* -> Stays in the line of text, unlike a regular block */
      :host {
        display: inline;
      }

      .label {
        padding: 0 0.4em;
        border-radius: 4px;
        background-color: color-mix(in srgb, var(--tone) 15%, transparent);
        color: color-mix(in srgb, var(--tone) 85%, black);
      }
      :host([dark]) .label {
        color: color-mix(in srgb, var(--tone) 70%, white);
      }
    `
  }

  static get properties() {
    return {
      color: { type: String },

      // Internal state
      _value: { state: true }
    }
  }

  constructor() {
    super()
    this.color = 'primary'
    this._value = ''
    // -> Puts `dark` on this element for the styles above to key off
    this._darkMode = new DarkMode(this)
  }

  /**
   * The value between the brackets is the element's own text, not a prop. It is what readers see
   * before the block has loaded, or when it is switched off. Read before the first render, so that
   * the block is never drawn empty.
   */
  willUpdate() {
    if (!this.hasUpdated) {
      this._value = (this.textContent ?? '').trim()
    }
  }

  render() {
    // -> No <slot>: the value is drawn from the state above
    return html`<span class="label" style="--tone: ${toneColor(this.color)}">${this._value}</span>`
  }
}

window.customElements.define('block-example', BlockExampleElement)
```
::
:::

# Reference

A block is a [Lit component](https://lit.dev/docs/components/overview/), with it's own logic, template, styles and internal state.
Lit components are standard [Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components) and are compatible with all modern browsers.

At its core, a block must extend a LitElement and export it in the window `customElements`:
```js
export class BlockExampleElement extends LitElement {
  ...
}
window.customElements.define('block-example', BlockExampleElement)
```

## Definition

A static `definition` object describes the configuration of the block.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| block | The key. Must match this directory's name, minus `block-`. Lowercase, digits and dashes. | `example` |
| version | The version of the content block. Must be semver format. | `1.0.0` |
| name | The human readable name, shown in the admin and block picker. | `My Example` |
| description | A short description of the block, shown in the admin and block picker. | `An example block that does X and Y.` |
| icon | Icon key matching one of the bundled `ultraviolet-*` icons. Use `plugin` by default. | `plugin` |
| inline | Whether the block is displayed inline (`true`) or as a block (`false` or omit). | `true` |
| container | Whether the block's body is always page content, edited in place in the Visual editor, even when it is empty or a single code block. | `true` | 
| template | Sample content that gets inserted between the opening and closing tags of your block. For an inline block, the starting value between the brackets. **Omit if not needed.** | `Your content here.` |
| asciidocTemplate | Sample content but in AsciiDoc syntax. **Omit if the same as template or not needed.** |  |
| contentEditor | The editor to use to edit the content of the block. **Omit unless your block has nested code that needs an editor.** |  |
| contentBody | Whether the body is folded (`canvas`) or displayed (`text`) when used in conjunction with contentEditor. **Omit unless you need to override the default behavior.** |  |
| csp | The external hosts your block loads from, by fetch directive. **Omit unless your block loads something from another host. [See reference below](#external-hosts).** | `{ 'img-src': ['https://images.example.com'] }` |
| props | An array of properties the user can configure when inserting your block. **[See reference below](#props).** | `[]` |
{.table-leading-col}

### Props

The `props` attribute describes what the user can change. Only properties defined here are presented as a form to the user and saved alongside the page content.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| name | The property key, in camelCase. | `myCustomProperty` |
| type | The type of the property: `string`, `number`, `boolean`, `select`, `file`, `page`, `folder` or `icon` | `string` |
| label | The human readable title of the property. | `My Custom Property` |
| hint | A short helper text or description of the property. | `Heading shown above the content. Leave empty for none.` |
| options | **For select properties only**, an array of strings or objects the user can choose from. | `['abc', 'def', 'ghi']`<br>or<br>`[{ label: 'Option A', value: 'abc'}, {label: 'Option B', value: 'def'}]` |
| url | **For string properties only**, ensures the value is an address or path. Implied when using type `file`. | `true` |
| accept | **For file properties only**, a comma-separated list of accepted MIME types (e.g. `application/pdf`), whole kinds (e.g. `image/*`) or extensions (e.g. `.zip`) from the File Manager. | `application/pdf` |
| localeProp | **For page and folder properties only**, the name of another property of your block that receives the locale of the page or folder picked in the File Manager. It is left empty when the locale is the same as the page being edited. | `locale` |
| required | Whether the field is required | `true` |
| internal | Whether to hide the property from the form while still allowing it in the page. For attributes set by the wiki rather than by the user. **Omit if not needed.** | `true` |
| default | The default value. This should always be set, even if empty, false or 0. | `abc` |
{.table-leading-col}

### External hosts

A site can enforce a Content-Security-Policy, which blocks anything loaded from a host it doesn't know about. List the hosts your block loads from in `csp`, and they are added to the policy of every site where the block is enabled:

```js
csp: {
  'img-src': ['https://images.example.com'],
  'connect-src': ['https://api.example.com', 'wss://api.example.com'],
  'frame-src': ['{{origin:server}}']
}
```

- Each key is a fetch directive, e.g. `script-src`, `img-src`, `connect-src` or `frame-src`. `default-src` is not accepted.
- Each source is either an `https://` or `wss://` host, or `{{origin:prop}}`, which is replaced with the origin of the URL in that property, as configured by the site administrator or its default value.
- Each directive can have up to 20 sources.

> [!WARNING]
> Anything else, such as `'unsafe-eval'`, `data:` or `*`, is silently ignored.

## Properties

The static `properties()` method holds the internal state of the block. It **MUST** include all the props defined in the definition above.

Refer to the [Lit Reactive Properties Documentation](https://lit.dev/docs/components/properties/) on how to define properties and the internal state.

> [!IMPORTANT] Boolean properties
> A boolean property that is `true` by default is written as `myProperty="false"` in the page when the user turns it off. The standard Lit `Boolean` type reads **any** value as true, including `"false"`, so the property could never be turned off.

Use a converter for your boolean properties:

```js
const boolean = {
  converter: {
    fromAttribute: (value) => value !== null && value !== 'false',
    toAttribute: (value) => (value ? 'true' : null)
  }
}

export class BlockExampleElement extends LitElement {
  static get properties() {
    return {
      showBorder: { type: Boolean, ...boolean }
    }
  }
  // ...
}
```

## Styles

CSS is embedded using the static `styles()` method. Styles are scoped to the block element, so there's no possible conflict with the page or other blocks.

Refer to the [Lit Styles Documentation](https://lit.dev/docs/components/styles/) for more details.

To support dark mode, create a `DarkMode` controller in the constructor of your block. It sets a `dark` attribute on your block whenever the wiki is in dark mode:

```js
import { DarkMode } from '../shared/theme.js'

export class BlockExampleElement extends LitElement {
  constructor() {
    super()
    this._darkMode = new DarkMode(this)
  }
  // ...
}
```

You can then use `:host([dark])` in your styles:

```js
static get styles() {
  return css`
    /* -> Custom elements are inline by default, which is almost never what a block wants */
    :host {
      display: block;
    }

    .something {
      padding: 16px;
      border-radius: 5px;
      background-color: var(--example-bg);
      color: var(--example-fg);
    }

    /*
      Dark mode. The DarkMode controller in the constructor puts a "dark" attribute on this element
      whenever the app is dark, and takes it off again -- so the two rules below are the whole of
      it, and the rest of the stylesheet never mentions the theme.

      Declare the colours as custom properties in one place, rather than restating every rule under :host([dark])
    */
    :host {
      --example-bg: #f5f5f5;
      --example-fg: #424242;
    }
    :host([dark]) {
      --example-bg: #161b22;
      --example-fg: rgba(255, 255, 255, 0.75);
    }
  `
}
```

The stylesheet of a library can be imported directly. It is loaded as a string, with the fonts and images it references included:

```js
import { css, LitElement, unsafeCSS } from 'lit'
import libraryStyles from 'some-library/dist/style.css'

export class BlockExampleElement extends LitElement {
  static get styles() {
    return [unsafeCSS(libraryStyles), css`:host { display: block; }`]
  }
  // ...
}
```

## Render

The `render()` method is responsible for generating the HTML template.

Refer to the [Lit Rendering Documentation](https://lit.dev/docs/components/rendering/) for more details.

```js
render() {
  return html`<p>Hello from my template.</p>`;
}
```

> [!CAUTION]
> The value of a property is written by whoever edits the page and must **never** be treated as HTML. Always output it using `${this.title}`, which escapes it.
> - **DO NOT** pass it to `unsafeHTML`, `unsafeSVG`, `innerHTML` or `insertAdjacentHTML`.
> - **DO NOT** pass it to a library function that parses strings as HTML, e.g. a tooltip or popup. Pass a text node instead: `document.createTextNode(this.title)`.
> - **DO NOT** use it directly as the address of a link or frame. Use the `webUrl` [helper](#shared-helpers) to reject `javascript:` addresses.

## Shared Helpers

The `blocks/shared` directory contains helpers that can be imported in your block. They are bundled automatically during packaging.

| Helper | Import from | Description |
| :-- | :-- | :-- |
| `DarkMode` | `../shared/theme.js` | Keeps a `dark` attribute on your block. Use `new DarkMode(this, { onChange: (dark) => { ... } })` to run code when the theme changes, or read `isDark` from the controller. |
| `toneColor(name)` | `../shared/tones.js` | The CSS color from the site theme for `primary`, `positive`, `negative`, `warning`, `info` or `grey`. |
| `fetchIcon(reference)` | `../shared/icons.js` | Resolves to the SVG of an icon, e.g. `mdi:home`, or an empty string if not available. |
| `iconImageUrl(reference)` | `../shared/icons.js` | The address of an icon that is an image (`img:...`), or `null` for any other icon. |
| `resolveFilePath(path)` | `../shared/files.js` | The address of a file from its path in the File Manager, e.g. `photos/summer.jpg` becomes `/_files/photos/summer.jpg`. Full URLs are left as is. |
| `imageAddressFor(address, pixels)` | `../shared/files.js` | The address of a smaller version of a wiki image, sharp enough for the given size in pixels. |
| `webUrl(value)` | `../shared/urls.js` | A `URL` object if the value is an `http` or `https` address, or `null` otherwise. |
{.table-leading-col}

## Wiki Globals

Your block can interact with the wiki using the following global variables:

| Global | Description |
| :-- | :-- |
| `API_CLIENT` | HTTP client for the [API](/dev/api), which makes requests as the current user. Paths are relative to `/_api`, without a leading slash. |
| `WIKI_STATE` | The current state of the wiki: `WIKI_STATE.page`, `WIKI_STATE.site` and `WIKI_STATE.user`. |
| `WIKI_ROUTER` | The router, to navigate to another page without a full reload, e.g. `WIKI_ROUTER.push('/en/guides')`. |
{.table-leading-col}

For example, to list pages of the current site:

```js
const pages = await API_CLIENT.get(`sites/${WIKI_STATE.site.id}/tree/pages`, {
  searchParams: {
    locale: WIKI_STATE.page.locale,
    path: 'guides',
    limit: 5
  }
}).json()
```

## Advanced Capabilities

Your block can use much more advanced capabilities like [lifecycle methods](https://lit.dev/docs/components/lifecycle/), [handling events](https://lit.dev/docs/components/events/), work with the [ShadowDOM](https://lit.dev/docs/components/shadow-dom/), [templates expressions](https://lit.dev/docs/templates/overview/), [async tasks](https://lit.dev/docs/data/task/) and more.

Refer to the [Lit Components Documentation](https://lit.dev/docs/components/overview/) for more details.

## Worker

For use cases where a worker is used to offload processing off the page's thread, it can be registered by naming it `worker.js` and place it alongside `component.js`.

A worker is loaded by URL rather than imported, so it cannot be part of the bundle that starts it. Once installed in a wiki, it becomes accessible as `block-example.worker.js` (where `example` is the name of your block) alongside your block, e.g.:

```js
new URL('block-example.worker.js', import.meta.url).href
```

## Content Editor

A block whose body is something drawn rather than typed, such as a diagram, can offer an **Edit Content** button that opens a full-screen editor for it. Name the editor in the definition with `contentEditor`:

| Value | Editor |
| :-- | :-- |
| `code` | The built-in code editor, with a live preview of the block. |
| `drawio` | The built-in draw.io editor. |
| `block-example` | Your own editor, provided by the block itself. **Name it after your block to avoid collision with other blocks**. |
{.table-leading-col}

The body must be a single fenced code block, so start your `template` with one:

```js
static definition = {
  block: 'example',
  // ...
  template: '```xml\n<diagram />\n```',
  contentEditor: 'block-example'
}
```

### Your own editor

Add a static `createEditor()` method to your block, which loads the editor from a separate file. Because of the dynamic `import()`, readers viewing a page never download it, only authors opening the editor:

```js
export class BlockExampleElement extends LitElement {
  static async createEditor(container, options) {
    const { createEditor } = await import('./editor.js')
    return createEditor(container, options)
  }
  // ...
}
```

Then write `editor.js` alongside `component.js`. It receives an empty element filling the screen and the body as text, and gives text back:

```js title=editor.js
export async function createEditor(container, { value, onChange, onApply }) {
  const textarea = document.createElement('textarea')
  textarea.value = value
  textarea.style.cssText = 'width: 100%; height: 100%'
  textarea.addEventListener('input', () => onChange(textarea.value))
  container.append(textarea)

  return {
    destroy() {
      textarea.remove()
    }
  }
}
```

| Option | Description |
| :-- | :-- |
| value | The body: the text inside the fence. |
| params | The block's props, as set on the page. |
| block | The block's definition, as installed. |
| lang | The fence's language, e.g. `xml`. |
| editor | The `contentEditor` value the editor was opened for. |
| locale | The interface language of the author, e.g. `en`. |
| dark | Whether the wiki is in dark mode. |
| onChange(text) | Call with the whole new body whenever it changes. |
| onApply(text) | Call to apply and close, e.g. from a Save button of your own. `text` is optional. |
{.table-leading-col}

The returned object must have a `destroy()` method, called when the editor closes. It can also have a `getValue()` method, which may be async, called when the author clicks **Apply**. Use it instead of `onChange` when producing the text is expensive. If it throws, nothing is applied and the editor stays open.

### Canvas or text

By default, a body edited with your own editor is treated as a **canvas**: it is folded away in the Markdown and AsciiDoc editors, and the editor opens as soon as the block is inserted. If the body is text people read and type in place, set `contentBody: 'text'` to keep it unfolded.

> [!TIP]
> - **Keep heavy libraries in `editor.js`**, never imported at the top of `component.js`, which every reader downloads.
> - **Attach a shadow root to the container** (`container.attachShadow({ mode: 'open' })`) and put the editor's styles in it, so they can't restyle the wiki.
> - **Declare any host the editor loads from** in `csp`, or sites enforcing a Content-Security-Policy will block it.

## Assets

Your block may contain additional runtime data files like libraries, fonts, images, etc. where including them in the component directly doesn't make sense.

Create an `assets.json` file alongside your `component.js` which contains the list of directories/files to bundle.

Each property corresponds to a `"source": "destination"` pair. The source can be either a directory or a file, e.g.:

```json
{
  "./data/reference.csv": "reference.csv",
  "./images": "images",
  "./ics/current": "ics/current",
  "pdfjs-dist/cmaps": "cmaps"
}
```

- A source starting with `./` is relative to the directory of your block.
- Any other source is looked up in `node_modules`, to include files from an npm package.

All 4 directories/files will end up inside the package, and be served from `/_blocks/block-example/`. Use `import.meta.url` to get their address from `component.js`:

```js
new URL('block-example/reference.csv', import.meta.url).href
```

> [!CAUTION]
> - **DO NOT** include `component.js` or `worker.js` in the `assets.json` file. They are already bundled automatically during packaging.
> - **AVOID** bundling large files as part of the block. Large files should instead be hosted elsewhere and have your block load them remotely asynchronously.

# Packaging

Once your custom block is ready, it's time to package it so that it can be installed into a Wiki.js instance.

From the `./blocks` directory, run the command *(replacing `example` with the name of your block)*:
```sh
npm run package -- block-example
```

A `.wkblock` file will be generated and stored in the `packages` subdirectory. It contains everything necessary to install your custom block.

Refer to the [Administration :la:arrow-right: Content Blocks guide](/admin/blocks#install-a-custom-block) on how to install a `.wkblock` in a Wiki.js instance.
