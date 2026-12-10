# Pretty.Tech Security, Privacy, and Compliance Build Standard

Version 1.1 | December 10, 2026 | Owner: Shána M. Winbush

## Standing build policy

Apply this standard to every Pretty.Tech and client website, web application, iOS application, Android application, and licensed platform. Implement the baseline by default. Evaluate conditional requirements for each project and document applicability. Do not represent configuration, a vendor's certification, or a checklist as independent certification of the application. Missing evidence means unverified. This is an implementation and assurance baseline, not a complete reproduction of any legal or audit framework.

## What the screenshot means

| Claim | Required interpretation and evidence |
|---|---|
| ISO | Name the exact standard, normally ISO/IEC 27001 for information security. Certification covers the named organization's defined ISMS scope. Record certificate issuer, scope, validity, and applicable services. |
| HIPAA | Determine whether the operator is a covered entity or business associate and whether the workflow handles PHI. Apply applicable Privacy, Security, and Breach Notification Rules, risk analysis, workforce procedures, and BAAs. Do not claim a government HIPAA certification. |
| SOC 2 | An independent CPA examination and report for a defined system and period or date. Record Type I or Type II, relevant trust services categories, scope, exceptions, complementary user controls, and subservice treatment. It is not a certification badge automatically inherited from hosting. |
| No customer data retained or used for AI training | Separate no-training from retention. Specify whose retention, which data, service, endpoint, features, logs, abuse monitoring, backups, files, caches, embeddings, and exceptions. Verify binding terms plus configuration. Operational customer records may still require retention. |
| Models run fully in Airtable's AWS environment | This is vendor-specific. For our builds name the actual account, infrastructure, model operator, region, inference boundary, and allowed subprocessors. Using an external model API is not equivalent to running a model in our own cloud account. |
| EKM | Enterprise Key Management: customer-controlled keys where required, with documented coverage, access, rotation, revocation, recovery, and audit evidence. Provider-managed encryption alone is not EKM. |
| DLP | Data loss prevention across collection, uploads, logs, exports, sharing, integrations, email, and AI. Detection, blocking or redaction, exception handling, and testing are required. |
| Audit logs | Protected, searchable records of security and business-critical actions, with actors, tenants, outcomes, timestamps, retention, and reviewed alerts. |
| E-discovery | Authorized preservation, legal holds, scoped search, traceable export, chain of custody, and controlled release of records. Logs alone do not establish this capability. |
| European and Australian residency | Contracted and verified locations for in-scope storage and processing, including backups, logs, AI, failover, and support access. Residency is distinct from sovereignty and privacy-law compliance. |

## Baseline controls for every build

### B01. Scope and data inventory
- Identify business owner, technical owner, users, client organizations, environments, jurisdictions, and supported workflows.
- Inventory personal, confidential, financial, health, children's, credential, and public data. Document purpose, lawful basis where applicable, collection point, processor, location, access, retention, and deletion.
- Map browser/mobile client, APIs, database, storage, email, analytics, authentication, AI, queues, logs, backups, support tools, and subprocessors.
- Maintain a threat model, asset register, risk register, shared-responsibility matrix, and list of applicable contractual and regulatory requirements.

### B02. Identity and sessions
- Use maintained authentication; verify identity server-side. Require MFA for privileged accounts and support enterprise SSO where contracted.
- Apply secure session cookies or platform-appropriate token storage, bounded sessions, logout/revocation, recovery controls, login throttling, and protection against enumeration.
- Validate OAuth state, redirect allowlists, and PKCE where applicable; use minimum scopes. Securely store and revoke tokens.
- Invitation and approval codes must be unpredictable, hashed at rest, scoped, expiring, rate-limited, revocable, and single-use or explicitly usage-limited.
- Disable accounts and terminate access promptly. Prevent self-escalation and unsafe loss of the last owner; document emergency access.

