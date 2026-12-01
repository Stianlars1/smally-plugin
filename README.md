# Smally plugin for Claude Code

Image tools for Claude: compression, resizing, cropping, and format conversion
via the [smally.app](https://smally.app) API. Ships the
[@stianlarsen/smally-mcp](https://www.npmjs.com/package/@stianlarsen/smally-mcp) server plus a
`smally-images` skill that teaches Claude when and how to optimize images.

## Install

```
/plugin marketplace add Stianlars1/smally-plugin
/plugin install smally@smally
```

Set your API key (free, 500 operations/month, no card - create at
[smally.app/developers](https://smally.app/developers)):

```sh
export SMALLY_API_KEY=tnf_live_...
```

## What you get

- **MCP tools**: `compress_image`, `resize_image`, `crop_image`,
  `convert_image`, `get_usage` - absolute-path file operations that never
  silently overwrite sources and report honest byte counts.
- **Skill**: `smally-images` - Claude automatically reaches for it when a task
  involves making images smaller, converting formats, hitting a byte budget
  ("under 100 KB"), or batch optimization.

## Notes

- Compression never returns a file larger than the input (`optimized: false`
  instead of fake wins). Resize/convert report size changes plainly.
- Limits: 40 MB / 50 MP per image, results expire after two hours.

MIT (c) Stian Larsen

## Install the skill in any agent (70+ supported)

The `smally-images` skill also works standalone via [skills.sh](https://www.skills.sh):

```sh
npx skills add Stianlars1/smally-plugin
```

## Codex users

No plugin needed for the MCP tools:

```sh
codex mcp add smally --env SMALLY_API_KEY=tnf_live_... -- npx -y @stianlarsen/smally-mcp
```
