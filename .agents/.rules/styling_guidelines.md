# Styling Rules

This project uses the house design system through the `@nb` shadcn registry.

- **Semantic tokens only, never a raw colour literal.** Read `var(--bg)`,
  `var(--ink)`, `var(--accent)`, … which `@nb/theme` defines in
  `src/app.css`. A hex value in a component is a bug.
- **Compose, do not re-implement.** Import primitives from `$lib/components/ui`;
  do not hand-write a button, card, input or badge.
- **Install blocks, do not invent layouts.** If a named `@nb/blocks` pattern
  exists for the page you are writing, `shadcn add` it instead of writing one.
- **Install the theme with the CLI, do not copy it.** The theme is a
  `registry:theme` item whose `cssVars` and `css` are merged into
  `src/app.css`, so there is no separate stylesheet to import. Run:

  ```bash
  COMPONENTS_REGISTRY_URL=http://ryzen:3012/r/v1.2.0 npx shadcn-svelte@1.8.1 add theme --yes --overwrite
  ```

  A token sheet pasted into the project is the drift this capability exists to
  stop.
- **`src/routes/+layout.svelte` imports `src/app.css`.** SvelteKit imports no
  stylesheet by itself: remove that line and the app loses every token and all
  of Tailwind at once, silently, while still building.
- **`--overwrite` is required, and `--yes` is not a substitute.** `add` asks a
  second question - "Updates to your src/app.css are required. Existing CSS
  variables may be overwritten. Continue?" - that `--yes` does not answer. Run
  non-interactively without `--overwrite` and the CLI prints that question and
  **exits 0 having written nothing**: a success exit and no theme. Do not "fix"
  a missing theme by copying one in; check the flag.
- **The merge pulls in `@import "shadcn-svelte/tailwind.css";`**, so
  `shadcn-svelte` must stay a dependency of this project. It comes from the
  install path, not from the item, so it is not visible in the registry.
- **The theme is pinned, not floating.** The pin is the version segment of
  `COMPONENTS_REGISTRY_URL` - `http://ryzen:3012/r/v1.2.0` -
  and registry items are immutable, so a bump is a deliberate edit with a diff,
  never `latest`. `components.json` carries no registry block on purpose: this
  CLI has no `registries` map, so a block there would read as a working pin and
  do nothing.

