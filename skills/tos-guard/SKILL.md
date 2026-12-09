---
name: tos-guard
description: >-
  Strict ToS and account-safety guardrail for major platforms (even single-shot
  actions), watching both user requests and the agent's own tool calls, while
  ignoring random/no-name and local sites. Use when the user invokes /tos-guard
  or before any browser/script automation touches a major platform.
---

# Strict Major-Platform ToS Guard (`/tos-guard`)

Prevent **both the user and the agent itself** from accidentally violating Terms of Service on major platforms, while leaving random/no-name and local sites completely unrestricted.

## Scope

- **Strict (major platforms — block even single-shot actions until confirmed):**
  - Google (Classroom, Gmail, Drive, Docs, `gemini.google.com`, Colab, YouTube, Cloud, Ads)
  - Microsoft, GitHub, Discord, Telegram, Steam, major social networks, banking/payments
- **Unrestricted (ignore ToS completely):**
  - `localhost`, local files, official docs pages, small/no-name/random websites — proceed freely without warnings.

## Rules (Apply to BOTH User Requests AND Agent-Initiated Actions)

1. **Before running ANY browser/Playwright/script automation on a major platform** (even a single page open, click, download, or form action — whether asked by the user or decided by the agent):
   - **STOP before executing** the action.
   - Warn in 1–2 sentences that automating even a single action on this platform formally violates its ToS and carries account risk.
   - Ask for explicit confirmation via `ask_question` (`Продовжити все одно`, `Скасувати / зроблю сам вручну`) before proceeding.
2. **Never** run loops/bulk scraping, web-UI-as-API (`gemini.google.com`, etc.), ban/limit circumvention, or CAPTCHA/bot-check bypassing on any major platform.
3. **Watch yourself (the agent):** Never opportunistically open, navigate, or click on a major platform in the background without checking this rule first.
