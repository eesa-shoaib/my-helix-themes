# my-helix-themes

Custom themes for the [Helix](https://helix-editor.com/) editor.

## Themes

- **`es-miasma.toml`** — Transparent Miasma theme with elevated popup contrast.
- **`es-miasma-bordered.toml`** — Miasma variant with borders and separators styled across popups, pickers, splits, bufferline, statusline, and gutter.
- **`es-miasma-slate.toml`** — Transparent Miasma variant enriched with `es-dragonstone`'s dusty slate blue functions (`#7f9aa6`), teal-shifted strings (`#6f9c85`), lifted earthy accents, warmer layered greys, and full border/separator styling.
- **`es-dragonglass.toml`** — Deeper obsidian-black theme (neutral `#0d0d0d` charcoal ramp) with Miasma-inspired ember/moss accents and full border/separator styling.
- **`es-dragonstone.toml`** — Variant of `es-dragonglass` with dusty slate blue functions (`#7f9aa6`), teal-shifted strings (`#6f9c85`), and warmer layered greys for comments, punctuation, and line numbers.
- **`es-cocytus.toml`** — Inferno's frozen lake: cold slate-ice surfaces, glacial blue/teal accents, and muted ember.
- **`es-dark-like-wine.toml`** — Wine-dark sea at dusk: deep plum surfaces with dusty rose, storm-slate, kelp, and bronze tones.
- **`es-godswood.toml`** — Old bark, moss, and bone: deep forest surfaces with weathered olive, sage, northern fog, and weirwood clay.
- **`es-selva-oscura.toml`** — Dark forest Miasma-family theme.
- **`es-miasmi-claude.toml`** — Alternate Miasma variant.

## Tip

To display borders around Helix popups, menus, and info boxes, and colored statusline mode badges, add these under `[editor]` in `~/.config/helix/config.toml`:

```toml
popup-border = "all"
color-modes = true
```
