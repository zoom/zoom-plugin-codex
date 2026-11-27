---
name: build-zoom-meeting-app
description: Use when embedding meetings.
---

# /build-zoom-meeting-app

Use this skill for embedded meeting experiences and meeting lifecycle implementation.

## Covers

- Meeting SDK selection and platform routing
- Join/auth implementation planning
- Meeting creation plus join flow design
- Web vs native platform considerations
- Meeting SDK vs Video SDK boundary decisions

## Workflow

1. Confirm whether the user wants a Zoom meeting or a custom video session.
2. Route to Meeting SDK if the user needs actual Zoom meetings.
3. Create or validate the dedicated Meeting SDK Marketplace app before generating signatures.
4. Pull in the relevant platform references.
5. Add REST API only for meeting creation, resource management, or reporting.
6. Add webhooks or RTMS only when the use case explicitly needs them.

## Primary References

- [meeting-sdk](https://github.com/zoom/skills/blob/main/skills/meeting-sdk/SKILL.md)
- [setup-zoom-marketplace-app](../setup-zoom-marketplace-app/SKILL.md)
- [rest-api](https://github.com/zoom/skills/blob/main/skills/rest-api/SKILL.md)
- [webhooks](https://github.com/zoom/skills/blob/main/skills/webhooks/SKILL.md)
- [rtms](https://github.com/zoom/skills/blob/main/skills/rtms/SKILL.md)
- [video-sdk](https://github.com/zoom/skills/blob/main/skills/video-sdk/SKILL.md)

## Common Mistakes

- Using Video SDK for normal Zoom meeting embeds
- Mixing resource-management APIs into the core join flow without reason
- Skipping platform-specific SDK constraints until too late
