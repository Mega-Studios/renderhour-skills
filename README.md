# RenderHour skills and MCP server

[RenderHour](https://renderhour.com) is an AI video editor for agents with wholesale prices: footage in, finished MP4 out. This repository holds its agent skill. The hosted MCP server does the same work over OAuth or an API key.

## Install the skill

```bash
npx skills add Mega-Studios/renderhour-skills
```

Then make an API key at https://renderhour.com/developers#keys and keep it in `RENDERHOUR_API_KEY`.

| Skill | Use it for |
|---|---|
| [renderhour-video-editing](skills/renderhour-video-editing/SKILL.md) | Cutting the user's clips into Reels, TikToks, Shorts, ads and longer videos, with captions, framing and music; AI shots where the footage lacks a picture |

## Connect the MCP server

Endpoint: `https://renderhour.com/api/mcp` (Streamable HTTP). Clients that support OAuth sign in on their own; others can send an API key as a bearer token.

```bash
claude mcp add --transport http renderhour https://renderhour.com/api/mcp
```

MCP Registry name: `com.renderhour/renderhour`.

Main tools: `add_footage`, `list_footage`, `edit_cost`, `create_edit`, `edit_status`, `request_changes`, `share_edit`.

## Current version

The newest copy of the skill, with current models and prices, is always at https://renderhour.com/skills/renderhour-video-editing/SKILL.md. This repository copies it once a day; if the two differ, the one on the site is right.

Docs: https://renderhour.com/developers · Support: team@renderhour.com

## License

Proprietary. Free to install and use with a RenderHour account.
