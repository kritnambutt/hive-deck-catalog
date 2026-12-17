# Hive Deck catalog

The list behind Hive Deck's **Settings › Marketplace**: topic presets, agent skills and MCP servers.
Hive Deck comes with a copy of `catalog.json`, and takes this one instead when its `version` is the
same or higher, so a new preset, skill or server reaches people without a new release of the app.
The office fetches it in the background while the Marketplace is open, at most once an hour.

## What's here

- `catalog.json`: the catalog. Our own skills live in
  [hive-deck-skills](https://github.com/kritnambutt/hive-deck-skills), which it points at like any
  other repository's.

## Changing it

1. Edit `catalog.json`, and raise `version` by one. A catalog whose version is lower than the
   app's own copy is ignored.
2. Keep to what the app checks, or it ignores the whole file:
   - ids are lowercase letters, digits and dashes (`video-editing`);
   - a skill comes from `https://github.com/<owner>/<repo>` and names folders inside it, each ending
     in the skill's folder (`skills/video-generation`), with no `..`;
   - a server has a `command` (with `args` and `env`) or an `https://` `url`, not both.
3. A preset lists needs by id: the skills and servers here, or tools the app knows how to install
   (`ffmpeg`, `node`, `uv`, `blender`, `blender-addon`, `yt-dlp`, `mlx-video`, `wan22-5b`…)
   A server may say what it costs in `size` ("uses Meshy credits"); one that costs money starts unticked in a preset (`"off": true`)..
   A tool takes code to install, so a new one comes with a release of the app first; until then an
   older app leaves it out of the preset.
4. Copy the same `catalog.json` into the app (`internal/deps/catalog.json`) when you next change
   the app, so a fresh install starts from it.

## Format

```json
{
  "version": 3,
  "presets": [
    {"id": "video-generation", "title": "Video generation", "why": "…",
     "items": [{"need": "mlx-video"}, {"need": "yt-dlp", "off": true}]}
  ],
  "skills": [
    {"id": "skills-video-generation", "title": "Video generation skill", "why": "…", "size": "under 1 MB",
     "plugin": "video-generation", "repo": "https://github.com/kritnambutt/hive-deck-skills",
     "paths": ["skills/video-generation"]}
  ],
  "servers": [
    {"id": "mcp-blender", "name": "blender", "title": "Blender MCP server", "why": "…", "plugin": "3d-modelling",
     "after": ["uv", "blender-addon"], "command": "uvx", "args": ["mcp-for-blender"], "env": {"DISABLE_TELEMETRY": "true"}}
  ]
}
```

`"off": true` starts an item unticked. `plugin` is the folder a preset's skills and servers go into
(`<office data>/custom/plugins/<plugin>/`), which Settings › Plugins turns off.
