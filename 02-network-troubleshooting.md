# Case 02: One workstation cannot reach an online service

**Practice scenario | Simulated help-desk ticket**

## Ticket

> A workstation in the training lab cannot open websites. Other computers seem to be working, and a class is about to begin.

**Impact:** One learner is blocked. The lesson may continue if a spare workstation is available.

## First response

Hi,

Let's get you back into the session. If another workstation is available, please use it while I check the affected computer. I'll start by finding out whether the issue is limited to this device or affects the wider network.

## Diagnosis plan

1. Verify the scope: ask if other websites fail, whether adjacent devices work, and whether the machine is using the expected network.
2. Inspect the physical connection or Wi-Fi association. Check the network status and whether a valid IP address and gateway have been assigned.
3. Where permitted, compare connectivity to the local gateway and an approved service. Distinguish a local connection problem from a DNS or application issue. A failed ping alone does not prove an outage.
4. If websites fail only by name, check the configured DNS settings and use approved diagnostic commands. Do not replace organization DNS settings without permission.
5. If a single browser fails, compare with a supported alternate browser or a clean session where permitted. Keep the user's existing bookmarks and data intact.
6. Apply the smallest appropriate reversible correction after identifying the issue. Record what changed and retest the original learning portal.

## Evidence and escalation

| Evidence | Record rather than assume |
|---|---|
| Scope | Affected device(s), services and time of onset |
| Configuration | Connection type, whether valid address/gateway received, approved DNS result |
| Comparison | Whether the same service works on another device |
| Actions | Each attempted check and its actual result |
| Handover | Relevant redacted output, user impact, next action for network support |

If multiple devices are affected, or the required fix needs privileged infrastructure access, escalate to the authorized network administrator. Do not make changes to switch, router or firewall settings without approval.

**Closure:** User can access the original portal, complete their task and confirms service is restored. No success is assumed in this simulated ticket.
