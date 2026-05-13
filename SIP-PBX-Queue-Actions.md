# SIP PBX Queue Actions

## Overview

The `Queue` resource controls daemon-owned queue placement, callback behavior, and queue statistics.

Available operations:

- `Put Leg In Queue`
- `Set Callback`
- `Get Queue Stats`

Queue routing is handled by the daemon, not by ad-hoc workflow races. This is one of the main design goals of the package.

## Relationship Between Queue Trigger and Queue Actions

The queue feature always uses both sides:

- `SIP PBX Trigger` in `Queue Event` mode publishes queue lifecycle events
- `SIP PBX` in `Queue` mode places callers into queues and queries queue state

## Operation: `Put Leg In Queue`

### Purpose

Adds a leg to a daemon-owned queue and lets the queue engine handle operator dispatch attempts.

### Required data

The action needs:

- a queue `ref`
- a `legId`

`ref` resolution behavior:

1. explicit `Queue Ref`
2. `item.json.ref`
3. `item.json.sipPbx.ref`

`legId` resolution behavior:

1. explicit `Options -> Leg ID`
2. `item.json.legId`
3. `item.json.sipPbx.legId`

### Parameters

Main field:

- `Queue Ref`

Options:

- `Leg ID`
- `Placement`
- `Rejoin Existing`
- `Retry Attempts`
- `Retry Cooldown (Seconds)`
- `Call Strategy`
- `Sequential Attempt Timeout (Seconds)`
- `Sequential Gap (Seconds)`
- `Caller Number`
- `Caller Name`
- `Custom SIP Headers`

### `Placement`

Values:

- `Back`
- `Front`

### `Rejoin Existing`

Default: enabled.

Meaning:

- if a queue entry already exists for the same trunk and caller number
- and its original leg is already gone
- the queue entry is reused instead of creating a second queue entry

This supports callback-style flows where:

1. caller waits in queue
2. caller hangs up
3. callback mode preserves queue position
4. caller calls back later
5. the queue entry is restored instead of duplicated

### `Retry Attempts` and `Retry Cooldown`

These control daemon-owned dispatch retry behavior.

- `Retry Attempts`: maximum number of retries after failed dispatch
- `Retry Cooldown (Seconds)`: delay before the next retry

If retries are exhausted, the queue trigger can emit the `Offline` branch.

### Output

Single `Result` branch with:

- `legId`

The actual queue lifecycle is then observed through the `Queue Event` trigger.

## Operation: `Set Callback`

### Purpose

Controls whether a queued caller should be preserved for callback mode when the original leg goes away.

### Parameters

Main field:

- `Callback Enabled`

Options:

- `Leg ID`

### Behavior

If enabled:

- when the caller hangs up, the queue entry switches to callback mode
- the next dispatch can arrive with `mode = callback`

If disabled:

- hanging up removes the entry from the queue

### Output

Single `Result` branch with:

- `legId`

## Operation: `Get Queue Stats`

### Purpose

Returns queue-level or caller-level queue metrics.

### Parameters

Main field:

- `Target`

Values:

- `Queue Ref`
- `Leg ID`

If `Target = Queue Ref`:

- use `Queue Ref`

If `Target = Leg ID`:

- use `Options -> Leg ID` or current item `legId`

### Output

Single `Result` branch with:

- `ref`
- `size`
- `averageWaitSeconds`
- `completedCount`
- `updatedAt`

Possible additional fields when caller-specific data exists:

- `legId`
- `position`
- `estimatedAnswerSeconds`

### How To Interpret It

`size`

- current number of active queue entries

`averageWaitSeconds`

- average queue wait duration

`completedCount`

- count of completed queue dispatches

`updatedAt`

- timestamp-like numeric update marker from the runtime

`position`

- current caller position when the query is leg-specific

`estimatedAnswerSeconds`

- runtime estimate for answer time when enough data exists

## End-to-End Queue Pattern

Typical queue workflow:

1. inbound trunk call arrives
2. answer caller
3. optional prompt or menu
4. `Put Leg In Queue`
5. `Queue Event -> Placed`
6. play hold music in background
7. `Queue Event -> Dispatch`
8. wait for operator leg result or bridge caller

