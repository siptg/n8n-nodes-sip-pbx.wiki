# Demo Walkthrough

This walkthrough is now split into three separate parts.

Reason:

- the standalone `minimal` examples are good building blocks
- but they should not pretend to form one global rising ladder
- some of them belong to different learning lines and only make sense when recombined later

## Start Here

1. [Demo Setup](Demo-00-Setup)
2. [Part 1. Queue to AI](Demo-Part-1-Queue-to-AI)
3. [Part 2. Routing and Outbound](Demo-Part-2-Routing-and-Outbound)
4. [Part 3. Combined Scenario](Demo-Part-3-Combined-Scenario)
5. [99. Full Demo](Demo-99-Full-Demo)

## Part Map

| Part | Focus | Result |
| --- | --- | --- |
| `Part 1` | queue waiting and offline AI handoff | one clean line from basic queue to AI receptionist |
| `Part 2` | extension-front-door and extension-originated outbound | one clean SIP routing line without queue/AI complexity |
| `Part 3` | recomposition of Parts 1 and 2, then recording, tools, and callback | the full assembled scenario |

## Examples

The walkthrough now consists of exactly eight examples:

| Part | File |
| --- | --- |
| `Part 1 / Step 1` | [part-1-step-1-trunk-to-queue-basic.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-1-step-1-trunk-to-queue-basic.json) |
| `Part 1 / Step 2` | [part-1-step-2-trunk-to-queue-with-ai-offline.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-1-step-2-trunk-to-queue-with-ai-offline.json) |
| `Part 2 / Step 1` | [part-2-step-1-internal-outbound.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-2-step-1-internal-outbound.json) |
| `Part 2 / Step 2` | [part-2-step-2-trunk-to-extension-and-internal-outbound.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-2-step-2-trunk-to-extension-and-internal-outbound.json) |
| `Part 3 / Step 1` | [part-3-step-1-routing-queue-ai-base.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-3-step-1-routing-queue-ai-base.json) |
| `Part 3 / Step 2` | [part-3-step-2-routing-queue-ai-recording.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-3-step-2-routing-queue-ai-recording.json) |
| `Part 3 / Step 3` | [part-3-step-3-routing-queue-ai-recording-tools.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-3-step-3-routing-queue-ai-recording-tools.json) |
| `Part 3 / Step 4` | [part-3-step-4-routing-queue-ai-recording-tools-callback.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/part-3-step-4-routing-queue-ai-recording-tools-callback.json) |

The canonical final workflow remains [99-full-demo.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/99-full-demo.json).
