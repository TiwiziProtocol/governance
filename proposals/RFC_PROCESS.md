# RFC Process — Draft

> **DRAFT — NOT ADOPTED.** Prepared for Developer Preview preparation. Pending approvals: founder, legal counsel, contributor-rights decision (DCO/CLA), and — where noted — independent review. Nothing here grants rights, opens a contribution programme, or authorises publication. Repository is private; data is synthetic.

## When an RFC is required

- Any change to frozen v0.1 identifiers: `urn:volunteer-protocol:v0.1:*`, `VolunteerContributionCredential`, the context `urn:volunteer-protocol:v0.1:context`, the schema `$id`, or package namespaces.
- Any change to proof formats or cryptosuites, status-list semantics, or verification-outcome semantics.
- Any change to `spec/` normative text, JSON-LD contexts or JSON schemas.
- Any new protocol feature (FD-08: expansion needs a separately reviewed specification).
- Changes to governance, release, versioning or licensing documents.

Bug fixes, documentation, tests and refactors that change no observable protocol behaviour do not need an RFC.

## Stages

1. **Draft** — author opens a document from [rfcs/0000-template.md](../rfcs/0000-template.md).
2. **Discussion** — reviewers comment; privacy, security and compatibility analyses are completed.
3. **Final comment period** — fixed window (length **TBD**) with a stated disposition.
4. **Decision** — accept, reject or defer, recorded with reasons by the maintainers (the TSC once chartered).
5. **Implementation** — tracked against the accepted RFC; tests required.
6. **Stabilised** — spec text updated; reference implementation and, where required, independent-implementation evidence recorded.

## Required content

Problem, alternatives considered, privacy and security analysis, objections and responses, compatibility and migration (including effect on historical credentials), test plan, and independent-implementation evidence plan.

## Normative language

Specification text uses **MUST**, **SHOULD**, **MAY** and negations only as defined by [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) as clarified by [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174): the words carry that meaning **only in capitals**. Keep normative requirements separate from reference-implementation choices and from informative text. Do not use capitalised keywords in explanatory prose.

## Evidence requirements

A feature is not "interoperable" until at least one **independent** implementation (not sharing the canonicalisation or crypto dependencies of the reference) passes the agreed vectors. Conformance claims need the suites run and recorded; see tiwizi-conformance `reports/STANDARDS_CONFORMANCE_REPORT.md`.

## Visibility

RFCs are discussed in public once the governance repository is public (founder approval required, see [`../policies/RELEASE_POLICY.md`](../policies/RELEASE_POLICY.md)). Pending founder decisions DP-1 to DP-10 have discussion drafts in [`../rfcs/pending/`](../rfcs/pending/). Numbering, labels and the repository location for RFCs are **TBD**.
