# SIP PBX Trigger

## Overview

`SIP PBX Trigger` opens a long-lived runtime trigger stream and emits items whenever the PBX daemon publishes a matching event.

It has four trigger modes:

- `Trunk Event`
- `Extension Event`
- `Queue Event`
- `AI Tool Call`

Each mode has a different output contract and different required follow-up actions.

## Common Rules

### `ref` is always important

Every trigger mode requires a stable public `ref`.

The runtime uses it for:

- grouping events
- routing follow-up actions
- publishing context back into workflow items

### Output branches are mode-specific

Branch names are part of the public node contract. Your workflow logic should rely on them explicitly.

### Trigger items include PBX metadata

Trigger outputs typically include `json.sipPbx`, which carries IDs you will need later.

## Trigger Mode: `Trunk Event`

### Purpose

Use this mode to:

- receive inbound calls from an external SIP trunk
- optionally register the trunk on workflow start
- optionally request workflow-controlled call recording

### Main parameters

| Parameter | Required | Meaning |
| --- | --- | --- |
| `Trunk Ref` | Yes | Stable public name of this trunk trigger |
| `Credential for SIP Connection` | Recommended | SIP credential used for trunk signaling and registration |
| `Register On Start` | No | If enabled, the runtime sends REGISTER at activation time |
| `Global Call Recording` | No | If enabled, the trigger can emit a `Record` branch that expects `Respond To Record` |

### Trunk options

If `Register On Start` is enabled:

- `Registration Expires (Seconds)`
- `REGISTER Headers`

If `Global Call Recording` is enabled:

- `Respond To Record Timeout (Seconds)`

### Output branches

| Branch | When it appears |
| --- | --- |
| `Call` | Always |
| `Record` | Only when `Global Call Recording` is enabled |

### `Call` branch payload

Typical fields:

- `eventType`
- `ref`
- `legId`
- `callId`
- `direction`
- `from`
- `callerNumber`
- `callerName`
- `to`
- `called`
- `raw`

`raw` is a normalized object intended for workflow inspection. Header keys and nested raw keys are normalized to public camelCase-style names.

### `Record` branch payload

Typical fields:

- `eventType`
- `recordRequestId`
- `kind`
- `ref`
- `legId`
- `callId`
- `direction`
- `from`
- `callerNumber`
- `callerName`
- `to`
- `called`
- `extension`

The output item also carries an internal response handle so `SIP PBX -> Respond -> Respond To Record` can resolve the request automatically.

### Typical follow-up flow

1. `Trunk Event` -> `Call`
2. `SIP PBX` -> `Call` -> `Answer`
3. `SIP PBX` -> `Media` -> `Play Audio`
4. `SIP PBX` -> `Call` -> `Wait For Event`

If recording is enabled:

1. `Trunk Event` -> `Record`
2. `SIP PBX` -> `Respond` -> `Respond To Record`

## Trigger Mode: `Extension Event`

### Purpose

Use this mode to:

- host extension registration inside n8n
- receive calls originating from registered extensions
- handle auth in one of three modes
- optionally request workflow-controlled recording for extension calls

### Main parameters

| Parameter | Required | Meaning |
| --- | --- | --- |
| `Extensions Ref` | Yes | Stable public name of this extensions trigger |
| `Auth Mode` | No | `Static`, `Digest First`, or `Raw` |
| `Global Call Recording` | No | Enables optional `Record` output branch |

### Auth modes

#### `Static`

The runtime authenticates directly against the configured static credentials.

Additional field:

- `Static Credentials`

Each static credential entry contains:

- `Username`
- `Password`
- `Extension`

No `Auth` output branch is created in this mode.

#### `Digest First`

The runtime uses a workflow-assisted auth path that still models digest authentication explicitly.

The trigger exposes an `Auth` branch and waits for `Respond To Auth`.

#### `Raw`

The workflow handles auth decisions through the `Auth` branch with minimal runtime assumptions.

Use this when you want the workflow to decide whether a request should:

- `allow`
- `verify_password`
- `not_applicable`
- `challenge`
- `deny`

### Extensions options

Depending on auth and recording settings, the `Options` collection can include:

- `Auth Timeout (Seconds)`
- `Respond To Record Timeout (Seconds)`
- `Transport`
- `Local Bind Port`
- `TLS Bind Port`
- `Local Bind IP`
- `Advertised IP`
- `Realm`
- `Username Prefix`
- `Continue On Auth Reject`

