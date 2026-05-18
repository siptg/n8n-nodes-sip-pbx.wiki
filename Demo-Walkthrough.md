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
| 1 | queue waiting and offline AI handoff | one clean line from basic queue to AI receptionist |
| 2 | extension-front-door and extension-originated outbound | one clean SIP routing line without queue/AI complexity |
| 3 | recomposition of Parts 1 and 2, then recording, tools, and callback | the full assembled scenario |

## Examples

The walkthrough now consists of exactly eight examples:

| Step | Description |
| --- | --- |
| 1.1 | [Part 1 / Step 1. Trunk to Queue Basic](Demo-Part-1-Step-1-Trunk-to-Queue-Basic) |
| 1.2 | [Part 1 / Step 2. Trunk to Queue With AI Offline](Demo-Part-1-Step-2-Trunk-to-Queue-With-AI-Offline) |
| 2.1 | [Part 2 / Step 1. Internal Outbound](Demo-Part-2-Step-1-Internal-Outbound) |
| 2.2 | [Part 2 / Step 2. Trunk to Extension and Internal Outbound](Demo-Part-2-Step-2-Trunk-to-Extension-and-Internal-Outbound) |
| 3.1 | [Part 3 / Step 1. Routing, Queue, and AI Base](Demo-Part-3-Step-1-Routing-Queue-AI-Base) |
| 3.2 | [Part 3 / Step 2. Routing, Queue, AI, and Recording](Demo-Part-3-Step-2-Routing-Queue-AI-Recording) |
| 3.3 | [Part 3 / Step 3. Routing, Queue, Recording, and AI Tools](Demo-Part-3-Step-3-Routing-Queue-AI-Recording-Tools) |
| 3.4 | [Part 3 / Step 4. Routing, Queue, Recording, AI Tools, and Callback](Demo-Part-3-Step-4-Routing-Queue-AI-Recording-Tools-Callback) |

The canonical final workflow remains [99-full-demo.json](https://raw.githubusercontent.com/wiki/siptg/n8n-nodes-sip-pbx/demo/99-full-demo.json).