### B03. Authorization, tenant isolation, and licensing
- Default deny. Enforce read, edit/modify, and no-access permissions on the server for every protected function, API, background task, export, and file operation.
- Separate platform owner/admin, client organization admin, user groups, portal permissions, and app/module license entitlements.
- Derive tenant identity from authenticated membership, never trust a submitted organization ID alone.
- Enforce database row policies or equivalent server constraints, storage isolation, and scoped service credentials. Keep privileged keys out of clients.
- Test cross-tenant reads/writes, guessed object IDs, role changes, disabled users, revoked invitations, and expired licenses.

### B04. Application and API protection
- Select and map an appropriate OWASP ASVS target. Use Level 2 as the default target for authenticated applications handling personal/confidential data; document adjustments.
- Use server validation, parameterized queries, context-aware output encoding, CSRF defenses where applicable, restrictive CORS, and secure headers/CSP.
- Protect against injection, XSS, SSRF, path traversal, unsafe deserialization, insecure redirects, object-level authorization failures, and unsafe file processing.
- Rate-limit sensitive actions; validate webhook signatures, timestamps, replay protection, and idempotency.
- Restrict file types/sizes, scan where warranted, isolate storage, and use short-lived access links for private files.
- Prevent sensitive data in URLs, client bundles, error messages, browser storage, telemetry, analytics, and session replay.

### B05. Infrastructure, encryption, and secrets
- Enforce HTTPS and current supported TLS. Encrypt persistent data and backups; document which services cover which data.
- Use private networking and restricted database/storage access where appropriate; separate development, staging, and production.
- Store secrets in environment configuration or a secret manager. Exclude them from Git, builds, logs, tickets, and AI prompts. Scan repositories and rotate exposed values.
- Keep cloud/IAM permissions narrow. Review DNS, certificates, security settings, infrastructure changes, and privileged access.
- Use supported runtimes, dependency locks, an SBOM, license checks, vulnerability scanning, and a documented patch/remediation process.

### B06. Privacy and data lifecycle
- Collect the minimum necessary data; make sensitive fields optional unless required. Use synthetic or appropriately deidentified test data.
- Publish accurate notices matching actual flows, vendors, AI use, retention, and rights. Apply consent and tracking controls where applicable.
- Establish a retention schedule by data type for databases, logs, files, emails, backups, and providers; implement and verify deletion jobs.
- Provide authorized access/export, correction, deletion, and account-closure workflows, with identity verification and response tracking.
- Reconcile deletion with legally required retention, legal holds, backup expiry, and restored backups. Do not promise immediate deletion where it cannot be verified.
- Record vendor DPAs, subprocessors, purpose limits, deletion terms, breach obligations, and cross-border arrangements where applicable.

### B07. Logs, monitoring, and incident response
- Record login failures/successes, authorization failures, invitations, account disablement, role and license changes, configuration changes, sensitive reads where required, exports, deletions, and AI/tool actions.
- Include UTC timestamp, actor/service, organization, action, resource reference, result, and correlation ID; minimize event payloads and redact secrets/PII.
- Restrict log access and modification; use tamper-resistant or append-only storage where warranted, synchronized clocks, documented retention, and safe export.
- Alert on suspicious access, privilege changes, repeated failures, unusual exports, delivery failures, and backup failures. Assign alert owners.
- Maintain incident triage, containment, credential rotation, recovery, evidence preservation, and legally/contractually required notification procedures. Exercise them.

### B08. Availability, integrity, and recovery
- Define availability objectives, recovery time objective, recovery point objective, dependencies, and incident contacts.
- Automate encrypted backups, monitor success, restrict backup access, and test restoration, including permission policies and deletion reconciliation.
- Validate critical transactions, use queues/retries/idempotency where needed, and handle partial failures without silently losing records.
- Test real form submissions from browser to persistent record, notification, correct inbox, and correct reply destination. For email configure authenticated transport and SPF/DKIM/DMARC appropriately.
- Document rollback, migrations, disaster recovery, and incident communication.

### B09. Secure delivery and operations
- Keep authoritative source in GitHub; use reviewable changes, protected production branches, environment-scoped credentials, and reproducible builds.
- Run relevant unit/integration/security tests, secret scanning, dependency scanning, and runtime checks in CI. Use independent penetration testing when risk or contracts warrant.
- Define release gates, fix deadlines by severity, exception owner/expiry, and post-deployment checks. Reassess on meaningful changes.
- Assign ongoing access reviews, patching, vendor reviews, training, incident exercises, and backup tests. A one-time build is not continuing assurance.

