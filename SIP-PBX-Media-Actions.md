# SIP PBX Media Actions

## Overview

The `Media` resource controls playback, tones, recording, media waiting, and DTMF sending.

Available operations:

- `Play Audio`
- `Play Tone`
- `Record Audio`
- `Stop Media`
- `Wait Media`
- `Send DTMF`

## Common Input Rule

Most media actions resolve `legId` in this order:

1. explicit `Options -> Leg ID`
2. `item.json.legId`
3. `item.json.sipPbx.legId`

`Stop Media` and `Wait Media` can resolve `mediaId` from the current item when needed.

## Common Media Options

Depending on the operation, the `Options` collection can include some or all of:

- `Leg ID`
- `Media ID`
- `Stop Other Media`
- `Ducking Factor`
- `Execution Mode`
- `HTTP Method`
- `HTTP Headers`
- `Voice Threshold`
- `Voice Duration (ms)`
- `Silence Threshold`
- `Silence Duration (ms)`
- format-specific encoding settings

## Blocking vs Background

### Blocking

The action waits for a terminal event and uses branch routing.

Use it for:

- prompts followed by immediate logic
- short deterministic recordings
- tone playback that should block the workflow

### Background

The action returns immediately, usually with `mediaId`, and the daemon keeps the media running.

Use it for:

- hold music
- queue loops
- long-running recording
- asynchronous orchestration with `Stop Media` or `Wait Media`

## `Stop Other Media`

When enabled, the runtime stops other active media on the same leg before starting the new one.

This is useful when you want to guarantee that:

- a new prompt replaces old prompts
- a recording starts without overlapping background playback

## `Ducking Factor`

This controls how concurrent playback is mixed.

Behavior:

- `1` leaves the mix unchanged
- `0..1` attenuates lower-priority concurrent playback
- values above `1` boost this playback while the concurrent mix is scaled to a maximum gain of `1`

## Operation: `Play Audio`

### Purpose

Plays audio to a leg from one of three source types:

- `Binary`
- `File`
- `HTTP`

### Source type: `Binary`

Fields:

- `Binary Property`

The action reads base64 media data from the current item binary property.

### Source type: `File`

Fields:

- `File Path`

The path can be absolute or relative to the n8n host filesystem.

### Source type: `HTTP`

Fields:

- `URL`
- `HTTP Auth`
- optionally `Credential Type` or `Generic Auth Type`

HTTP auth modes:

- `None`
- `Predefined`
- `Generic`

HTTP options:

- `HTTP Method`
- `HTTP Headers`

The node normalizes the authenticated request before handing it to the runtime. In practice, this means the runtime receives the resolved URL and headers, not the original auth selector fields.

### Interrupt options

- `Interrupt On DTMF`
- `Interrupt On Voice`

If `Interrupt On Voice` is enabled, additional options appear:

- `Voice Threshold`
- `Voice Duration (ms)`

### Output behavior

#### Background mode

Single `Result` branch, typically with:

- `mediaId`
- `legId`

#### Blocking mode

Two branches:

- `Interrupted`
- `Completed`

`Interrupted` can include:

- `mediaId`
- `legId`
- `interruptReason`
- `digit`

`Completed` includes:

- `mediaId`
- `legId`

## Operation: `Play Tone`

### Purpose

Generates tones inside the daemon.

### Tone choices

Built-in presets:

- `Ringback`
- `Busy`
- `Congestion`

Or:

- `Custom`

### Custom tone syntax

Syntax:

`<freqs>/<durationMs>,...`

Examples:

- `440+480/2000,0/4000`
- `480+620/500,0/500`

Rules:

- use `+` to mix frequencies
- use `0` for silence

### Other parameters

- `Repeat Forever`
- `Interrupt On DTMF`
- `Interrupt On Voice`

If `Interrupt On Voice` is enabled:

- `Voice Threshold`
- `Voice Duration (ms)`

