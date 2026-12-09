---
title: Compliance
summary: 'Mote''s regulatory compliance and certification posture: education-privacy law, infrastructure certifications, DPA, and jurisdiction notes.'
type: facts
domain: trust
last-reviewed: 2026-12-09
review-interval: 180d
sources:
  - https://www.mote.com/privacy
  - https://www.mote.com/accessibility (accessibility statement updated 2026-05-15; checked 2026-12-09)
---

# Compliance

The regulatory and certification posture Mote stands behind. The authoritative
source is [mote.com/privacy](https://www.mote.com/privacy).

## What to surface (by surface type)

Different surfaces need different depth of compliance claims. Pick the
right set; never list everything in short-form copy.

| Surface | Default safe minimum | Add when relevant |
|---|---|---|
| **Short-form** (one-pager, email, social, sales follow-up, 250-400 word brief) | **FERPA, COPPA** | **GDPR** for European audiences; **Australian Privacy Act** for Australian audiences |
| **Long-form** (RFPs, district decks, security questionnaires) | FERPA, COPPA, GDPR, DPF | AWS hosting certifications (ISO 27001, SOC 2 Type 2, PCI DSS, FISMA; always stated as AWS's), SDPC, Student Privacy Pledge |
| **State-specific** (Maryland, Texas, California, etc.) | Default minimum + the relevant state statute | State Student Data Privacy Act if named |

**Rule of thumb**: COPPA and FERPA are *always* the headline. GDPR joins
them for European customers. Everything else is depth-on-request.

**Never assert a certification Mote doesn't actually hold.** When in doubt
on a specific claim, check this file's tables below.

## Education privacy & data protection

| Standard | Status |
|---|---|
| **FERPA** (US student privacy) | Compliant |
| **COPPA** (US child privacy, under 13) | Compliant |
| **GDPR** (EU data protection) | Compliant |
| **Australian Privacy Act** | Compliant |
| **EU-U.S. Data Privacy Framework (DPF)** | Certified participant |
| **UK Extension to the EU-U.S. DPF** | Signatory |
| **Student Data Privacy Consortium (SDPC)** | Member |
| **Student Privacy Pledge** | Signatory (since 2020) |

State-specific (US):

- **Maryland COMAR Title 13A** and the **Maryland Student Data Privacy Act:**
  compliant.

## Infrastructure certifications (via AWS)

Mote is hosted on Amazon Web Services, whose infrastructure is certified to
ISO 27001, SOC 2 Type 2, PCI DSS Level 1 and FISMA. These are AWS
certifications; AWS's SOC 2 report is available on request.

## Data Processing Agreement

Mote signs data privacy agreements (DPAs) with US districts, and uses the
Student Data Privacy Consortium (SDPC) agreements for both schools and
districts. For UK and EU schools, a GDPR-compliant DPA template is available on
mote.com/privacy. Contact `support@mote.com`.

## Jurisdiction notes

- **Canada (PIPEDA / provincial laws):** data is stored in AWS US West (Oregon),
  not Canada. Risk is mitigated by DPF certification, encryption in transit and
  at rest, contractual protections, and student-specific safeguards; a DPA is
  available. No data is sold (relevant to Alberta's POPA).
- **EU / UK:** DPF-certified including the UK Extension; DPA template available;
  data is processed only when necessary for service delivery, operations,
  support, or with user consent.
- **Australia:** compliant with the Australian Privacy Act.

## Related

- [privacy.md](./privacy.md): what's collected, retention, rights.
- [security.md](./security.md): infrastructure and breach response.
- [sub-processors.md](./sub-processors.md): third parties Mote uses.

## Accessibility reports (VPATs)

Mote publishes independent accessibility conformance reports at
[mote.com/accessibility](https://www.mote.com/accessibility) (statement updated
15 May 2026). That page is the source; link to it rather than attaching copies.
All four are VPAT 2.5 INTL reports:

| Product (name on the accessibility page) | Standards | Report date |
|---|---|---|
| Mote Chrome Extension, the sidebar ("moteSidebar") | WCAG 2.2, Section 508 and EN 301 549 | May 2026 |
| Mote Vocab, app.mote.com/mastery ("moteMastery") | WCAG 2.1 AA and EN 301 549 | May 2026 |
| Embedded voice recorder, now part of the Mote Chrome Extension ("moteClassic") | WCAG 2.1 AA and EN 301 549 | July 2024 |
| mote.com web portal | WCAG 2.1 AA and EN 301 549 | July 2024 |

- **Claim conformance only for the products and standards listed**, and say
  "independent accessibility reports (VPATs)", never "fully WCAG compliant".
- The Chrome Extension report names WCAG 2.2 without a level; don't add "AA"
  to it.
- Use current product names in copy (Mote Vocab, Mote Chrome Extension); the
  page still shows the old names, so give them in brackets if a buyer needs to
  match the files.
- **Mote PDF has no published report yet.** A Mote PDF VPAT has been mentioned
  internally, but don't claim it until it appears on mote.com/accessibility.

## Claims not to make

- Don't claim a **SOC 2 report for Mote itself**; only AWS holds one (see above).
- Don't claim WCAG conformance beyond the reports listed in
  [Accessibility reports (VPATs)](#accessibility-reports-vpats), and never say
  "fully WCAG compliant".
- **FERPA and COPPA always lead** on every surface. GDPR, the EU-U.S. Data
  Privacy Framework (UK Extension) and the Australian Privacy Act are for European
  and Australian audiences and RFPs.
