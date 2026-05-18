# Part 2. Routing and Outbound

This part stays entirely inside the SIP routing line.

## Steps

| Step | Import | Completes |
| --- | --- | --- |
| `1` | [Part 2 / Step 1](Demo-Part-2-Step-1-Internal-Outbound) | extension-originated outbound routing |
| `2` | [Part 2 / Step 2](Demo-Part-2-Step-2-Trunk-to-Extension-and-Internal-Outbound) | inbound trunk to extension plus extension-originated outbound in one workflow |

## Why This Works

Step 1:

- it gives the smallest possible outbound scenario from a registered extension
- there is no queue or AI state to obscure the dial/bridge behavior

Step 2:

- it combines the two stable SIP-routing lines without introducing queue logic
- this is the clean routing base that Part 3 will later extend with queue and AI behavior
