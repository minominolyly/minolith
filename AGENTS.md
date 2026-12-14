# AGENTS.md

## Purpose

- This repository provides the `minolith` Sass/CSS design system.
- Keep changes consistent with the existing modular structure and public package API.
- This is an alpha library: preserve backward compatibility unless the change explicitly requires a breaking update.

## Repository layout

- `src/minolith.scss`: main library entry point.
- `src/minolith-utilities.scss`: utility-only library entry point.
- `src/minolith-skelton.scss`: skeleton library entry point.
- `src/base/`, `src/components/`, `src/layouts/`, `src/utilities/`, `src/backgrounds/`, `src/animations/`, and `src/icons/`: implementation modules.
- `src/css-variables/`: CSS custom property definitions.
- `src/variables/`: Sass variables.
- `src/mixins/` and `src/functions/`: reusable Sass helpers.
- `src/*/index.scss`: barrel files that forward module entry points.
- `docs/`: static documentation/demo site.
- `dist/`: generated build output. It is ignored by Git and must not be edited directly.

## Development setup

- Use Node.js and npm.
- Install dependencies with `npm install` or `npm ci` when a lockfile is present.
- Run the full build with `npm run build`.

The build commands compile Sass, copy CSS/source maps, and apply PostCSS/Autoprefixer and cssnano.

## Editing conventions

- Use 2-space indentation and UTF-8.
- Use CRLF line endings, as configured by `.editorconfig`.
- Preserve trailing newline and remove trailing whitespace.
- Use Sass modules (`@use`) for dependencies and `@forward` for barrel exports.
- Reuse existing variables, mixins, functions, CSS custom properties, and naming patterns before adding equivalents.
- When adding a module, forward it from the appropriate `index.scss` so it is included in entry-point builds.
- Keep component selectors, custom-property names, and Sass variable names consistent with nearby modules.
- Use `:where(...)` for component base selectors when adding or extending components, following existing patterns.
- Avoid unrelated changes and do not revert or overwrite existing work in the tree.

## Change scope

- Modify `src/` for library behavior, styles, variables, mixins, utilities, or exports.
- Modify `docs/` only when documentation or demo markup needs to reflect the change.
- Do not commit generated files in `dist/`.
- Update README or public examples when introducing or changing a public API or import method.
- If a change affects the package entry points or build output, verify the full build.

## Validation

- After Sass or build-related changes, run `npm run build`.
- For smaller fixes, run the smallest relevant build script, then run `npm run build` before completion if feasible.
- Review `git --no-pager diff` before finishing and ensure generated `dist/` files are not part of the change.
- There is no general test runner configured in `package.json`; do not invent a test command.
