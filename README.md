# minolith

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/minominolyly/minolith/blob/main/LICENSE)
[![NPM Version](https://img.shields.io/npm/v/minolith)](https://www.npmjs.com/package/minolith)
[![npm downloads](https://img.shields.io/npm/dm/minolith)](https://www.npmjs.com/package/minolith)

[![NPM](https://nodei.co/npm/minolith.png)](https://nodei.co/npm/minolith/)

minolith is an open-source CSS/Sass design system built with a modular structure and OKLCH-based color palettes.

> **Alpha:** The API and class names may change while the project is in alpha.

## Features

- Modular Sass entry points
- CSS custom properties for colors, spacing, typography, borders, and layout
- Components, layouts, backgrounds, icons, and animations
- Optional utility classes
- A skeleton build for projects that do not need the color and utility layers
- Light and dark color scheme support
- PostCSS/Autoprefixer and cssnano build output

## Demo

- [Component and utility demo](https://minominolyly.github.io/minolith/)
- [Skeleton demo](https://minominolyly.github.io/minolith/skelton.html)
- [react-minolith](https://github.com/minominolyly/react-minolith) for React projects

## Installation

Install the package from npm:

```shell
npm install minolith
```

## Use the prebuilt CSS

Add the main stylesheet from unpkg:

```html
<link
  rel="stylesheet"
  href="https://unpkg.com/minolith/dist/css/minolith.min.css"
/>
```

The package provides three entry points:

| Entry point | Contents |
| --- | --- |
| `minolith.min.css` | CSS variables, base styles, components, layouts, backgrounds, icons, and animations |
| `minolith-utilities.min.css` | Utility classes |
| `minolith-skelton.min.css` | Main styles with color and utility layers omitted |

Utility classes are distributed separately:

```html
<link
  rel="stylesheet"
  href="https://unpkg.com/minolith/dist/css/minolith-utilities.min.css"
/>
```

Use the skeleton build when you only need structural styles:

```html
<link
  rel="stylesheet"
  href="https://unpkg.com/minolith/dist/css/minolith-skelton.min.css"
/>
```

You can also reference the package files installed in `node_modules`:

```html
<link
  rel="stylesheet"
  href="/node_modules/minolith/dist/css/minolith.min.css"
/>
<link
  rel="stylesheet"
  href="/node_modules/minolith/dist/css/minolith-utilities.min.css"
/>
```

## Quick start

Load the main stylesheet and add minolith class names to your markup:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link
      rel="stylesheet"
      href="https://unpkg.com/minolith/dist/css/minolith.min.css"
    />
    <title>minolith example</title>
  </head>
  <body class="tabula">
    <main class="main">
      <div class="container has-gutter-x-1rem">
        <h1 class="heading">Hello, minolith</h1>
        <button class="button is-blue">Get started</button>
      </div>
    </main>
  </body>
</html>
```

For utility classes, load `minolith-utilities.min.css` and combine utilities with components:

```html
<main class="main">
  <section class="container has-gutter-x-1rem py-2rem">
    <button class="button is-violet">Styled button</button>
  </section>
</main>
```

## Sass

You can forward a source entry point from your Sass stylesheet:

```scss
@forward "minolith/src/minolith.scss";
```

To include utilities:

```scss
@forward "minolith/src/minolith-utilities.scss";
```

The source is organized as Sass modules. Modules under `src/variables/`, `src/mixins/`, and `src/functions/` can be reused by downstream Sass code.

## Customization

minolith exposes shared CSS custom properties and also defines component-level variables. Override variables after loading the stylesheet:

```css
:root {
  --minolith-color-default-back: oklch(98% 0.01 250);
  --minolith-color-default-fore: oklch(20% 0.02 250);
  --minolith-border-radius-medium: 0.5rem;
}
```

Use the `is-*` color modifiers for components when a variant is available:

```html
<button class="button is-gray">Gray</button>
<button class="button is-red">Red</button>
<button class="button is-green">Green</button>
<button class="button is-blue">Blue</button>
<button class="button is-violet">Violet</button>
```

The demo is the best reference for the available components and modifiers.

## Project structure

```text
src/
  minolith.scss             Main Sass entry point
  minolith-utilities.scss   Utility-only entry point
  minolith-skelton.scss     Skeleton entry point
  base/                     Normalize, root, and base element styles
  components/               UI components
  layouts/                  Container, columns, and centering
  utilities/                Utility class definitions
  backgrounds/              Background patterns
  animations/               Animation definitions
  icons/                    Icon definitions
  css-variables/            Generated CSS custom properties
  variables/                Sass variables
  mixins/                   Reusable Sass mixins
  functions/                Reusable Sass functions
docs/                       Static component and utility demos
dist/                       Generated CSS output (ignored by Git)
```

## Development

Requirements:

- Node.js
- npm

Install dependencies:

```shell
npm install
```

Build every CSS entry point:

```shell
npm run build
```

The build:

1. Removes the existing `dist/` directory.
2. Compiles the main, utility, and skeleton Sass entry points.
3. Copies the generated CSS for minified variants.
4. Applies PostCSS, Autoprefixer, and cssnano.

The documentation demo expects the generated files in `dist/`.

## Contributing

Contributions are welcome. Before submitting a change:

1. Keep selectors and custom-property names consistent with the existing modules.
2. Reuse existing Sass variables, mixins, and functions.
3. Forward new modules from the appropriate `index.scss` barrel.
4. Run `npm run build` for Sass or build-related changes.
5. Do not commit generated files under `dist/`.

## License

This project is licensed under the [MIT License](https://github.com/minominolyly/minolith/blob/main/LICENSE).
