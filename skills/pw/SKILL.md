---
name: pw
description: >-
  Switch Playwright MCP browser type (Chrome or Edge) and connection mode
  (isolated new window, Edge extension, or CDP port 9222), set extension token,
  or disable Playwright MCP in ~/.gemini/config/mcp_config.json.
  Use when the user invokes /pw or asks to switch Playwright browser/mode.
---

# Playwright Browser & Mode Switcher (`/pw`)

Manage the single `"playwright"` MCP entry in `C:\Users\vladp\.gemini\config\mcp_config.json` by updating its `args`, `disabled`, and `env.PLAYWRIGHT_MCP_EXTENSION_TOKEN`:
- **Edge via Extension**: `"args": ["-y", "@playwright/mcp@latest", "--extension", "--browser", "msedge"]`, `"disabled": false`
- **Chrome via Extension**: `"args": ["-y", "@playwright/mcp@latest", "--extension"]`, `"disabled": false`
- **Chrome (separate window)**: `"args": ["-y", "@playwright/mcp@latest"]`, `"disabled": false`
- **Edge (separate window)**: `"args": ["-y", "@playwright/mcp@latest", "--browser", "msedge"]`, `"disabled": false`
- **Edge (CDP port 9222)**: `"args": ["-y", "@playwright/mcp@latest", "--cdp-endpoint", "http://127.0.0.1:9222"]`, `"disabled": false`
- **Disable**: `"disabled": true`

## Steps

1. Read `C:\Users\vladp\.gemini\config\mcp_config.json`.
2. Determine the target configuration from the user's message:
   - If the user did not specify both mode and browser (or just ran `/pw`), ask using `ask_question`:
     - Question 1: Connection mode (`Конект через розширення (--extension)`, `Окреме нове вікно`, `Конект через CDP 9222`, `Вимкнути Playwright MCP`).
     - Question 2 (if separate window or extension): Browser (`Microsoft Edge`, `Google Chrome`).
3. Edit the `"playwright"` block in `C:\Users\vladp\.gemini\config\mcp_config.json` with the matching `args` and `disabled` state, keeping `env` intact.
4. **If `--extension` mode was selected** and the user has not already provided a token in their prompt:
   - Call `ask_question` asking for `PLAYWRIGHT_MCP_EXTENSION_TOKEN` (mentioning whether it is currently empty or set, and instructing the user to pick **Other / Інше** to paste the token), with options:
     - `(Recommended) Пропустити / залишити поточний`
     - `Очистити токен`
   - If the user enters a custom value via **Other**, write it into `env.PLAYWRIGHT_MCP_EXTENSION_TOKEN` in `C:\Users\vladp\.gemini\config\mcp_config.json`. If they pick `Очистити токен`, set it to `""`.
5. Report the active mode concisely and note that `/mcp` (Restart) or restarting the `agy` session may be needed to apply MCP server changes.
