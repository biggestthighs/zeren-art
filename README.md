# zeren-art

Artwork for Zeren's Discord Rich Presence.

Discord only draws activity artwork it can fetch itself. Uploading it to an
application needs the developer portal or a bot token, so these marks live here
and the desktop app points `assets.large_image` at the raw files over the
CDN:

```
https://cdn.jsdelivr.net/gh/biggestthighs/zeren-art@v1/harness/<slug>.png
```

Each file is 1024×1024, rendered from Zeren's own icon set
(`crates/ui/assets/icons/*-mark.svg`) — a 58% white-tile glyph, so it reads on
both Discord themes. Slugs are the harness slugs Zeren writes on the wire:
`claude-code`, `codex`, `cursor`, `devin`, `grok`, `hermes`, `fx`, `pi`,
`opencode`, `antigravity`, `muse`, and `zeren` for the fallback.

The marks themselves belong to their vendors.
