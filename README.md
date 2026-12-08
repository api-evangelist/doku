# DOKU

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

DOKU (PT Nusa Satu Inti Artha) is Indonesia's pioneering payment gateway, founded in 2007 and licensed by Bank Indonesia as a Category 1 Payment Service Provider. Its developer platform exposes a hosted Checkout API plus a full suite of Bank Indonesia SNAP (Standar Nasional Open API Pembayaran) endpoints for Virtual Account, e-Wallet, Direct Debit, QRIS, and Kirim (payout/disbursement), all settling in Indonesian Rupiah (IDR).

**Areas:** Payments · Payment Gateway · Fintech · Indonesia · SEA · SNAP · Virtual Accounts · Digital Wallet · QRIS · Direct Debit · Payouts

## DOKU on APIs.io

Everything profiled for DOKU is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/doku/](https://apis.io/providers/doku/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [DOKU Access Token API](https://apis.io/apis/doku/doku-access-token-api/) — SNAP B2B / B2B2C access-token issuance.
- [DOKU Checkout API](https://apis.io/apis/doku/doku-checkout-api/) — DOKU-hosted checkout page (non-SNAP).
- [DOKU Direct Debit & e-Wallet API](https://apis.io/apis/doku/doku-direct-debit-e-wallet-api/) — SNAP account binding and host-to-host debit for e-wallets and bank direct debit.
- [DOKU Payout API](https://apis.io/apis/doku/doku-payout-api/) — Kirim DOKU disbursement to bank accounts.
- [DOKU QRIS API](https://apis.io/apis/doku/doku-qris-api/) — SNAP QRIS Merchant-Presented Mode.
- [DOKU Virtual Account API](https://apis.io/apis/doku/doku-virtual-account-api/) — SNAP BI-SNAP Virtual Account lifecycle.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Doku Webhooks](https://apis.io/asyncapis/doku/doku-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [DOKU MCP Server](https://apis.io/servers/doku/doku-mcp-server/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [DOKU Agentic Access](https://apis.io/agentic-access/doku/doku-agentic-access/)

#### JSON Schema (9)

The data models the API reads and writes.

- [AccessTokenResponse](https://apis.io/schemas/doku/doku-access-token-response/)
- [AccountBindingRequest](https://apis.io/schemas/doku/doku-account-binding-request/)
- [Amount](https://apis.io/schemas/doku/doku-amount/)
- [CheckoutPaymentRequest](https://apis.io/schemas/doku/doku-checkout-payment-request/)
- [CheckoutPaymentResponse](https://apis.io/schemas/doku/doku-checkout-payment-response/)
- [CreateVaRequest](https://apis.io/schemas/doku/doku-create-va-request/)
- [DebitPaymentRequest](https://apis.io/schemas/doku/doku-debit-payment-request/)
- [QrisGenerateRequest](https://apis.io/schemas/doku/doku-qris-generate-request/)
- [SnapResponse](https://apis.io/schemas/doku/doku-snap-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Doku Context](https://apis.io/jsonld/doku/doku-context/)

#### Collections (12)

Postman and Open Collection request collections.

- [DOKU Payment Access Token API](https://apis.io/collections/doku/open-doku-access-token-api/)
- [DOKU Payment Access Token Checkout API](https://apis.io/collections/doku/open-doku-checkout-api/)
- [DOKU Payment Access Token Direct Debit & e-Wallet API](https://apis.io/collections/doku/open-doku-direct-debit-e-wallet-api/)
- [DOKU Payment Access Token Payout API](https://apis.io/collections/doku/open-doku-payout-api/)
- [DOKU Payment Access Token QRIS API](https://apis.io/collections/doku/open-doku-qris-api/)
- [DOKU Payment Access Token Virtual Account API](https://apis.io/collections/doku/open-doku-virtual-account-api/)
- [DOKU Payment Access Token API](https://apis.io/collections/doku/postman-doku-access-token-api/)
- [DOKU Payment Access Token Checkout API](https://apis.io/collections/doku/postman-doku-checkout-api/)
- [DOKU Payment Access Token Direct Debit & e-Wallet API](https://apis.io/collections/doku/postman-doku-direct-debit-e-wallet-api/)
- [DOKU Payment Access Token Payout API](https://apis.io/collections/doku/postman-doku-payout-api/)
- [DOKU Payment Access Token QRIS API](https://apis.io/collections/doku/postman-doku-qris-api/)
- [DOKU Payment Access Token Virtual Account API](https://apis.io/collections/doku/postman-doku-virtual-account-api/)

#### Overlays (7)

OpenAPI overlays, including conversational phrasing for each operation.

- [DOKU Access Token Api Phrasing Overlay](https://apis.io/overlays/doku/doku-access-token-api-phrasing-overlay/)
- [DOKU Checkout Api Phrasing Overlay](https://apis.io/overlays/doku/doku-checkout-api-phrasing-overlay/)
- [DOKU Direct Debit E Wallet Api Phrasing Overlay](https://apis.io/overlays/doku/doku-direct-debit-e-wallet-api-phrasing-overlay/)
- [DOKU Overlay](https://apis.io/overlays/doku/doku-overlay/)
- [DOKU Payout Api Phrasing Overlay](https://apis.io/overlays/doku/doku-payout-api-phrasing-overlay/)
- [DOKU Qris Api Phrasing Overlay](https://apis.io/overlays/doku/doku-qris-api-phrasing-overlay/)
- [DOKU Virtual Account Api Phrasing Overlay](https://apis.io/overlays/doku/doku-virtual-account-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [DOKU API Rules](https://apis.io/rules/doku/doku-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [DOKU Authentication](https://apis.io/security/doku/doku-authentication/)
- [DOKU Domain Security](https://apis.io/security/doku/doku-domain-security/)
- [DOKU Trust Center](https://apis.io/security/doku/doku-trust-center/)
- [DOKU Vulnerability Disclosure](https://apis.io/security/doku/doku-vulnerability-disclosure/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [DOKU Plans Pricing](https://apis.io/plans/doku/doku-plans-pricing/)
- [DOKU Price Estimates](https://apis.io/plans/doku/doku-price-estimates/)

#### Rate limits (1)

Published request limits.

- [DOKU Rate Limits](https://apis.io/rate-limits/doku/doku-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [DOKU Finops](https://apis.io/finops/doku/doku-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.doku.com/)
- [Documentation](https://developers.doku.com/)
- [Getting started](https://developers.doku.com/get-started-with-doku-api/user-registration)
- [Pricing](https://www.doku.com/en-us/pricing)
- [Sign up](https://dashboard.doku.com/bo/registration)
- [Support](https://help.doku.com/en/support/home)
- [Changelog](https://docs.doku.com/changelog)
- [Blog](https://www.doku.com/en-us/blog)
- [Compliance](https://docs.doku.com/security/licenses)
- [Terms of service](https://dashboard.doku.com/doku-agreement/terms-and-conditions)
- [Privacy policy](https://dashboard.doku.com/doku-agreement/privacy-policy)
- [GitHub](https://github.com/PTNUSASATUINTIARTHA-DOKU)
- [Status](https://status.doku.com)

## API Evangelist rating

**Kin Score 65.9** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 55.2 |
| Contract governance | 31.8 |
| Operational transparency | 42.9 |
| Developer ergonomics | 74.4 |
| Access clarity | 95.7 |

**Agent readiness 47.6** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | verified |
| Auth Clarity | bearer (partial credit) |
| Idempotency | documented (partial credit) |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 32.1** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/doku/](https://apis.io/providers/doku/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for DOKU: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/doku/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
