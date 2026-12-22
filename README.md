# my-editor-themes

Custom themes for the [Helix](https://helix-editor.com/) editor.

## Themes

- **`miasma.toml`** — Transparent Miasma theme with elevated popup contrast.
- **`miasma_bordered.toml`** — Miasma variant with borders and separators styled across popups, pickers, splits, bufferline, statusline, and gutter.
- **`dragonglass.toml`** — Deeper obsidian-black theme (neutral `#0d0d0d` charcoal ramp) with Miasma-inspired ember/moss accents and full border/separator styling.
- **`miasmi_claude.toml`** — Alternate Miasma variant.

## Tip

To display borders around Helix popups, menus, and info boxes, add this under `[editor]` in `~/.config/helix/config.toml`:

```toml
popup-border = "all"
```