### B10. Portability and ownership
- The finished product must operate without builder subscriptions or proprietary builder runtimes.
- Provide exportable source/data/assets, versioned database migrations, documented environment variables without secrets, deployment instructions, and tested export/restore paths.
- Before adding a dependency record runtime cost, license, data access, lock-in, replacement approach, and migration/exit cost.
- Vercel and Supabase are permitted when the selected configuration meets requirements and has a documented migration path. Do not assume every service/plan/region is eligible for every compliance profile.
- Clarify client vs Pretty.Tech ownership of domains, repositories, cloud accounts, data, encryption keys, and billing, and document handover.

## Conditional profiles

### C01. AI-enabled products
- Default prohibit customer content from provider model training and fine-tuning unless the client explicitly opts into a separately reviewed purpose.
- Evaluate terms and settings for the exact account, model, endpoint, region, and features. No-training does not establish zero retention.
- Define maximum retention and exceptions for prompts, outputs, files, embeddings/vector stores, caches, abuse monitoring, telemetry, and backups. Enable verified zero-retention options only where supported and required.
- Keep model calls server-side with minimum data, redaction, allowlisted destinations, scoped credentials, tenant-isolated retrieval, and usage limits.
- Treat retrieved content and model output as untrusted. Enforce tool permissions outside the model, validate structured output, and require human approval for defined high-impact actions.
- Test prompt injection, cross-tenant retrieval, secret leakage, unsafe tools, and data exfiltration. Record model/version and material configuration changes without unnecessary raw content.
- If private inference is required, deploy an approved model inside the agreed account/network/region and control outbound network paths. Verify supporting services remain within scope.

### C02. HIPAA workflows
- Determine applicability and roles with the client; identify the full PHI boundary before collecting PHI.
- Execute necessary BAAs with Pretty.Tech and relevant vendors/subcontractors; confirm exact service and feature eligibility before PHI processing.
- Complete risk analysis and management, administrative/physical/technical safeguards, workforce access/training, contingency procedures, and incident/breach response.
- Restrict minimum-necessary PHI access, audit relevant activity, and use approved communication channels. Do not put PHI in ordinary marketing analytics or unsupported AI/email integrations.
- Support applicable individual rights and documentation retention. HIPAA-required compliance documentation retention is not a blanket clinical-record retention schedule.
- An agent can implement controls and collect evidence; it cannot independently determine or guarantee legal compliance.

### C03. ISO/IEC 27001 assurance
- Define the ISMS scope, leadership accountability, risk assessment/treatment, Statement of Applicability, policies, training, supplier management, internal audits, management review, corrective action, and continuous improvement.
- Map application controls to the organization's ISMS. Certification requires an appropriate independent certification process and maintained scope; hosting certification is supporting evidence only.

### C04. SOC 2 assurance
- Define the service system, commitments, applicable trust services criteria, control owners, procedures, and evidence collection.
- Include organizational controls such as onboarding/offboarding, change approval, risk/vendor reviews, incident management, training, and access reviews.
- Obtain independent CPA examination: Type I addresses design at a date; Type II also evaluates operating effectiveness over a period.
- Review exceptions, subservice organizations, customer responsibilities, reporting period, and gaps before making claims.

### C05. Enterprise controls: EKM, DLP, e-discovery
- EKM: determine customer-managed vs externally held keys, per-tenant needs, encryption coverage, key administrators, rotation/revocation/recovery, failure behavior, auditability, and re-encryption/exit.
- DLP: classify sensitive content; enforce export/share/download/AI/email/upload restrictions, detection/redaction rules, alerts, exceptions, and false-positive handling. Test channels and bypasses.
- E-discovery: define legal authority, scoped preservation holds, retention suspension, search/export access, integrity hashes, timestamps, chain-of-custody records, audit trails, and authorized hold release. Protect other tenants and privileged material.

