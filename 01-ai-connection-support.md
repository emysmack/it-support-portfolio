# Case 01: An AI-powered website cannot connect

**Practice scenario | Documentation-based analysis, not a tested product incident**

## Ticket

> I clicked Connect your AI, but the website won't respond. My AI subscription works on its own website.

**Impact:** One user cannot use the site's AI feature. Other users and services have not been checked.

## Initial customer reply

Hi,

I understand how frustrating this can be, especially when your AI account works elsewhere.

Could you tell me which browser and device you're using, and whether your AI wallet appears in the browser's extensions menu? If there's an error message or code, please include it with any account names, emails, keys or other personal information removed.

Let's check the connection before making any changes to your account.

## Troubleshooting flow

| Observed condition | Next step | What it tells us |
|---|---|---|
| No wallet detected | Confirm a supported setup using the official product guide; reload the page after installation or an extension update | Rules out a missing or stale browser connection |
| Wallet installed, but not connected | Ask the user to unlock privately and review the site's connection request | Separates account availability from permission to that site |
| Approval or sign-in window is pending | Ask whether the window opened; let the user complete any approval privately | Distinguishes a pending interaction from a failed connection |
| Connected but requests fail | Capture the exact error code, time and affected site; compare the provider's status and account availability | Narrows a request failure to the site, wallet, or upstream provider |
| Failure persists across a supported setup | Escalate with the environment, steps, expected/actual behavior and redacted evidence | Gives engineering a reproducible report |

**Safety:** Never ask for passwords, recovery phrases, API keys or screenshots that expose credentials. Do not request a reinstall, account reset or service purchase as the first step.

## Escalation example

- Environment: browser and version, OS, wallet version, affected site
- Expected: an approved AI connection enables a request
- Actual: user reports the connection is unavailable
- Status: awaiting browser, error code and scope details
- Requested engineering action: review only after a repeatable failure is established

## Close criteria

The user confirms the intended site can connect and return a normal response. If not, keep the ticket open and explain the next step.

## References

- [TensorPass help](https://tensorpass.app/help)
- [AI Connect JavaScript quickstart — connection states](https://tensorpass.app/docs/quickstart/javascript)

These public sources informed this hypothetical triage; this is not official TensorPass documentation and no live integration was tested.