### Output behavior

#### Background mode

Single `Result` branch with the created `mediaId`.

#### Blocking mode, normal tone

Branches:

- `Interrupted`
- `Completed`

#### Blocking mode with `Repeat Forever = true`

Single `Interrupted` branch only.

This is intentional: an infinite tone is expected to stop only because something interrupted it.

## Operation: `Record Audio`

### Purpose

Starts an explicit recording media job.

### Main parameters

- `Interrupt On DTMF`
- `Interrupt On Silence`
- `Max Duration (Seconds)`
- `File Format`
- `Output Type`

### File formats

- `WAV`
- `MP3`
- `Opus`
- `OGG`

### Output types

- `Binary`
- `File`
- `HTTP`

### Output type: `Binary`

Fields:

- `Binary Property`

### Output type: `File`

Fields:

- `File Path`

### Output type: `HTTP`

Fields:

- `URL`
- `HTTP Auth`
- `HTTP Method`
- `HTTP Headers`

Auth modes:

- `None`
- `Predefined`
- `Generic`

As with `Play Audio`, the node resolves auth into normalized URL and headers before calling the runtime.

### Silence interruption

If `Interrupt On Silence` is enabled, the action also shows:

- `Silence Threshold`
- `Silence Duration (ms)`

### Format-specific options

For `WAV`:

- `WAV Sample Rate`
- `WAV Bit Depth`

For `MP3`, `Opus`, or `OGG`:

- `Compressed Sample Rate`
- `Compressed Bitrate`

### Output behavior

#### Background mode

Single `Result` branch, typically with:

- `mediaId`
- `legId`

#### Blocking mode

Branches:

- `Interrupted`
- `Completed`

Possible payload fields:

- `mediaId`
- `legId`
- `interruptReason`
- `digit`
- `filePath`
- `failed`

### Materialized binary output

When the runtime returns finished recording bytes, the node can materialize them into `item.binary` using the returned binary property name.

Practical implication:

- a blocking binary recording can leave you with both structured JSON metadata and a real binary attachment in the outgoing n8n item

## Operation: `Stop Media`

### Purpose

Stops media either by `mediaId` or by `legId`.

### Parameters

Main field:

- `Target`

Values:

- `Media ID`
- `Leg ID`

Options:

- `Media ID` or `Leg ID`
- `Reason`

### Output

Single `Result` branch with:

- `legId`
- optionally `mediaId`

Use `Target = Leg ID` when you do not know the exact media job but want to stop media affecting a leg.

## Operation: `Wait Media`

### Purpose

Waits for one or more media jobs to finish or be interrupted.

### Parameters

- `Timeout (Seconds)`
- optional `Media IDs`

Resolution behavior:

- if `Media IDs` is filled, those values are used
- otherwise the action falls back to `item.json.mediaId` then `item.json.sipPbx.mediaId`

### Output branches

| Branch | Meaning |
| --- | --- |
| `Interrupted` | Media ended because something interrupted it |
| `Timeout` | No terminal event arrived in time |
| `Completed` | Media finished normally |

### Payload behavior

`Interrupted` can include:

- `mediaId`
- `legId`
- `interruptReason`
- `digit`
- `filePath`

`Completed` can include:

- `mediaId`
- `legId`
- `filePath`
- `failed`

`Timeout` emits an empty payload by design. Do not assume `mediaId` or `legId` will be present on that branch.

## Operation: `Send DTMF`

### Purpose

Sends DTMF digits to a live leg.

### Parameters

Main field:

- `Digits`

Options:

- `Leg ID`
- `Method`
- `Duration (ms)`
- `Gap (ms)`

Supported methods:

- `Auto`
- `RFC2833`
- `SIP INFO`
- `Inband`

### Output

Single `Result` branch with:

- `legId`

The action output is intentionally minimal. Build logic from successful completion rather than expecting the sent digits or method to be repeated in the output item.

