# SIP PBX Dial Actions

## Overview

The `Dial` resource creates, controls, and waits on outbound dial sessions.

Available operations:

- `Make Call`
- `Break`
- `Wait For Event`

## Common Concepts

### `dialId`

Every outbound dial session is tracked by `dialId`.

You use it to:

- wait for progress or answer
- break a live dial
- correlate queue dispatch with the resulting dial

### `stillDialingLegCount`

`Wait For Event` returns this value to show how many dial attempts are still in progress after the emitted event.

## Operation: `Make Call`

### Purpose

Creates a new outbound dial session.

### Call modes

`Make Call` supports four modes:

- `Trunk`
- `Extension`
- `Direct`
- `WebSocket`

### Common SIP dial options

For `Trunk`, `Extension`, and `Direct`, the `Options` collection can include:

- `Call Strategy`
- `Sequential Attempt Timeout (Seconds)`
- `Sequential Gap (Seconds)`
- `Caller Number`
- `Caller Name`
- `Custom SIP Headers`

`Call Strategy` values:

- `All In Parallel`
- `Sequential`

### Mode: `Trunk`

Use this when you already have a trunk trigger active and want to place calls through that trunk.

Required fields:

- `Trunk Ref`
- `Destinations`

`Destinations` is a comma-separated list of numbers or SIP users.

Important:

- do not include server or auth information in `Destinations`
- the signaling path comes from the linked trunk trigger identified by `ref`

### Mode: `Direct`

Use this when you want to place a call directly from the action node without using a trunk trigger.

Required fields:

- `SIP Connection` credential
- `Destinations`

The credential provides:

- SIP server
- port
- auth
- local bind settings

### Mode: `Extension`

Use this when you want to dial registered internal endpoints by extension number.

Required fields:

- `Extensions`

`Extensions` is a comma-separated list of extension numbers.

Important behavior:

- the action does not ask for an extensions `ref`
- it searches all matching extensions refs in the current workflow scope
- it does not search unrelated workflows

Additional option:

- `Only Free Endpoints`

Default behavior:

- enabled by default
- only endpoints that are registered and not already in a live call are targeted

If disabled:

- all matching registered endpoints are targeted, including busy ones

Sequential behavior details:

- the requested extension number order is preserved
- all matching endpoints for one extension number are exhausted before moving to the next number

### Mode: `WebSocket`

Use this when the callee is a media endpoint reached over WebSocket instead of SIP.

Required fields:

- `Transport Profile`

Available transport profiles:

- `OpenAI Realtime`
- `Gemini Live`
- `Generic`

For provider-backed profiles, the action also exposes:

- `WebSocket Start Mode`

Values:

- `Immediate`
- `Deferred`

Meaning:

- `Immediate` opens the provider session as soon as the WebSocket leg is ready
- `Deferred` keeps the leg unstarted until `Attach Voice Agent` initializes memory and tools

Profile-specific fields are documented in [AI and WebSocket Legs](AI-and-WebSocket-Legs.md).

### Output

Single `Result` branch with:

- `dialId`
- optional `legId`

`legId` is present when the runtime returns one for the created leg.

## Operation: `Break`

### Purpose

Stops an active dial session.

### Parameters

Optional `Options`:

- `Dial ID`
- `Reason`

`dialId` resolution order:

1. explicit `Options -> Dial ID`
2. `item.json.dialId`
3. `item.json.sipPbx.dialId`

### Output

Single `Result` branch with:

- `dialId`

## Operation: `Wait For Event`

### Purpose

Waits until a dial session reaches a meaningful event.

### Parameters

Main parameters:

- `Overall Timeout (Seconds)`
- `Additional Outputs`
- optional `Dial IDs`

`Additional Outputs` can include:

- `Ringing`
- `Progress`
- `Rejected`

The node always includes these branches:

- `Answered`
- `Timeout`
- `Failed`

### `Dial IDs`

You can wait on multiple dials at once.

Resolution behavior:

- if `Dial IDs` is filled, those values are used
- otherwise the node falls back to the current item `dialId`

### Output branches

The final branch set is:

- selected optional branches
- `Answered`
- `Timeout`
- `Failed`

### Payload by branch

#### `Ringing`

- `dialId`
- optional `legId`
- `stillDialingLegCount`

#### `Progress`

- `dialId`
- optional `legId`
- `stillDialingLegCount`

#### `Rejected`

- `dialId`
- optional `legId`
- `stillDialingLegCount`

#### `Answered`

- `dialId`
- optional `legId`
- `stillDialingLegCount`

#### `Timeout`

- `dialId`
- `stillDialingLegCount`

#### `Failed`

- `dialId`
- `stillDialingLegCount`
- `reason`

### Practical notes

- If no dial ID can be resolved, the action fails.
- Cancellation of the waiting request does not finalize the dial by itself.
- An answered dial can finalize and disappear from the registry immediately after success, so build follow-up logic from the output item rather than assuming the dial object will still exist.

## Which Dial Mode Should You Use?

Use `Trunk` when:

- a workflow already owns the carrier or upstream PBX connection by `ref`

Use `Direct` when:

- the action should connect straight to a SIP server using one credential

Use `Extension` when:

- you want to reach internal registered endpoints
- you want workflow-scoped fan-out across extensions refs

Use `WebSocket` when:

- the remote side is an AI provider or custom WebSocket media service

