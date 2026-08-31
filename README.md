# WEB100 Lead Intake — T3N enterprise agent

Superteam listing: [Try out new docs to build a trusted agent with T3N](https://superteam.fun/earn/listing/t3n-agent-build-challenge)

## What it does

Hotels, clinics, and law firms get inquiries by WhatsApp and email. Staff should **not** paste passports, medical notes, or case facts into a normal chatbot.

This agent is a **lead desk**:

1. Operator (or a website form) sends a redacted lead: city, service type, language, urgency, anonymous `lead_id`.
2. Status lives on Terminal 3 (`did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755`) so handover is one DID + one hosted card.
3. Raw PII is **not** logged in this repo or in the agent process. TEE KV maps are the intended store once the TypeScript `T3nClient` trust-manifest check is fixed (bug below).

Handover: T3N can keep hosting the card. We prefer they host it; the Node scripts are small and documented.

## Live identity (testnet)

| Item | Value |
| --- | --- |
| DID | `did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755` |
| Hosted card | https://cn-api.sg.testnet.t3n.terminal3.io/api/agent-card/did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755 |
| Cluster | `testnet` (`--env testnet`) |

Verify:

```bash
npx @terminal3/t3n-sdk whoami --env testnet
npx @terminal3/t3n-sdk did get did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755 --env testnet
curl https://cn-api.sg.testnet.t3n.terminal3.io/api/agent-card/did:t3n:5974083705dc5986c2b94926b6f3857c36c2d755
```

## Setup

1. Claim a key at https://go.terminal3.io/adk-community (shown once).
2. Put it in the **shell**, never in git:

```powershell
$env:T3N_API_KEY = "0x..."
$env:T3N_ENV = "testnet"
npm install
npx tsx quickstart.ts
```

The official CLI path (used for this submission) works today:

```powershell
npx @terminal3/t3n-sdk whoami --env testnet
npx @terminal3/t3n-sdk token balance --env testnet --json
npx @terminal3/t3n-sdk agent host-card --file agent-card.json --env testnet
```

## Bug faced (SDK vs CLI)

`@terminal3/t3n-sdk` **5.5.0** `fetchTrustedManifest("testnet")` throws:

`Trust manifest at https://cn-api.sg.testnet.t3n.terminal3.io/api/trust-manifest is malformed.`

The same URL returns HTTP 200 JSON:

- `cluster`, `version`, `peer_ids`, `rtmr3_allowlist`, `signed_at`, `signature`

The **CLI** (`npx @terminal3/t3n-sdk whoami`) authenticates with the same key. So this is a **client signature/schema check**, not a missing account.

`quickstart.ts` is the documented Node walkthrough. We left it in the repo so T3N can reproduce the bug. Workaround for builders: use the CLI until `fetchTrustedManifest` accepts the current manifest.

Request id from a direct GET of the manifest: `9ce22a7a-3aa7-4f83-b414-42b965d0c510`.

## Why this is maintainable

- One DID, one `agent-card.json`, no extra servers.
- No example.com placeholders in the live card.
- `.env.example` only. Real keys stay in the operator shell.
- WEB100 (hotels/clinics in Tangier) is the first customer profile; the same desk works for any intake form.

## Continue running vs handover

We can keep the DID live on testnet. **Prefer T3N to host** the card and listing page. If they want production, they re-claim credits and re-run `host-card` with `--env production`.
