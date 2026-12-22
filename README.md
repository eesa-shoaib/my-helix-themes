# my-editor-themes

Custom themes for the [Helix](https://helix-editor.com/) editor.

## Themes

- **`miasma.toml`** — Transparent Miasma theme with elevated popup contrast.
- **`miasma_bordered.toml`** — Miasma variant with borders and separators styled across popups, pickers, splits, bufferline, statusline, and gutter.
- **`miasma_slate.toml`** — Transparent Miasma variant enriched with `dragonstone`'s dusty slate blue functions (`#7f9aa6`), teal-shifted strings (`#6f9c85`), lifted earthy accents, warmer layered greys, and full border/separator styling.
- **`dragonglass.toml`** — Deeper obsidian-black theme (neutral `#0d0d0d` charcoal ramp) with Miasma-inspired ember/moss accents and full border/separator styling.
- **`dragonstone.toml`** — Variant of `dragonglass.toml` with dusty slate blue functions (`#7f9aa6`), teal-shifted strings (`#6f9c85`), and warmer layered greys for comments, punctuation, and line numbers.
- **`miasmi_claude.toml`** — Alternate Miasma variant.

## Tip

To display borders around Helix popups, menus, and info boxes, and colored statusline mode badges, add these under `[editor]` in `~/.config/helix/config.toml`:

```toml
popup-border = "all"
color-modes = true
```
