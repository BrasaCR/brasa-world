# BRASA Life Ledger and Open Ledger architecture

**Status:** Product and architecture proposal  
**Reviewed:** 28 December 2026  
**Scope:** BRASA Life Ledger, BRASA Open Ledger, 21 Rights report cards, life-safety reports, and AI use

## Purpose

BRASA needs a trusted, useful record of a person's activity across the systems they choose to use. The Life Ledger is the member-facing report card for that activity. The Open Ledger is the public, auditable view of how BRASA operates and handles business flows.

The two ledgers serve different audiences:

- **Life Ledger:** a member's private, portable record across Education, Business, Government, the 21 Rights, and Life Safety.
- **Open Ledger:** public evidence of BRASA's business flows, allocations, operating activity, and system-wide results. It must not expose named members' private activity.

The Life Ledger should help a person understand progress, find support, document achievements, and act on timely safety information. It should not create a single score of a person's value, rights, eligibility, or safety.

## Current BRASA baseline

The current GitHub branch introduces the two experiences on the homepage and provides a nonfunctional Life Ledger explainer. The underlying system still needs to be built.

- `open-ledger-dashboard.html` presents a whole-system total and a four-way allocation. It calls the BRASA ledger Worker and shows an empty ledger when the feed is unavailable.
- `open-ledger.html` is a synthetic simulator. Its figures are explicitly simulated and are not live member or business records.
- `how-to-begin.html` creates a confirmation and BRASA ID in browser JavaScript. It does not persist an account or create events for a Life Ledger.
- The dashboard code has a URL query path that sends an `id` value as a Worker scope. Worker-side authorization has not been verified. The existing phone-plus-date-of-birth ID must not be used as a bearer credential or public lookup key.

These limits should remain visible in product copy until real sources, identity, and access controls exist.

## What strong existing systems do well

| Pattern | Useful capability | BRASA adaptation |
|---|---|---|
| Estonia's Data Tracker | Shows people operations performed with their data and requires participating registers to emit a consistent usage protocol. | Add a member-visible access history: which organization or system accessed which record, for what stated purpose, and when. |
| W3C Verifiable Credentials and OpenID credential protocols | Separate issuer, holder, and verifier roles; enable signed claims and user-mediated presentation. | Make schools, businesses, and authorized government sources issuers; let the person hold or present selected credentials; verify issuer and proof before relying on claims. |
| 1EdTech Open Badges 3.0 and Comprehensive Learner Record 2.0 | Support signed achievements with issuer, criteria, evidence, and longitudinal learner records. | Use these formats for portable education and skills evidence instead of inventing a closed BRASA-only badge format. |
| Certificate Transparency (RFC 9162) | Uses append-only Merkle logs and consistency proofs to make public logs auditable. | Publish signed, privacy-safe Open Ledger batches and proofs. Do not put personal event details or reusable personal hashes in the public log. |
| OHCHR human-rights indicator framework | Distinguishes structural, process, and outcome indicators and emphasizes source, context, validation, and missing-data limits. | Build the 21 Rights report cards from evidence and support paths. Keep public/system indicators distinct from an individual's activity record. |
| OASIS Common Alerting Protocol (CAP) | Provides a common format for all-hazard alerts, updates, cancellations, timing, scope, and sources. | Normalize trusted warning feeds into Life Safety cards with source, affected area, issue/expiry time, status, and action. |
| EU Digital Identity Wallet and OpenID4VP | Emphasize user control, consent, and sharing only the claims needed for a specific purpose. | Give members purpose-specific sharing controls and a receipt showing what was shared with whom. |
| NIST Privacy Framework and AI RMF | Treat privacy and AI risk as ongoing governance and lifecycle work, including monitoring, response, appeal, and override. | Review each data use and AI feature before release, monitor after release, and provide a way to challenge or disable risky behavior. |

## Recommended architecture

### 1. Member identity and access

