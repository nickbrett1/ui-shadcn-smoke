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
  `src/app.css`, so there is no separate stylesheet to import. Run
  `npx shadcn-svelte@latest add @nb/theme`; a token sheet pasted into the project is the drift this
  capability exists to stop.
- **The theme is pinned, not floating.** `components.json` pins
  `@nb/theme` at `1.2.0`. A bump is a deliberate change with a diff,
  never `latest`.

