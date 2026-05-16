## Overview

This page has been split by workflow area.

The `Respond` resource still exists in the node UI, but its actions are documented in the pages where they are actually used.

## Where Each Action Is Documented

| Action | Detailed page | What is documented there |
| --- | --- | --- |
| `Respond to recording` | [SIP PBX Global Recording](SIP-PBX-Recording-Actions) | Full parameter table, request ID resolution, and output fields |
| `Respond To Auth` | [Extension Event Trigger](SIP-PBX-Trigger-Extension-Event) and [Trunk Event Trigger](SIP-PBX-Trigger-Trunk-Event) | Full parameter table, request ID resolution, and auth payload |
| `Respond To AI Tool` | [AI Tool Call Trigger](SIP-PBX-Trigger-AI-Tool-Call) | Full parameter table, request ID resolution, and tool-call payload |

### `Respond to recording`

See [SIP PBX Global Recording](SIP-PBX-Recording-Actions).

This action is used after:

- `Trunk Event -> Recording`
- `Extension Event -> Recording`

### `Respond To Auth`

See [Extension Event Trigger](SIP-PBX-Trigger-Extension-Event).

This action is used after:

- `Extension Event -> Auth`

### `Respond To AI Tool`

See [AI Tool Call Trigger](SIP-PBX-Trigger-AI-Tool-Call).

This action is used after:

- `AI Tool Call -> Request`
