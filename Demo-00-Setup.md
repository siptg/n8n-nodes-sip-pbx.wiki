# Demo Setup

This walkthrough uses the same real values baked into the canonical demo. It does not replace refs, HTTP URLs, or recording file paths with placeholders.

## What You Import

All walkthrough JSON assets live under `demo/` in the wiki repository.

The canonical source workflow is:

- [99-full-demo.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/99-full-demo.json)

The smaller examples are generated from that workflow and keep the same real values where possible.

## Environment Requirements

| Area | Values used by the demo |
| --- | --- |
| Trunk trigger ref | `external` |
| Extension trigger ref | `internal` |
| Queue refs | `support`, `sales` |
| Trunk credentials | username `trunk` and password `Passw0rd` |
| Extension credentials | `101`, `102`, `103` with usernames `user1`, `user2`, `user3` and password `Passw0rd` |
| Queue agents | `support -> 101,102`, `sales -> 102,103` |
| Recording paths | `/home/node/.n8n-files/recordings/...` |
| TTS prompts | Google Translate TTS URLs embedded in the workflow |
| Hold music | `https://streams.radiomast.io/ref-32k-mp3-mono` |
| AI transport profile | `openai_realtime` |

## What Must Exist in Your n8n Runtime

| Requirement | Why it is needed |
| --- | --- |
| self-hosted `n8n` | this package is designed for self-hosted use |
| installed `n8n-nodes-sip-pbx` package | all examples use the package nodes directly |
| a working daemon runtime for the package | triggers, media, queues, and SIP/WebSocket legs run in the daemon |
| a configured SIP environment that can reach the workflow | all SIP examples depend on live signaling/media |
| the `openai_realtime` WebSocket transport profile and its credentials | steps `05`, `06`, `07`, and `99` use it |
| write access to `/home/node/.n8n-files/recordings/` or an equivalent mounted path | recording steps write there exactly as configured |

## Import Model

The walkthrough now consists of eight fixed examples, grouped into three parts:

| File | Role |
| --- | --- |
| [part-1-step-1-trunk-to-queue-basic.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-1-step-1-trunk-to-queue-basic.json) | Part 1 basic queue |
| [part-1-step-2-trunk-to-queue-with-ai-offline.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-1-step-2-trunk-to-queue-with-ai-offline.json) | Part 1 queue with AI offline |
| [part-2-step-1-internal-outbound.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-2-step-1-internal-outbound.json) | Part 2 internal outbound |
| [part-2-step-2-trunk-to-extension-and-internal-outbound.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-2-step-2-trunk-to-extension-and-internal-outbound.json) | Part 2 combined routing step |
| [part-3-step-1-routing-queue-ai-base.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-3-step-1-routing-queue-ai-base.json) | Part 3 base assembly |
| [part-3-step-2-routing-queue-ai-recording.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-3-step-2-routing-queue-ai-recording.json) | Part 3 recording step |
| [part-3-step-3-routing-queue-ai-recording-tools.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-3-step-3-routing-queue-ai-recording-tools.json) | Part 3 tools step |
| [part-3-step-4-routing-queue-ai-recording-tools-callback.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-3-step-4-routing-queue-ai-recording-tools-callback.json) | Part 3 callback step |
| [99-full-demo.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/99-full-demo.json) | final full workflow |

Every step page or part page now explains not only what changes, but also why the selected node behavior works.

## Important Constraint

Because these examples intentionally keep the canonical values:

- you do not get placeholder-driven "paste and replace" onboarding
- you do get examples that exactly match the final demo and its docs

Use this walkthrough when you want to understand and reproduce the canonical demo behavior, then adapt it afterward to your own environment.
