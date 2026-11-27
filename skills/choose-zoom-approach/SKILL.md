---
name: choose-zoom-approach
description: Use when choosing architecture.
---

# Choose Zoom Approach

Pick the smallest correct Zoom surface for the job, then layer in only the supporting pieces that are actually required.

## Decision Framework

| Problem Type | Primary Zoom Surface |
|---|---|
| Deterministic backend automation, account management, reporting, scheduled jobs | [rest-api](https://github.com/zoom/skills/blob/main/skills/rest-api/SKILL.md) |
| Event delivery to your backend | [webhooks](https://github.com/zoom/skills/blob/main/skills/webhooks/SKILL.md) or [websockets](https://github.com/zoom/skills/blob/main/skills/websockets/SKILL.md) |
| Embed Zoom meetings into your app | [meeting-sdk](https://github.com/zoom/skills/blob/main/skills/meeting-sdk/SKILL.md) |
| Build a fully custom video experience | [video-sdk](https://github.com/zoom/skills/blob/main/skills/video-sdk/SKILL.md) |
| Build inside the Zoom client | [zoom-apps-sdk](https://github.com/zoom/skills/blob/main/skills/zoom-apps-sdk/SKILL.md) |
| Real-time media extraction or meeting bots | [rtms](https://github.com/zoom/skills/blob/main/skills/rtms/SKILL.md) plus [meeting-sdk](https://github.com/zoom/skills/blob/main/skills/meeting-sdk/SKILL.md) when needed |
| Phone workflows | [phone](https://github.com/zoom/skills/blob/main/skills/phone/SKILL.md) |
| Contact Center or Virtual Agent flows | [contact-center](https://github.com/zoom/skills/blob/main/skills/contact-center/SKILL.md) or [virtual-agent](https://github.com/zoom/skills/blob/main/skills/virtual-agent/SKILL.md) |

## Guardrails

- Do not recommend Video SDK when the user actually needs Zoom meeting semantics.
- Do not recommend Meeting SDK when the user needs a fully custom session product.
- Keep deterministic backend automation in REST APIs and event-driven code.

## What To Produce

- One recommended path
- Minimum supporting components
- Hard constraints and tradeoffs
- Immediate next implementation step