- Issue one globally recognized BRASA ID for a person across BRASA Education, Business, and Government. Keep the BRASA ID stable if a member changes phone number, SIM, carrier, device, or contact channel. Do not derive it from phone number or date of birth.
- Use the BRASA ID as the member-facing identifier, and keep authentication secrets and sensitive record access behind the identity service. A visible ID alone must not authorize access. Avoid publishing personal ledger data or exposing a lookup endpoint that reveals whether an ID belongs to a person.
- Treat a mobile phone as the expected access channel, including feature phones through USSD. Design enrollment, PIN entry, recovery, language, and session expiry for basic devices and intermittent connectivity. Plan carrier/USSD gateway integration and localized support.
- Verify control of the phone during enrollment and on number changes, but do not treat a phone number as the permanent identity. Provide account recovery for lost phones and SIM changes. Use transaction-bound confirmation and additional step-up authentication for sensitive actions where the device and channel support it; retain an accessible recovery path for basic-phone members.
- Offer stronger phishing-resistant sign-in options, such as passkeys, on devices that support them. These complement the basic-phone path and do not make smartphone ownership a condition of having a BRASA ID.
- Encrypt member records in transit and at rest, separate encryption keys from the record store, and record privileged access.
- Keep the detailed record private by default. Ask for explicit, informed, purpose-specific consent before sharing a credential or timeline excerpt.
- Provide an access history, export, correction/dispute path, consent withdrawal, and retention/deletion policy that is clear for each record type.

#### WhatsApp and email are channels, not identity authorities

BRASA should support WhatsApp and email as convenient channels for lessons, receipts, notices, statements, and credential links. They establish reachability or control of a channel; they do not prove that a receipt is genuine, that a person holds a role, or that an issuer's credential is trustworthy.

- WhatsApp can carry lessons, signed receipt links, and low-risk, transaction-bound confirmation challenges. If a login or action starts inside the same WhatsApp conversation, a second WhatsApp message is not an independent second factor.
- WhatsApp's own optional two-step verification protects the WhatsApp account. It does not authenticate a person to BRASA or authorize access to Life Ledger records.
- Email is useful for delivery, notices, backup contact, and account recovery workflows. Do not count email as BRASA's second authentication factor. NIST SP 800-63B-4 says email must not be used as an out-of-band authenticator.
- Use a passkey or another phishing-resistant authenticator for sensitive actions such as viewing or exporting the full Life Ledger, sharing rights or government records, changing recovery details, or approving financial actions. WhatsApp and email can notify the member about those actions.
- If a WhatsApp challenge is used to confirm a web session, bind it to that specific session and action; make it short-lived, single-use, rate-limited, and resistant to replay. Check number-porting, device-change, and other risk signals, and provide alternative authenticators.
- Never place a full credential, private ledger history, or secret in a notification preview or long-lived link. A receipt submitted by WhatsApp or email remains member-submitted until the issuing business or payment source verifies it.

### 2. Signed domain events and credentials

Every event should carry enough context for a person and a verifier to interpret it:

- opaque event identifier and member reference;
- domain and event type;
- event time and record time;
- issuer/source and source-system reference;
- schema/version and verification state;
- claim or outcome, with evidence reference where available;
- visibility and permitted purpose;
- consent or legal-basis reference where applicable;
- expiry, revocation, correction, or superseding-event reference.

Keep **source-verified**, **member-reported**, **imported**, and **AI-generated** information visually and technically distinct. A valid signature proves who issued a claim and whether it changed; it does not, by itself, prove that the claim is true or complete.

Prefer signed portable credentials for achievements and proofs. Keep authoritative personal or case data with the responsible source where practical, and store a verified credential or reference in the member's record rather than copying every source database into one central BRASA store.

### 3. Life Ledger report cards

Each card should show the same basic signals: current state, what the state means, evidence/source, last-updated time, missing or unavailable data, and the member's next available action.

- **Education:** courses, learning milestones, demonstrated skills, credentials, criteria, issuer, and evidence. Let the member export a transcript or selected credential.
- **Business:** business learning, verified milestones, work or service records, and connected transactions where the member is entitled to see them. Keep private financial details private unless there is a specific, consented reason to share.
- **Government:** service access, applications, receipts, and outcomes only when the responsible service provides an authorized integration. Show status and source; do not infer an official decision.
- **21 Rights:** link each right to information, relevant services/support, member activity, and documented outcomes or remedies. Keep a missing record separate from a denied right.
- **Life Safety:** show current alerts relevant to a member-selected place or area, source, issue time, expiry/cancellation, affected area, recommended action, and feed health. Do not require continuous precise location. “No alert received” must never be presented as “you are safe.”

### 4. A meaningful 21 Rights scale

Use the OHCHR structural/process/outcome distinction for country and system reporting. For the personal report card, use a **rights-support journey** that describes what BRASA has evidence for, not whether the person has earned a right:

1. **No information yet** — no relevant record is available; this does not mean the right is absent.
2. **Understand** — plain-language information and sources are available.
3. **Find support** — an applicable service, resource, or remedy path is identified.
4. **Take action** — the member records an application, service interaction, or support request.
5. **Outcome recorded** — an authoritative source or member-provided evidence records an outcome.
6. **Review or remedy** — appeal, complaint, correction, or further support is available or recorded.