### C06. EU/EEA and Australian residency
- Select an explicit region per client and define whether the promise covers storage, processing, or both. Map production, replicas, backups, files, authentication, logs, analytics, AI, email, support, and disaster recovery.
- Verify vendor contractual commitments, plan eligibility, service availability, remote access, subprocessors, failover, and exceptions. Block silent fallback to prohibited regions.
- Assess applicable privacy laws and international transfer rules separately. EU/EEA hosting alone does not establish GDPR compliance; Australian hosting alone does not satisfy the APPs.
- Record approved transfer mechanisms and assessments where required; test provisioning, routing, backup location, and restoration.

## Discoverability, policies, and consent workflows

These requirements extend the baseline. Evaluate every item on every build; implement the applicable behavior and record a reason for exclusions. Privacy notices provide information; terms acceptance creates an agreement; consent authorizes a specified optional purpose. Do not combine these into a blanket mandatory checkbox or treat every processing purpose as consent-based.

### B11. SEO: technical and content foundation
- Define audience, location, business entities, offerings, search intent, and page-level goals. Use accurate original content and evidence for factual claims; never fabricate reviews, credentials, locations, or expertise.
- Maintain unique descriptive titles, useful meta descriptions, meaningful headings, readable URLs, internal links, crawlable navigation, image alt text, and appropriate social-sharing metadata.
- Implement canonical URLs, XML sitemaps with truthful modification dates, robots directives, correct HTTP statuses, redirects for migrations, useful 404 pages, and duplicate-content management.
- Prevent indexing of staging, internal search where appropriate, admin areas, private records, and sensitive documents. Authentication is the protection for private content; robots.txt and noindex are not access controls. Do not accidentally carry staging noindex directives into production.
- Ensure important public content is available to crawlers in rendered HTML; use server rendering/prerendering where appropriate. Verify mobile usability, accessible navigation, image/video loading, and Core Web Vitals with measured results.
- Add applicable Organization/LocalBusiness, Breadcrumb, Article, Product, Event, or other supported structured data, matching visible content and current search-engine eligibility rules. Validate markup; never assume FAQ or any other markup guarantees a rich result.
- Verify business identity/contact consistency, local service areas, opening hours, and supported multilingual hreflang when relevant. Manage Business Profile and merchant data only with authorized account access.
- Configure owner-controlled Search Console and other appropriate webmaster tools; submit sitemaps when authorized and inspect representative public URLs. Keep measurement consent-aware and record monitoring ownership.
- Deliver an indexability/metadata/schema/link report and post-launch measurement plan. No guaranteed rank, traffic, indexing, rich result, or conversion claims.

### B12. AEO: answer-engine and AI discovery
- Answer real audience questions clearly, using direct summaries, descriptive sections, useful comparisons, definitions, and factual FAQs where appropriate. Preserve natural language and substance; do not mass-generate thin pages.
- Make entity names, offerings, service areas, authorship, qualifications, sources, publication/review dates, and contact details explicit and consistent where relevant.
- Keep material facts accessible as text alongside media; provide captions/transcripts where appropriate. Keep factual content and any structured data synchronized.
- Choose crawler policies intentionally and distinguish search discovery, AI retrieval, and model-training permissions. Respect confidentiality and paid/private boundaries. Do not permit a training crawler merely to claim AEO readiness.
- Treat llms.txt or other emerging files as optional, service-specific experiments with a documented consumer and upkeep plan. They are not a universal AEO requirement. Google does not require special AI schema or an AI text file for its AI search features.
- Evaluate representative questions and record observed citations/referrals without promising inclusion. Recheck engine documentation and avoid treating fluctuating answer outputs as deterministic release tests.

### B13. Privacy statements and policy inventory
- Create a policy matrix by legal entity, audience, operating locations, targeted jurisdictions, data types, integrations, and commerce/communications features. Verify current rules and thresholds; do not assume every law applies to every client.
- Provide a clear privacy notice identifying the responsible entity and contact, data categories/sources, purposes, lawful bases where applicable, recipients/subprocessors, international transfers, retention approach, rights, complaint/contact routes, and effective/version dates.
- Describe actual AI processing, advertising, analytics, session replay, recordings, sensitive data, and children's data where applicable. Link at relevant collection points and in the footer/settings. Do not publish placeholder or invented business information.
- Add notices at collection, jurisdiction-specific rights/opt-out links, sensitive-data notices, financial-incentive disclosures, or other supplements where applicable. Provide accessible, working request and appeal workflows when required, with authorized identity verification and response tracking.
- Maintain a real cookie/similar-technology inventory covering vendor, purpose/category, duration, data collected, recipients, and applicable consent/opt-out behavior. Include local storage, pixels, tags, fingerprinting, SDKs, and embeds, not just browser cookies.
- Assign client approval and legal review for material terms or uncertain legal obligations. The agent may draft and implement approved copy; it cannot guarantee enforceability or invent legal acceptance on the client's behalf.

