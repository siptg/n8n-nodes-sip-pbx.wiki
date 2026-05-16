## Overview

The `Call` resource contains operations that act on live PBX legs.

## Operations

| Operation | Purpose | Output branches |
| --- | --- | --- |
| `Ringing` | Start ringing for a leg. | `Result` |
| `Answer` | Answer a leg. | `Result` |
| `Hangup` | Hang up a leg. | `Result` |
| `Bridge` | Connect two live legs. | `Success` |
| `Unbridge` | Break an existing bridge and emit both sides. | `Orig`, `Peer` |
| `Wait Event` | Wait for DTMF, interruption, timeout, or end. | Dynamic rule branches plus static tail |

## Common Leg Resolution

Unless an operation explicitly asks for different fields, call actions resolve `legId` in this order:

1. explicit `Options -> Leg ID`
2. `item.json.legId`
3. `item.json.sipPbx.legId`

## Operation: `Ringing`

### Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `Options -> Leg ID` | No | Explicit target leg. Required only when the input item does not already carry a leg ID. |

### Output

| Branch | Fields |
| --- | --- |
| `Result` | `legId` |

## Operation: `Answer`

### Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `Options -> Leg ID` | No | Explicit target leg. Required only when the input item does not already carry a leg ID. |

### Output

| Branch | Fields |
| --- | --- |
| `Result` | `legId` |

## Operation: `Hangup`

### Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `Options -> Leg ID` | No | Explicit target leg. Required only when the input item does not already carry a leg ID. |

### Output

| Branch | Fields |
| --- | --- |
| `Result` | `legId` |

## Operation: `Bridge`

### Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `Leg A ID` | Yes | First live leg to bridge. |
| `Leg B ID` | Yes | Second live leg to bridge. |
| `Options -> Emit DTMF Events` | No | If enabled, the bridge still emits DTMF events into the workflow event stream. |
| `Options -> Relay DTMF` | No | DTMF relay method: `Disabled`, `Auto`, `RFC2833`, `SIP INFO`, `Inband`. |

### Output

| Branch | Fields |
| --- | --- |
| `Success` | `legIdA`, `legIdB` |

## Operation: `Unbridge`

### Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `Options -> Leg ID` | No | Explicit target leg. Required only when the input item does not already carry a leg ID. |

### Output

| Branch | Fields |
| --- | --- |
| `Orig` | `legId` of the leg you asked to unbridge. |
| `Peer` | `legId` of the bridged peer, when present. |

## Operation: `Wait Event`

### Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `Overall Timeout (Seconds)` | No | Maximum total wait time before the action takes the `Timeout` branch. |
| `DTMF Rules` | No | Fixed collection of `Pattern` + `Label`. Each label becomes its own output branch. |
| `DTMF Fallback` | No | If enabled, unmatched digits are emitted to a generic fallback branch. |
| `Multi-Digit DTMF Fallback` | No | If enabled, fallback capture continues across multiple digits until timeout or terminator. |
| `Terminator Digit` | No | Single digit that finalizes multi-digit fallback capture. |
| `Leg IDs` | No | Explicit wait target list. If empty, the node falls back to the current item leg. |
| `Options -> Interdigit Timeout (Seconds)` | No | Timeout between digits during fallback capture. |

### Output Branches

| Branch | When it appears | Meaning |
| --- | --- | --- |
| `<Rule Label>` | One per rule | Emitted when the received DTMF matches that rule's pattern. |
| `DTMF Fallback` | `DTMF Fallback = on` | Emitted for unmatched digits. |
| `Interrupt` | Always | Emitted when some other event interrupts the wait. |
| `Timeout` | Always | Emitted when overall timeout expires. |
| `Ended` | Always | Emitted when the leg ends. |

### Output Payload

| Branch | Typical fields |
| --- | --- |
| `<Rule Label>` | `legId`, `eventType = "dtmf"`, `digits` or matched digit payload, `label` |
| `DTMF Fallback` | `legId`, `eventType = "dtmf"`, `digits` |
| `Interrupt` | `legId`, `eventType`, interrupt-specific fields such as `digit`, `mediaId`, or bridge-related context |
| `Timeout` | `legId`, `eventType = "timeout"` |
| `Ended` | `legId`, `eventType = "ended"`, optional `reason` |