Use separate labels for **verified**, **member-reported**, **not connected**, **data stale**, and **unknown**. If BRASA displays a progress number, label it as **record coverage or steps recorded**, never a score of the person or a finding that their right is fulfilled. It must not determine access, eligibility, or service priority.

### 5. Public BRASA Open Ledger

The Open Ledger should make the business model auditable without publishing personal histories. A useful public record includes:

- revenue and other inflows by period and category;
- expenses, transfers, and allocations with evidence references;
- the rules and formula versions used for each allocation;
- reconciled totals, timestamps, data source, and feed-health state;
- corrections, reversals, and unexplained variances;
- signed periodic snapshots and public inclusion/consistency proofs.

Use an append-only log for business records and corrections, but keep private payloads outside that public log. Public batches should omit personal identifiers, low-count categories, and data that could reveal a member through correlation. A hash is not anonymous if it can be linked back to a person.

### 6. AI that helps without becoming the source of truth

AI may summarize the member's records, explain a credential, identify a missing step, translate guidance, and suggest learning or support resources. It may also help BRASA identify service bottlenecks from permitted aggregate data.

For every AI suggestion:

- show which ledger records and source facts support it;
- show uncertainty, freshness, and when the model lacks information;
- let the member correct, ignore, or turn off the suggestion;
- never let a model create or change a verified event;
- never let a personal Life Ledger score make a consequential decision;
- do not train general models on identifiable member histories by default;
- treat any use for program improvement as a separate, understandable choice with data minimization and aggregation safeguards;
- monitor for bias, errors, security incidents, and harmful outcomes, with an appeal and override path.

## Rollout sequence

1. **Governance and threat model:** define record owners, purposes, visibility, retention, consent, corrections, abuse cases, and who can issue each claim.
2. **Identity and event envelope:** build secure member identity, source authentication, signed events, access logging, and export/correction flows before ingesting sensitive data.
3. **Education pilot:** implement Open Badges/CLR-compatible learning credentials and a member timeline.
4. **Rights and safety cards:** add OHCHR-aligned system indicators, clear personal support paths, and CAP-based alerts with feed-health labels.
5. **Business and government connectors:** connect only authorized, documented sources; make each source and permission visible.
6. **Public Open Ledger:** reconcile inflows, outflows, and allocations; publish signed period snapshots and privacy-safe audit proofs.
7. **AI assistant:** enable opt-in, least-privilege record access and source-linked suggestions after the underlying data is trustworthy.

## Acceptance criteria before real member data

- No phone-plus-date-of-birth identifier or publicly guessable ID can retrieve a personal record.
- Every member record has an identified source, timestamp, verification state, and visibility rule.
- Members can see access history, export records, correct disputes, and review or withdraw sharing permissions.
- The 21 Rights view labels unknown and missing data accurately and cannot be used as an eligibility score.
- Safety cards show official source, time, area, action, and feed freshness, and never imply absence of an alert means safety.
- Public Open Ledger totals reconcile to source records and reveal no member-level activity.
- AI outputs cite source events, do not author verified events, and have monitoring, appeal, and override mechanisms.

## Standards and sources

Reviewed 28 December 2026. Use stable final specifications as the interoperability baseline; monitor drafts without making them mandatory dependencies.

- [W3C Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model/) — Recommendation. W3C VC Data Model 2.1 was a Working Draft at review time.
- [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0-final.html)
- [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0-final.html)
- [1EdTech Open Badges and Comprehensive Learner Records](https://www.1edtech.org/standards/open-badges)
- [Estonian Information System Authority: Data Tracker](https://ria.ee/en/state-information-system/people-centred-data-exchange/data-tracker)
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162.html)
- [OHCHR Global Human Rights Data Outlook](https://innovation.ohchr.org/ghro/)
- [OASIS Common Alerting Protocol 1.2](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2.html)
- [European Digital Identity Wallet](https://commission.europa.eu/topics/digital-economy-and-society/european-digital-identity_en)
- [NIST Privacy Framework](https://csrc.nist.gov/pubs/cswp/10/nist-privacy-framework-version-10/final)
- [NIST AI Risk Management Framework core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [WhatsApp Help Center: Two-step verification and passkeys](https://faq.whatsapp.com/1278661612895630/?cms_platform=web&locale=en_US)
- [Meta WhatsApp Business Account message templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates)
