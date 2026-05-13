# SIP PBX Call Actions

## Overview

The `Call` resource contains operations that act on live call legs.

Available operations:

- `Ringing`
- `Answer`
- `Hangup`
- `Bridge`
- `Unbridge`
- `Wait For Event`
- `Global Recording`

## Common Input Rule

Unless an operation explicitly asks for different fields, call actions resolve `legId` in this order:

1. explicit `Options -> Leg ID`
2. `item.json.legId`
3. `item.json.sipPbx.legId`

If none of these exists, the action fails with `legId is required`.

## Operation: `Ringing`

### Purpose

Starts ringing for the target leg.

### Parameters

Required:

- `Options -> Leg ID` if the current item does not already carry a `legId`

### Output

Single `Result` branch with:

- `legId`

### Typical use

- receive a trunk call
- perform pre-answer logic
- signal ringing before deciding whether to answer

## Operation: `Answer`

### Purpose

Answers the target leg.

### Parameters

Required:

- `Options -> Leg ID` if the current item does not already carry a `legId`

### Output

Single `Result` branch with:

- `legId`

## Operation: `Hangup`

### Purpose

Ends the target leg.

### Parameters

Required:

- `Options -> Leg ID` if the current item does not already carry a `legId`

### Output

Single `Result` branch with:

- `legId`

## Operation: `Bridge`

### Purpose

Connects two live legs together.

This is how you join:

- caller to callee
- trunk leg to extension leg
- caller to WebSocket AI leg

### Parameters

Required:

- `Leg A ID`
- `Leg B ID`

Optional `Options`:

- `Emit DTMF Events`
- `Relay DTMF`

### `Relay DTMF` values

- `disabled`
- `auto`
- `rfc2833`
- `info`
- `inband`

### Output

Single `Success` branch with:

- `legIdA`
- `legIdB`

Important note:

- this output does not add a new `json.sipPbx` block
- keep the source items if you still need their existing metadata later

## Operation: `Unbridge`

### Purpose

Breaks an existing bridge and emits both sides separately.

### Parameters

Required:

- `Options -> Leg ID` if the current item does not already carry a `legId`

### Output branches

| Branch | Meaning |
| --- | --- |
| `Orig` | The leg you asked to unbridge |
| `Peer` | The other side of the bridge, if present |

### Payloads

Each emitted item contains:

- `legId`

## Operation: `Wait For Event`

### Purpose

Waits for a call-leg event and routes execution through branches.

This is the main IVR and DTMF routing primitive.

### Supported event outcomes

- exact DTMF rule match
- DTMF fallback capture
- media or call interruption
- timeout
- call ended

### Parameters

Main parameters:

- `Overall Timeout (Seconds)`
- `DTMF Rules`
- `DTMF Fallback`
- `Multi-Digit DTMF Fallback`
- `Terminator Digit`
- optional `Leg IDs`

Optional `Options`:

- `Interdigit Timeout (Seconds)`

### `Leg IDs`

You can wait on multiple legs at once by filling the `Leg IDs` fixed collection.

Resolution behavior:

- if `Leg IDs` is provided, those values are used
- otherwise the node falls back to the current item `legId`

### DTMF rules

Each rule requires:

- `Pattern`
- `Label`

Rules become output branches. Labels must be unique.

### Branch layout

The output layout is dynamic:

1. one branch per DTMF rule label
2. optional `DTMF Fallback`
3. `Interrupt`
4. `Timeout`
5. `Ended`

### Payload by branch

#### Matched DTMF rule branch

Payload:

- `legId`
- `eventType = "dtmf"`

Important detail:

- the matched-rule branch does not include `digits`
- digits are already implied by the rule that won

#### `DTMF Fallback`

Payload:

- `legId`
- `eventType = "dtmf"`
- `digits`

Use this when you want a catch-all branch for input that did not match explicit rules.

#### `Interrupt`

Payload:

- `legId`
- `eventType = "interrupt"`
- `reason`

#### `Timeout`

Payload:

- `legId`
- `eventType = "timeout"`

#### `Ended`

Payload:

- `legId`
- `eventType = "ended"`
- `reason`

### Practical behavior notes

- `timeoutSeconds = 0` behaves as an immediate overall timeout.
- `Multi-Digit DTMF Fallback` only matters when `DTMF Fallback` is enabled.
- `Terminator Digit` must contain exactly one DTMF character.
- If `Leg IDs` is empty and the current item does not carry a leg ID, the action fails.

### Typical IVR design

1. `Answer`
2. `Play Audio`
3. `Wait For Event`
4. route `Sales`, `Support`, `DTMF Fallback`, `Timeout`, or `Ended`

## Operation: `Global Recording`

### Purpose

Controls a recording that is already active for the leg at the call level.

This is not the same as starting a new `Record Audio` media job.

Use it to:

- `Pause`
- `Resume`

### Parameters

Required:

- `Action`

Optional `Options`:

- `Leg ID`

### Output

Single `Result` branch with:

- `legId`

## Choosing Between Call and Media Recording Features

Use `Global Recording` when:

- a trigger has already opened a call-level recording flow
- you need to pause or resume that recording

Use `Media -> Record Audio` when:

- you want an explicit media recording job
- you need binary/file/HTTP output choices
- you want blocking/background control

