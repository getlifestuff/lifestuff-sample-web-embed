# Web Embed — LifeStuff sample widget

Embeds an allowlisted web page — demonstrates network + storage permissions.

A **sample widget** for [LifeStuff](https://getlifestuff.com). Widgets are self-contained
HTML/CSS/JS that run sandboxed on the LifeStuff wall.

## Files
- `index.html` — the widget (entry point)
- `manifest.json` — id, sizes, permissions
- `settings.schema.json` — user-configurable settings

## Permissions
- `network:*.example.com`
- `storage:64KB`

## Install
In LifeStuff: **Settings → Widgets → enable Developer mode → Install from GitHub URL**, then paste:

```
github.com/getlifestuff/lifestuff-sample-web-embed
```

LifeStuff downloads the `main` branch archive on demand.

## License
MIT — © 2026 Inflect LLC. Use these as a starting point for your own widgets.