### Important option notes

#### `Transport`

The current UI exposes `UDP`.

#### `Username Prefix`

This narrows trigger applicability to SIP auth usernames that start with the given prefix.

Behavior details:

- The prefix is used only for trigger matching.
- The prefix is stripped only for static credential username lookup.
- Public `auth.username` and `raw` values remain unchanged.

#### `Continue On Auth Reject`

When enabled, the auth traversal does not stop immediately on a reject result such as a wrong password or workflow deny. The runtime keeps the last reject and only returns it if no later trigger allows or challenges the same request.

### Output branches

| Branch | When it appears |
| --- | --- |
| `Call` | Always |
| `Record` | Only when `Global Call Recording` is enabled |
| `Auth` | Only when `Auth Mode` is not `Static` |

### `Call` branch payload

Typical fields:

- `eventType`
- `ref`
- `legId`
- `callId`
- `direction`
- `extension`
- `from`
- `callerNumber`
- `callerName`
- `to`
- `called`
- `raw`

### `Auth` branch payload

Typical fields:

- `authRequestId`
- `ref`
- `requestType`
- `auth`
- `remoteIp`
- `remotePort`
- `transport`
- `localIp`
- `localPort`
- `raw`

`auth` is a flat object of string values such as:

- `username`
- `realm`
- `nonce`

The output item also carries an internal response handle for `Respond To Auth`.

### `Record` branch payload

Typical fields:

- `eventType`
- `recordRequestId`
- `kind`
- `ref`
- `legId`
- `callId`
- `direction`
- `extension`
- `from`
- `callerNumber`
- `callerName`
- `to`
- `called`

### Typical follow-up flows

For registration auth:

1. `Extension Event` -> `Auth`
2. `SIP PBX` -> `Respond` -> `Respond To Auth`

For extension-originated calls:

1. `Extension Event` -> `Call`
2. route the call like any other PBX leg

## Trigger Mode: `Queue Event`

### Purpose

Use this mode to receive queue lifecycle events from the daemon-owned queue engine.

This trigger does not place a caller into a queue by itself. Queue placement happens through the action `SIP PBX -> Queue -> Put Leg In Queue`.

### Main parameters

| Parameter | Required | Meaning |
| --- | --- | --- |
| `Queue Ref` | Yes | Stable public queue name |
| `Extensions` | Yes | Comma-separated operator extension numbers |

### Output branches

| Branch | Meaning |
| --- | --- |
| `Placed` | The leg was successfully placed into the queue |
| `Dispatch` | An operator became available and the daemon started routing |
| `Offline` | No operator was available after the queue logic exhausted the dispatch path |

### `Placed` payload

Fields:

- `ref`
- `legId`

### `Dispatch` payload

Typical fields:

- `ref`
- `mode`
- `dialId`
- `callerNumber`
- `callerName`
- `trunkRef`
- optional `legId`

`mode` is important. For callback-based re-entry, the queue can dispatch with `mode=callback`.

### `Offline` payload

Typical fields:

- `ref`
- `mode`
- optional `legId`

### Queue behavior notes

- Queue routing is daemon-owned.
- Operator extension lookup is resolved by extension number, not by a single explicit extensions ref.
- In same-workflow deployments, operator lookup spans matching extensions refs inside the same workflow scope.

## Trigger Mode: `AI Tool Call`

### Purpose

Use this mode to receive tool invocation requests from a live voice-agent session.

This trigger is the bridge between:

- an attached voice agent running on a WebSocket leg
- tool execution implemented as normal n8n workflow logic

### Main parameters

| Parameter | Required | Meaning |
| --- | --- | --- |
| `AI Tool Ref` | Yes | Stable tool routing name |
| `Respond Timeout (Seconds)` | No | How long the trigger waits for `Respond To AI Tool` |

### Output branches

| Branch | Meaning |
| --- | --- |
| `Request` | A tool call was requested by the live voice-agent session |

### `Request` payload

Typical fields:

- `ref`
- `aiToolRequestId`
- `aiLegId`
- `peerLegId`
- `flowParams`
- `toolParams`

The output item also carries an internal response handle for `Respond To AI Tool`.

### Typical follow-up flow

1. `AI Tool Call`
2. business logic
3. `SIP PBX` -> `Respond` -> `Respond To AI Tool`

