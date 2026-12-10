# University of Twente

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

The University of Twente (Universiteit Twente, UT), founded in 1961 in Enschede, Netherlands, is a public technical research university. Its programmable footprint is small but, unusually for this cohort, not empty and not borrowed: the university operates one API of its own. The University of Twente Energy API at energyapi.utwente.nl publishes an OpenAPI 3.0.1 contract and a Swagger UI, requires no authentication, and serves historical electricity, gas, heat, water and solar metering for 103 named campus resources — with a CO2-equivalent mode computed against the Dutch national energy mix — from the university's own network. It backs the public Energy Data Platform at energydata.utwente.nl. Around that single owned contract, everything else is a relationship rather than an engineering artifact, and is recorded as such. The university runs its own SAML 2.0 identity provider on a Microsoft Entra ID tenant, registered in the SURFconext national federation with the Shibboleth scope utwente.nl — the strongest institution-operated surface it has after the Energy API. Its library is a Crossref member in its own name (prefix 10.3990). It publishes a live Erasmus Without Paper node declaring fifteen student-mobility APIs scoped to HEI ID utwente.nl. Its research information system, learning management system, student information system and research-data repository are all tenancies on Elsevier Pure, Instructure Canvas, CACI OSIRIS and 4TU.ResearchData respectively — real institutional facts, none of them the university's contract. There is no central developer portal, no API catalog and no published terms for the one API that exists. A previously catalogued OAI-PMH endpoint on the Pure host was re-probed on 2026-09-01 and does not respond; that claim has been corrected rather than carried forward.

**Areas:** University · Higher Education · Education · Technical University · Netherlands · Europe · Open Data · Energy · Sustainability · Research Data · Identity Federation · Student Mobility

## University of Twente on APIs.io

