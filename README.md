# Sakura Mochi Theme

A dark VS Code theme port of the Omarchy Sakura Mochi colorscheme.

## Install

```bash
npm run package
code --install-extension sakura-mochi-theme-0.1.0.vsix
```

Then select `Sakura Mochi` from `Preferences: Color Theme`.

## Development

The source theme is split across `src/theme` and compiled into `themes/sakura-mochi-color-theme.json`.

```bash
npm run build
jq . themes/sakura-mochi-color-theme.json >/dev/null
```

## Palette

This theme is based on the local Omarchy Sakura Mochi Base24 palette:

- Background: `#0B1026`
- Foreground: `#F0B7CA`
- Accent pink: `#FC0594`
- Matcha green: `#50DE89`
- Mochi cream: `#E7E9BE`
- Tea cyan: `#00A896`

Semantic highlighting is enabled.
