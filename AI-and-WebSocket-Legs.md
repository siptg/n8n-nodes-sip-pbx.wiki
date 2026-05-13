# AI and WebSocket Legs

## Overview

WebSocket legs are first-class PBX legs in this package.

That is the key design principle.

A WebSocket leg:

- has a `legId`
- belongs to a `dialId` when created by `Make Call`
- can be bridged
- can play and record media
- can participate in waits
- can host a voice agent

This is not a separate subsystem bolted onto SIP. It is part of the same leg model.

## Creating WebSocket Legs

Use:

- `SIP PBX` -> `Dial` -> `Make Call`
- `Mode = WebSocket`

Then choose one transport profile:

- `OpenAI Realtime`
- `Gemini Live`
- `Generic`

## Transport Profile: `OpenAI Realtime`

### Required credential

- `OpenAI API`

### Available fields

- `OpenAI Realtime Model`
- `OpenAI Realtime Voice`
- `OpenAI Input Transcription Model`
- `OpenAI Instructions`
- `OpenAI Prompt ID`
- `OpenAI Prompt Version`
- `OpenAI Prompt Variables JSON`
- `WebSocket Start Mode`

### Notes

- Model lists are loaded from the configured OpenAI credential.
- The package prefers realtime-capable models for the main session and transcription-capable models for input transcription.
- `OpenAI Prompt Variables JSON` must be valid JSON and must be an object.

## Transport Profile: `Gemini Live`

### Required credential

- `Gemini API`

### Available fields

- `Gemini Live Model`
- `Gemini Live Voice`
- `Gemini Live API Version`
- `Gemini Live Instructions`
- `WebSocket Start Mode`

### Notes

- Model lists are loaded from the configured Gemini credential.
- Only Live-capable Gemini models are offered by the node.

## Transport Profile: `Generic`

### Required field

- `WebSocket URL`

### Available fields

- `Generic WebSocket Headers JSON`
- `Generic WebSocket Initial Messages JSON`
- `Generic Outgoing Audio Event Type`
- `Generic Outgoing Audio Field`
- `Generic Outgoing Audio Sample Rate`
- `Generic Incoming Audio Event Types`
- `Generic Incoming Audio Field`
- `Generic Incoming Audio Sample Rate`

### Data contract

For generic transport, you define your own event envelope contract.

The node needs to know:

- which outgoing event type should carry audio from PBX to WebSocket
- which field inside that event carries the audio payload
- which incoming event types should be interpreted as audio from WebSocket to PBX
- which field inside those incoming events carries the audio payload

### JSON field requirements

- `Generic WebSocket Headers JSON` must be a JSON object
- `Generic WebSocket Initial Messages JSON` must be a JSON array

## `WebSocket Start Mode`

Shown for:

- `OpenAI Realtime`
- `Gemini Live`

Values:

- `Immediate`
- `Deferred`

### When to use `Immediate`

Use it when:

- the provider session should start as soon as the leg is ready
- you do not need to attach memory or tools first

### When to use `Deferred`

Use it when:

- you plan to run `Attach Voice Agent`
- memory and tool bindings should be loaded before the provider session begins

## `Attach Voice Agent`

### Purpose

Attaches voice-agent orchestration to a live WebSocket leg.

Use:

- `SIP PBX` -> `AI` -> `Attach Voice Agent`

### Inputs

This action has a special input contract:

- `main`
- optional `ai_memory` input, maximum one connection
- optional `ai_tool` inputs, multiple allowed

### AI leg resolution

The action resolves the AI leg ID in this order:

1. explicit `Options -> AI Leg ID`
2. `item.json.aiLegId`
3. `item.json.legId`
4. `item.json.sipPbx.aiLegId`
5. `item.json.sipPbx.legId`

### Memory behavior

If an `ai_memory` input is connected, the node expects a LangChain-style memory object that can support native structured persistence.

Practical requirements from the current implementation:

- `@langchain/core/messages` must be available
- the memory object must expose `chatHistory.addMessages`

If memory is connected:

- the node loads memory text when attaching the session
- the node asks the runtime for input transcription
- later conversation turns can be saved back into memory

### Tool behavior

Every connected `ai_tool` input is inspected for:

- `name`
- `description`
- a parameters schema

When the voice agent calls a tool:

- the runtime emits a tool-call stream event
- the node executes the matching tool binding
- the result is sent back to the voice-agent session

### Output

Single `Result` branch with:

- `legId`
- `eventType`
- optional `reason`

The returned event typically represents the terminal outcome of the attached voice-agent session for that leg.

## `Invoke AI Tool`

### What it is

`Invoke AI Tool` is not a normal executable action.

It exists to expose a node as an AI tool definition that can be connected to `Attach Voice Agent`.

### Main fields

- `AI Tool Ref`
- `Function Description`
- `Flow Parameters`
- `Function Parameters`

### `Flow Parameters`

These are values taken from workflow context and passed into the AI tool trigger as:

- `flowParams`

The model does not fill these in.

### `Function Parameters`

These define the arguments the model is allowed to supply.

Supported parameter types:

- `String`
- `Number`
- `Integer`
- `Boolean`

The model-supplied arguments are delivered to the AI tool trigger as:

- `toolParams`

## AI Tool Trigger Round Trip

The full flow is:

1. `Make Call` in `WebSocket` mode creates the AI leg
2. optionally `Bridge` connects it to a caller leg
3. `Attach Voice Agent` binds memory and tools
4. the voice agent requests a tool
5. `AI Tool Call` trigger emits:
   - `aiToolRequestId`
   - `aiLegId`
   - `peerLegId`
   - `flowParams`
   - `toolParams`
6. workflow performs business logic
7. `Respond To AI Tool` sends `Response Text` back to the model

## Recommended AI Patterns

Use `Deferred` start mode when:

- you need memory
- you need tools
- you want the provider session initialized only after workflow-side setup is complete

Use separate tool refs when:

- tools represent distinct business capabilities
- you want cleaner routing and easier debugging

Preserve the original item metadata when:

- you will later need `aiLegId`, `peerLegId`, or `aiToolRequestId`

