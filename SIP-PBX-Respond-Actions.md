# SIP PBX Respond Actions

## Overview

The `Respond` resource completes trigger-driven request-response workflows.

Available operations:

- `Respond To Record`
- `Respond To Auth`
- `Respond To AI Tool`

These actions are normally paired with trigger branches that generated:

- `recordRequestId`
- `authRequestId`
- `aiToolRequestId`

## Automatic Request ID Resolution

When you connect a `Respond` action directly after the relevant trigger branch, the node usually resolves the request automatically from the hidden response handle attached to the item.

If that handle is missing, the node falls back to:

1. explicit `Options -> Request ID`
2. `item.json.<requestId>`
3. `item.json.sipPbx.<requestId>`

Best practice:

- preserve the original trigger item or at least keep the `json.sipPbx` block intact until you respond

## Operation: `Respond To Record`

### Purpose

Tells the runtime whether a trigger-initiated recording request should start, and if so, how it should be written.

This is used from:

- `Trunk Event -> Record`
- `Extension Event -> Record`

### Parameters

Main fields:

- `Record the call`
- `File Path`
- `File Format`
- `Split Channels`
- `Wait For Recording Completion`

Options:

- `Request ID`
- format-specific encoding options

### `Record the call`

If enabled:

- the workflow accepts the recording request
- you must supply file path and format details

If disabled:

- the runtime skips this recording request

### File formats

- `WAV`
- `MP3`
- `Opus`
- `OGG`

### Additional options

For `WAV`:

- `WAV Sample Rate`
- `WAV Bit Depth`

For `MP3`, `Opus`, `OGG`:

- `Compressed Sample Rate`
- `Compressed Bitrate`

### `Split Channels`

When enabled:

- inbound caller audio is written to channel 1
- outbound PBX audio is written to channel 2

### `Wait For Recording Completion`

When enabled, the runtime can return completion details rather than only an acceptance acknowledgement.

### Output

Single `Result` branch.

Always includes:

- `recordRequestId`

May also include runtime-returned fields such as:

- `active`
- `legId`
- `filePath`
- `durationMs`
- `bytesProduced`

## Operation: `Respond To Auth`

### Purpose

Completes an auth request emitted by `Extension Event -> Auth`.

### Parameters

Main field:

- `Action`

Supported values:

- `Allow`
- `Verify Digest Password`
- `Not Applicable`
- `Challenge`
- `Deny`

Conditional fields:

- `Password`
- `Extension`
- `Status Code`
- `Reason`

Options:

- `Request ID`

### Action behavior

#### `Allow`

Use when the workflow decides the request should be accepted immediately.

Typically also provide:

- `Extension`

#### `Verify Digest Password`

Use when the workflow wants the runtime to verify digest auth using the supplied password.

Typically provide:

- `Password`
- `Extension`

#### `Not Applicable`

Use when this workflow should not make the final auth decision.

#### `Challenge`

Use when the request should be challenged explicitly.

Typically provide:

- `Status Code`

#### `Deny`

Use when the request should be rejected.

Typically provide:

- `Status Code`
- `Reason`

### Output

Single `Result` branch with:

- `authRequestId`

## Operation: `Respond To AI Tool`

### Purpose

Returns tool execution output text to the live voice-agent session.

This completes requests emitted by `AI Tool Call`.

### Parameters

Main field:

- `Response Text`

Options:

- `Request ID`

### Output

Single `Result` branch with:

- `aiToolRequestId`

### Important note

The value returned to the model is plain text from `Response Text`. If your internal workflow produces structured data, you should decide whether to:

- summarize it into natural language
- serialize it into compact JSON text yourself