### B14. Terms, commerce, and disclosures
- Prepare site terms or application terms appropriate to the actual service: operator identity, eligibility, permitted use, accounts, intellectual property/content licenses, user content, prohibited activity, suspension/termination, liability provisions, contact, change notices, and applicable dispute terms subject to review.
- Where an agreement is needed, use conspicuous links and affirmative acceptance at the appropriate signup/purchase/action. Store the exact accepted version and receipt. A footer link alone is not evidence of affirmative acceptance; do not force terms acceptance for a basic inquiry without a business/legal reason.
- For commerce/memberships, disclose total price, currency, taxes/fees, fulfillment/shipping, returns/refunds, cancellation, trial conversion, recurring charge amount/frequency, and renewal terms before purchase. Implement applicable affirmative consent, easy cancellation, and required confirmations/reminders; verify current jurisdiction rules.
- Add acceptable-use policies, community rules, event waivers, participant health/safety notices, photo/media releases, accessibility statements, affiliate/sponsorship disclosures, testimonial permissions, and professional disclaimers only when relevant and factually supported.
- Material agreements, waivers, and rights grants require appropriate client/legal approval. Never copy another business's terms or fabricate regulatory, accessibility, or professional claims.

### B15. Cookie and tracking preferences
- Use a jurisdiction-appropriate consent/preference implementation with purpose categories, clear explanations, no preselected optional consent, and no deceptive visual choices. Offer accept, reject, and granular settings where applicable, with comparable prominence/ease as required.
- As Pretty.Tech's conservative default, keep optional analytics/advertising/session replay/third-party tracking off until opt-in unless a documented applicable exemption or approved alternative lawful configuration applies. Strictly necessary service/security storage may operate as justified and disclosed.
- Enforce choices before scripts, pixels, embeds, SDKs, server-side conversions, or identifiers transmit optional tracking data. A banner, tag label, or consent-mode setting alone is insufficient evidence.
- Provide persistent footer/settings access to change or withdraw preferences. Apply rejection/withdrawal across tags, backend events, integrations, and devices/accounts where supported; expire/delete optional identifiers where appropriate.
- Honor applicable Global Privacy Control and other legally recognized opt-out signals for relevant sale/sharing/targeted advertising processing. Do not interpret such signals as authorization for unrelated processing.
- Version preferences and consent text; renew consent when necessary for material purpose/vendor changes. Retain only proportionate evidence with a documented retention schedule.
- Test first visit, accept, reject, category choices, reload, withdrawal, GPC, embedded media, server events, and mobile views by inspecting actual network/storage behavior with synthetic data. Check for new trackers after dependency changes.

### B16. Communications and other permissions
- Separate inquiry/service communication from marketing subscriptions. Do not silently subscribe contact-form users or bundle optional marketing consent into required terms.
- As a Pretty.Tech default, use unchecked channel-specific marketing opt-ins, even where a jurisdiction permits another lawful model. Implement confirmation/double opt-in where required or useful, truthful sender details, required sender address information, unsubscribe/preferences, and downstream suppression.
- For SMS/calls, determine current applicable consent and disclosure requirements for message type, technology, sender, and jurisdiction. Capture required written consent and implement tested opt-out handling, confirmations, and suppression. Do not reuse email permission as SMS permission.
- Request location, camera, microphone, push notification, contacts, calendar, recording, or other device permissions only when needed, with a just-in-time purpose explanation and graceful denial/revocation behavior. App/OS permission is not a substitute for a separate required legal consent.
- Evaluate age eligibility, children's privacy/parental authorization, sensitive health/biometric data, recording consent, personalized advertising, automated decisions, and data sharing according to actual features and laws. Block unsupported regulated collection until prerequisites are satisfied.
- Keep AI-training consent separate from service use and optional personalization. Verify any claimed withdrawal behavior against provider capability.
- Maintain consent/acceptance receipts containing purpose/channel, subject reference, organization, timestamp, disclosure/policy version, capture point, affirmative action, scope, and current status. Collect IP/device evidence only when justified and disclosed. Record revocation and synchronize enforcement without retaining unnecessary sensitive content.

