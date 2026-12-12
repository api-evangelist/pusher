# Pusher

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

Pusher empowers developers with real‑time APIs that enable collaboration, communication, and live data experiences in web and mobile applications. Its flagship Channels product offers pub/sub messaging over WebSocket and HTTP, supporting public, private, and presence channels across multiple regions. Beams provides push notifications to iOS, Android, and web browsers via APNs, FCM, and Web Push. The platform is owned by MessageBird and delivers scalable, reliable services trusted by enterprises for dashboards, chat, geotracking, and more.

**Areas:** Real-Time · WebSocket · Pub/Sub · Push Notifications · Messaging

## Pusher on APIs.io

Everything profiled for Pusher is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/pusher/](https://apis.io/providers/pusher/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [Pusher Channels API](https://apis.io/apis/pusher/channels-api/) — Pub/sub channels over WebSocket (client) and HTTP (server publish). Public, private, and presence channels supported. WebSocket endpoint at…
- [Pusher Beams API](https://apis.io/apis/pusher/beams-api/) — Server API for sending iOS, Android, and Web push notifications via FCM, APNs, and Web Push.
- [Pusher Channels API](https://apis.io/apis/pusher/pusher-channels-api/) — The Channels API from Pusher — 3 operation(s) for channels.
- [Pusher Events API](https://apis.io/apis/pusher/pusher-events-api/) — The Events API from Pusher — 2 operation(s) for events.
- [Pusher Users API](https://apis.io/apis/pusher/pusher-users-api/) — The Users API from Pusher — 1 operation(s) for users.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Pusher Channels WebSocket Protocol](https://apis.io/asyncapis/pusher/pusher-asyncapi/)
- [Pusher Webhooks](https://apis.io/asyncapis/pusher/pusher-webhooks/)

#### Event channels (14)

Individual events and webhooks the provider emits.

- [channel/client_event](https://apis.io/channels/pusher/channel-client-event/)
- [channel/event](https://apis.io/channels/pusher/channel-event/)
- [pusher/connection_established](https://apis.io/channels/pusher/pusher-connection-established/)
- [pusher/error](https://apis.io/channels/pusher/pusher-error/)
- [pusher_internal/member_added](https://apis.io/channels/pusher/pusher-internal-member-added/)
- [pusher_internal/member_removed](https://apis.io/channels/pusher/pusher-internal-member-removed/)
- [pusher_internal/subscription_succeeded](https://apis.io/channels/pusher/pusher-internal-subscription-succeeded/)
- [pusher/ping](https://apis.io/channels/pusher/pusher-ping/)
- [pusher/pong](https://apis.io/channels/pusher/pusher-pong/)
- [pusher/signin](https://apis.io/channels/pusher/pusher-signin/)
- [pusher/signin_success](https://apis.io/channels/pusher/pusher-signin-success/)
- [pusher/subscribe](https://apis.io/channels/pusher/pusher-subscribe/)
- [pusher/subscription_error](https://apis.io/channels/pusher/pusher-subscription-error/)
- [pusher/unsubscribe](https://apis.io/channels/pusher/pusher-unsubscribe/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Pusher Agentic Access](https://apis.io/agentic-access/pusher/pusher-agentic-access/)

#### Collections (4)

Postman and Open Collection request collections.

- [Pusher Channels HTTP API](https://apis.io/collections/pusher/open-pusher/)
- [Pusher HTTP Channels API](https://apis.io/collections/pusher/open-pusher-channels-api/)
- [Pusher HTTP Channels Events API](https://apis.io/collections/pusher/open-pusher-events-api/)
- [Pusher HTTP Channels Users API](https://apis.io/collections/pusher/open-pusher-users-api/)

#### Overlays (3)

OpenAPI overlays, including conversational phrasing for each operation.

- [Pusher Channels Api Phrasing Overlay](https://apis.io/overlays/pusher/pusher-channels-api-phrasing-overlay/)
- [Pusher Events Api Phrasing Overlay](https://apis.io/overlays/pusher/pusher-events-api-phrasing-overlay/)
- [Pusher Users Api Phrasing Overlay](https://apis.io/overlays/pusher/pusher-users-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Pusher — asyncapi rules](https://apis.io/rules/pusher/pusher-asyncapi-spectral-rules/)
- [Pusher API Rules](https://apis.io/rules/pusher/pusher-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Pusher Authentication](https://apis.io/security/pusher/pusher-authentication/)
- [Pusher Domain Security](https://apis.io/security/pusher/pusher-domain-security/)
- [Pusher Trust Center](https://apis.io/security/pusher/pusher-trust-center/)
- [Pusher Vulnerability Disclosure](https://apis.io/security/pusher/pusher-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Pusher Plans Pricing](https://apis.io/plans/pusher/pusher-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Pusher Rate Limits](https://apis.io/rate-limits/pusher/pusher-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Pusher Finops](https://apis.io/finops/pusher/pusher-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.pusher.com/)
- [Documentation](https://pusher.com/docs)
- [Getting started](https://pusher.com/docs/channels/getting_started/javascript/?ref=docs-index)
- [Pricing](https://pusher.com/channels/pricing)
- [Blog](https://pusher.com/blog)
- [Security](https://pusher.com/security/)
- [Compliance](https://pusher.com/security/)
- [Terms of service](https://pusher.com/legal/terms-of-service)
- [Status](https://status.pusher.com/)

## API Evangelist rating

**Kin Score 38.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 54.3 |
| Contract governance | 11.4 |
| Operational transparency | 35.7 |
| Developer ergonomics | 33.3 |
| Access clarity | 25.5 |

**Agent readiness 25.8** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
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

**Regulatory alignment 22.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/pusher/](https://apis.io/providers/pusher/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Pusher: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/pusher/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
