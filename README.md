<img src="assets/logo.png" alt="WhatsCook" width="96">

# WhatsCook MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-malupp-com-whatscook-mcp-da57acf3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-malupp-com-whatscook-mcp-da57acf3)


Connect an AI assistant to [WhatsCook](https://whatscook.app), the recipe and meal planning app for iOS, Android and the web. The assistant plans meals from the recipes you saved, and the ingredients land on your household shopping list.

This is a hosted server. There is nothing to install. This repository holds the client configuration and plugin files; the server's source code is not public.

| | |
| --- | --- |
| Endpoint | `https://mcp.whatscook.app` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with a WhatsCook account (no API key) |
| Registry name | `app.whatscook/whatscook` |

## Connect

**Claude:** open Customize, then Connectors, choose "Add custom connector" and paste the endpoint.

**Claude Code**

```sh
claude mcp add --transport http whatscook https://mcp.whatscook.app
```

**Cursor, VS Code and other clients that read `mcp.json`**

```json
{
  "mcpServers": {
    "whatscook": { "url": "https://mcp.whatscook.app" }
  }
}
```

**Gemini CLI:** `gemini extensions install https://github.com/malupp-com/whatscook-mcp`

Your browser opens for sign-in. In a shared household, its owner allows assistants in the WhatsCook settings first. [Full setup guide](https://whatscook.app/ai-meal-planner#setup)

## Try asking

- "Plan four dinners this week from my recipes. Nothing we cooked in the last month."
- "Save this curry for four people."
- "Move the curry to Friday and cook for six."
- "Add coffee and dish soap to the shopping list."

## Tools

| Tool | What it does |
| --- | --- |
| `search_recipes`, `get_recipe` | Find and read recipes in your household |
| `get_meal_plan`, `preview_week` | Read the plan, or calculate a change without saving |
| `save_meal_plan`, `set_cooked`, `delete_meals` | Schedule, move, mark or remove meals |
| `create_recipe`, `edit_recipe`, `delete_recipe` | Manage recipes |
| `link_recipes`, `unlink_recipes` | Connect recipes, such as a main and its side |
| `get_shopping_list`, `add_shopping_items`, `edit_shopping_item`, `delete_shopping_items` | Manage the shopping list |
| `get_change_status` | Check whether a change was applied |

## Permissions and privacy

- Reading and changing are separate permissions. Changes stay off until you tick them at sign-in.
- Deleting always needs your own confirmation.
- Access is limited to your own household. Disconnect any time in WhatsCook under "AI assistants".
- What the assistant reads is sent to its provider. See the [privacy policy](https://whatscook.app/privacy) and [terms](https://whatscook.app/terms).

A free WhatsCook account holds up to 8 recipes. Unlimited recipes and shared households are part of WhatsCook Pro.

## Support

[whatscook.app/contact](https://whatscook.app/contact)

## License

The files in this repository are [MIT licensed](LICENSE). The WhatsCook service, name and logo are not.