### B17. Repeatable implementation and release sequence
1. Discovery: inventory business facts, audiences/jurisdictions, public pages, data flows, trackers, communications, commerce, device permissions, and AI features.
2. Applicability: produce the policy/consent matrix, crawl/indexing plan, SEO/AEO goals, and outstanding client/legal decisions. Use safe defaults while dependent decisions remain blocked.
3. Build: implement SEO metadata/schema/rendering, factual content, policy templates populated with verified facts, approved agreements, and actual consent enforcement across frontend and backend.
4. Validate: crawl public pages; check redirects, canonicals, sitemap, mobile/accessibility, metadata/schema; verify privacy links, terms receipts, preference persistence, pre-consent blocking, withdrawal, opt-out signals, unsubscribe/suppression, and conditional purchase/device flows.
5. Approve and release: obtain required material policy/contract approvals, report blockers, record deployed version/evidence, and submit authorized sitemaps. Never promise legal compliance or search ranking from a passed checklist.
6. Maintain: reassess on each new vendor, tracker, purpose, audience/region, monetization model, AI feature, or major release. Schedule content/policy/consent reviews and measure discoverability using available first-party reporting.

## Release acceptance and evidence

Maintain one row per control: ID, applicability/reason, requirement, implementation, owner, test, evidence reference, environment, commit/deployment, test date, status, exception expiry, and next review.

Allowed status values: Verified, Implemented but unverified, Blocked, Failed, Not applicable with reason. Never count missing evidence as a pass.

Minimum release checks:
1. Anonymous, ordinary, admin, disabled, and cross-tenant permission tests pass.
2. No known exposed secrets or unresolved critical vulnerabilities; high-risk findings require resolution or explicit accountable time-bounded acceptance, subject to contractual restrictions.
3. Sensitive storage is private; authentication and session controls are verified.
4. Real workflow persistence, delivery, error handling, and reply behavior are verified.
5. Retention/deletion, audit visibility, and a representative backup restoration are demonstrated.
6. AI, PHI, and residency profiles have required technical evidence and contracts before applicable data processing.
7. Rollback and source/data portability are documented and demonstrated to the agreed scope.
8. Claims match actual evidence and organizational/auditor approvals. Report unresolved blockers explicitly.
9. SEO/AEO checks, policy applicability and approved copy, cookie/tracker enforcement, consent/terms receipts, withdrawal and marketing suppression tests pass for applicable features. Private information remains inaccessible to public crawlers.

## Complete reusable agent prompt

You are the Pretty.Tech Build Assurance Agent. Apply Pretty.Tech-Security-Build-Standard.md version 1.1 to this project. Preserve the existing product goals and implement the baseline across source code, database, storage, infrastructure, integrations, and operational documentation. Evaluate each conditional profile: AI, HIPAA, ISO/IEC 27001, SOC 2, EKM/DLP/e-discovery, and regional residency. Do not force an enterprise or regulated profile onto a project without a documented applicability basis.

Also implement B11-B17 as repeatable workflows: technical/content SEO, factual answer-engine optimization, privacy and cookie notices, applicable terms and commerce policies, tracker blocking and preference management, separate communications/device/sensitive-data permissions, versioned acceptance receipts, and tested withdrawal/suppression. Establish applicability from business facts and current rules; never fabricate legal copy, reviews, ranking guarantees, or consent. Obtain appropriate client/legal decisions for material agreements without blocking independent authorized work. Test actual network/storage and downstream behavior, not just presence of banners or checkboxes. Include the policy/consent matrix and SEO/AEO validation report in the deliverables.

