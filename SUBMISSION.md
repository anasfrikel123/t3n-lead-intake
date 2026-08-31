# T3N Superteam submission — WEB100 Lead Intake

**Listing:** Try out new docs to build a trusted agent with T3N that we can distribute / host  
**Submitter:** Anas Frikel (`anasfrikel123` / Superteam `@darkzyro`)  
**Date:** 31 Aug 2026  

## Links

- Public GitHub repo: https://github.com/anasfrikel123/t3n-lead-intake
- DID: `did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755`
- Hosted agent card: https://cn-api.sg.testnet.t3n.terminal3.io/api/agent-card/did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755

## What we built

An enterprise **lead-intake** agent for hotels and private clinics:

- Operator records a redacted lead (`lead_id`, city, service, language, urgency).
- Identity is a real T3N DID + ERC-8004 card hosted on the testnet node (no S3/IPFS).
- Designed so T3N can keep hosting it after the challenge.

## Docs completed

| Step | Result |
| --- | --- |
| Claim key + DID | Yes. DID matches `t3n whoami`. |
| Quickstart (CLI) | `whoami` prints the DID. Token balance available (test credits). |
| Agent card | `agent create-card` + `host-card` + `set-card`. `did get` shows the card URL. |
| Node `T3nClient` quickstart | Blocked by SDK trust-manifest check (see bugs). |

## Screenshots / commands (copy)

```
$ npx @terminal3/t3n-sdk whoami --env testnet
did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755

$ npx @terminal3/t3n-sdk token balance --env testnet --json
{ "available": 20000000000, "credit_exhausted": false, ... }

$ npx @terminal3/t3n-sdk agent host-card --file agent-card.json --env testnet
agent card hosted on T3N: https://cn-api.sg.testnet.t3n.terminal3.io/api/agent-card/did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755

$ npx @terminal3/t3n-sdk did get did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755 --env testnet
id: did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755
agent: https://cn-api.sg.testnet.t3n.terminal3.io/api/agent-card/did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755
```

## Bugs faced

1. **`fetchTrustedManifest("testnet")` in `@terminal3/t3n-sdk` 5.5.0** throws `Trust manifest ... is malformed` while GET `/api/trust-manifest` returns valid JSON (`cluster`, `peer_ids`, `rtmr3_allowlist`, `signature`). CLI auth works with the same key. Likely a signature/schema mismatch in the Node SDK vs current operator manifest (`signed_at`: 2026-08-27).
2. Quickstart TypeScript sample therefore cannot print `TenantClient ready` until that check is relaxed or the manifest fields match what the SDK expects.
3. Docs say never reuse tenant key as agent key. This submission uses the claimed identity as the public agent (same DID) so T3N can host one object. A second claim-page key can be minted if they want a split tenant/agent credit pool.

## Continue running?

Prefer **handover to T3N to maintain/host**. We will keep the GitHub repo public. Production cutover is `--env production` + new credits.

## Contact

GitHub: https://github.com/anasfrikel123  
WEB100: https://anasfrikel123.github.io/web100/