Everything profiled for University of Twente is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/university-of-twente/](https://apis.io/providers/university-of-twente/)** — or go straight to one of the APIs or properties below.

### APIs (10)

- [University of Twente Energy API](https://apis.io/apis/university-of-twente/energy-api/) — The university's own API, and the only contract in this profile it wrote. A public, unauthenticated REST service on the university's own network…
- [University of Twente SAML 2.0 Identity Provider (SURFconext)](https://apis.io/apis/university-of-twente/saml-idp-surfconext/) — The university's own SAML 2.0 identity provider, entityID https://sts.windows.net/723246a1-c3f5-43c5-acdc-43adb404ac4d/, running on a Microsoft Entra ID…
- [University of Twente Erasmus Without Paper Node](https://apis.io/apis/university-of-twente/ewp-mobility-node/) — A live Erasmus Without Paper discovery manifest served on a University of Twente hostname, declaring fifteen EWP APIs with every endpoint URL scoped to the…
- [University of Twente Library Crossref Membership](https://apis.io/apis/university-of-twente/crossref-membership/) — The University Library registers DOIs with Crossref in the university's own name. Crossref member 2372, "University Library/University of Twente", located…
- [UT Research Information (Elsevier Pure)](https://apis.io/apis/university-of-twente/pure-research-information/) — The university's research information system and publication repository, at research.utwente.nl with the back-office at ris.utwente.nl and persistent-URL…
- [University of Twente Canvas LMS Tenant](https://apis.io/apis/university-of-twente/canvas-lms/) — The university's learning management system, canvas.utwente.nl, a CNAME to utwente-vanity.instructure.com. Its LTI 1.3 platform JWKS at…
- [University of Twente OSIRIS Student Information System](https://apis.io/apis/university-of-twente/osiris-student-information/) — The registrar and course-registration system. osiris.utwente.nl redirects to utwente.osiris-student.nl, an institution-specific subdomain on CACI's OSIRIS…
- [University of Twente collections in 4TU.ResearchData](https://apis.io/apis/university-of-twente/4tu-researchdata/) — 4TU.ResearchData is the research-data repository the University of Twente co-founded, hosted and governed by TU Delft on the open-source djehuty platform at…
- [University of Twente llms.txt Programme Catalog](https://apis.io/apis/university-of-twente/llms-txt/) — A machine-readable study-programme document the university serves from its own web root at www.utwente.nl/llms.txt, addressed explicitly at language models.…
- [University of Twente Dashboard API](https://apis.io/apis/university-of-twente/university-of-twente-dashboard-api/) — The Dashboard API from University of Twente — 1 operation(s) for dashboard.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [University of Twente Agentic Access](https://apis.io/agentic-access/university-of-twente/university-of-twente-agentic-access/)

#### JSON Schema (9)

The data models the API reads and writes.

- [Building](https://apis.io/schemas/university-of-twente/building/)
- [Dashboard](https://apis.io/schemas/university-of-twente/dashboard/)
- [Data Point](https://apis.io/schemas/university-of-twente/data-point/)
- [Energy Response](https://apis.io/schemas/university-of-twente/energy/)
- [Measure](https://apis.io/schemas/university-of-twente/measure/)
- [Resource Response](https://apis.io/schemas/university-of-twente/resource/)
- [Result](https://apis.io/schemas/university-of-twente/result/)
- [Saving](https://apis.io/schemas/university-of-twente/saving/)
- [Dashboard](https://apis.io/schemas/university-of-twente/university-of-twente-dashboard/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [University Of Twente Context](https://apis.io/jsonld/university-of-twente/university-of-twente-context/)

#### Examples (3)

Example requests and responses.

- [University of Twente Energy Dashboard Example](https://apis.io/examples/university-of-twente/university-of-twente-energy-dashboard-example/)
- [University of Twente Energy Resources Example](https://apis.io/examples/university-of-twente/university-of-twente-energy-resources-example/)
- [University of Twente Energy Series Example](https://apis.io/examples/university-of-twente/university-of-twente-energy-series-example/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [University of Twente — openapi rules](https://apis.io/rules/university-of-twente/university-of-twente-openapi-spectral-rules/)
- [University of Twente API Rules](https://apis.io/rules/university-of-twente/university-of-twente-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [University of Twente Authentication](https://apis.io/security/university-of-twente/university-of-twente-authentication/)
- [University of Twente Domain Security](https://apis.io/security/university-of-twente/university-of-twente-domain-security/)
- [University of Twente Vulnerability Disclosure](https://apis.io/security/university-of-twente/university-of-twente-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [University of Twente Scopes](https://apis.io/scopes/university-of-twente/university-of-twente-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [University of Twente Plans Pricing](https://apis.io/plans/university-of-twente/university-of-twente-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [University of Twente Rate Limits](https://apis.io/rate-limits/university-of-twente/university-of-twente-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [University of Twente Finops](https://apis.io/finops/university-of-twente/university-of-twente-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.utwente.nl/en/)
- [Documentation](https://www.utwente.nl/en/sustainability/sustainability-on-campus/resources/open-data/)
- [API reference](https://energyapi.utwente.nl/)
- [Support](https://www.utwente.nl/en/service-portal/)
- [Blog](https://www.utwente.nl/en/news/)
- [Security](https://www.utwente.nl/en/cyber-safety/)
- [Terms of service](https://www.utwente.nl/en/about-our-website/disclaimer/)
- [Privacy policy](https://www.utwente.nl/en/about-our-website/)
- [GitHub](https://github.com/utwente)

## API Evangelist rating

**Kin Score 46.5** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 64.3 |
| Contract quality | 59.9 |
| Contract governance | 31.8 |
| Operational transparency | 19.0 |
| Developer ergonomics | 35.7 |
| Access clarity | 36.2 |

**Agent readiness 20.7** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | — |
| OpenAPI Examples | documented (partial credit) |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 48.0** — Education & Research

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/university-of-twente/](https://apis.io/providers/university-of-twente/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for University of Twente: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/university-of-twente/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