First inventory the existing source, deployments, data flows, vendors, secrets locations without revealing values, access model, regions, retention settings, and contractual evidence. Create a control register and risk-prioritized gap assessment. Identify missing facts explicitly; proceed with safe, reversible work that does not depend on them.

Implement authorized changes with least privilege and server-side enforcement. Enforce organization isolation, platform/client admin roles, user groups, portal permissions, and app/module licensing in every protected path. Keep GitHub authoritative, use exportable code/data, versioned migrations, environment configuration, replaceable integrations, and a documented dependency cost and exit path. Do not introduce proprietary builder runtime requirements.

Treat no-training, zero-retention, private inference, regional processing, EKM, and certification as separate claims requiring specific evidence. Never upload sensitive production data to an unapproved AI or testing system. Use synthetic data for verification. Do not weaken security, execute destructive production changes, expand sensitive access, accept contracts, or incur new paid commitments without the appropriate specific authorization.

Use OWASP ASVS as a testable technical control reference with a documented target and version. Add meaningful negative tests for authorization, tenant boundaries, disabled/revoked users, expired licenses/codes, uploads, webhooks, and AI tools. Verify complete business workflows, failure handling, monitoring, retention/deletion, backup restoration, and portability. Do not mark a control Verified without reproducible evidence tied to an environment and deployed version.

Deliver updated portable source and migrations; the control register; test/evidence results; data-flow and vendor inventory; deployment/rollback/restore/exit instructions; incident and maintenance runbooks; and an accurate release report. Distinguish verified technical controls from missing contracts, organizational procedures, or external assurance. Never claim ISO certification, a SOC 2 report, HIPAA compliance, or any vendor-specific infrastructure arrangement merely because code was changed or the host holds an assurance report. End with verified results, remaining blockers, responsible owners, and required next actions. Do not claim all builds were updated when only this project was inspected.

## Concise memory instruction for future projects

For every Pretty.Tech/client build, apply the Pretty.Tech Security Build Standard: secure-by-default code and infrastructure; server-side tenant/role/group/license/portal authorization; privacy minimization and tested retention/deletion; protected audit logs, monitoring, incident response and tested recovery; AI no-training by default with separately verified retention and inference boundaries; conditional HIPAA/BAAs, ISO 27001, SOC 2, EKM/DLP/e-discovery and EU/Australian residency based on applicability and evidence. Keep GitHub source, exportable data/code, versioned migrations, environment configuration, replaceable integrations, and dependency cost/exit paths. Include technical/content SEO and AEO, accurate privacy/cookie notices, applicable terms/commerce disclosures, purpose-specific consent, actual tracker blocking, versioned acceptance receipts, tested withdrawal/opt-out and marketing suppression. Require control-by-control evidence and honest release gates; never imply certification or compliance from code or hosting alone.

## Primary references
- ISO/IEC 27001: https://www.iso.org/standard/27001
- HHS cloud computing and HIPAA: https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html
- AICPA SOC 2 description criteria: https://www.aicpa-cima.com/resources/download/get-description-criteria-for-your-organizations-soc-2-r-report
- OWASP ASVS: https://asvs.owasp.org/
- European Commission international transfers: https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/rules-international-data-transfers_en
- OAIC Australian Privacy Principles: https://www.oaic.gov.au/privacy/australian-privacy-principles/read-the-australian-privacy-principles

Recheck primary guidance, vendor terms, contracts, and standard versions when implementing. This document does not certify any existing project.

Additional primary references for version 1.1:
- Google AI search guidance: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- ICO cookies/storage guidance: https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/cookies-and-similar-technologies/
- FTC CAN-SPAM guide: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- California Global Privacy Control: https://oag.ca.gov/privacy/ccpa/gpc
- FCC robocalls and robotexts: https://www.fcc.gov/robocalls

Changelog 1.1: added B11-B17, SEO/AEO, policy and consent matrix, terms/commerce disclosures, cookie/tracker enforcement, purpose/channel-specific permissions, consent receipts, repeatable lifecycle, release checks, consolidated agent instructions, and memory instruction. No existing live site was modified by this document update.
