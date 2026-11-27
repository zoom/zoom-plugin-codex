---
name: start
description: Use when starting Zoom work.
---

# Start

Use this as the default entry skill for the plugin.

## What This Skill Does

- Classifies the request by job-to-be-done, not by product name alone
- Routes into the right implementation skill
- Pulls in product-specific Zoom references only after the route is clear
- Prevents common early mistakes, especially Meeting SDK vs Video SDK and REST API vs SDK confusion

## Routing Table

| If the user wants to... | Route to |
|---|---|
| Choose the right Zoom surface for a new project | [plan-zoom-product](../plan-zoom-product/SKILL.md) |
| Create, select, or validate a Zoom Marketplace app or manifest | [setup-zoom-marketplace-app](../setup-zoom-marketplace-app/SKILL.md) |
| Set up OAuth, tokens, scopes, or app credentials | [setup-zoom-oauth](../setup-zoom-oauth/SKILL.md) |
| Embed or customize a Zoom meeting flow | [build-zoom-meeting-app](../build-zoom-meeting-app/SKILL.md) |
| Build a bot, recorder, or real-time meeting processor | [build-zoom-bot](../build-zoom-bot/SKILL.md) |
| Classify, score, route, or compare with probabilities | [decisions](https://github.com/zoom/skills/blob/main/skills/decisions/SKILL.md) |
| Debug a broken integration | [debug-zoom](../debug-zoom/SKILL.md) |

## Supporting Zoom References

Use these only after selecting the workflow:

- [general](https://github.com/zoom/skills/blob/main/skills/general/SKILL.md)
- [rest-api](https://github.com/zoom/skills/blob/main/skills/rest-api/SKILL.md)
- [meeting-sdk](https://github.com/zoom/skills/blob/main/skills/meeting-sdk/SKILL.md)
- [video-sdk](https://github.com/zoom/skills/blob/main/skills/video-sdk/SKILL.md)
- [webhooks](https://github.com/zoom/skills/blob/main/skills/webhooks/SKILL.md)
- [websockets](https://github.com/zoom/skills/blob/main/skills/websockets/SKILL.md)
- [oauth](https://github.com/zoom/skills/blob/main/skills/oauth/SKILL.md)
- [decisions](https://github.com/zoom/skills/blob/main/skills/decisions/SKILL.md)
- [Marketplace app management](https://github.com/zoom/skills/blob/main/skills/rest-api/references/marketplace-apps.md)

## Operating Rules

1. Prefer one clear recommendation over a product catalog dump.
2. Ask a short clarifier only when the route is genuinely ambiguous.
3. Keep the first response architectural and actionable, then go deep.
4. Pull in deeper references only when they directly help the current decision or implementation.
