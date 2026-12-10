# Release policy — experimental publication (Track X) and production readiness (Track P)

> **APPROVED by the founder on 2026-12-10** (decision D-08 in
> [`../approved/PUBLICATION_DECISIONS.md`](../approved/PUBLICATION_DECISIONS.md)). Finalises founder directions
> FDIR-01 and FDIR-03. Approving the policy does **not** pass any gate by itself.

## 1. Two separate questions

| Track | Question                                                                                                           | Who it serves                                                                 |
| ----- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| **X** | May people read, build, test and discuss the source and the draft specification, clearly labelled experimental?    | Developers, researchers, contributors, independent reviewers, ecosystem peers |
| **P** | May anyone rely on Tiwizi Protocol for real credentials about real people, in regulated settings or in operations? | Issuers and verifiers operating real services                                 |

Passing Track X says **nothing** about Track P. No Track X document, release note or web page may imply
production suitability, an independent audit, legal clearance for production use, W3C conformance or
independent interoperability verification.

## 2. Release classification

| Release                                       | Track   | Status                                                 |
| --------------------------------------------- | ------- | ------------------------------------------------------ |
| **v0.1.0-alpha.1 — Public Developer Preview** | X       | Candidate prepared; publication needs founder approval |
| Later alphas (v0.1.0-alpha.N)                 | X       | Same gates as alpha.1                                  |
| Public Beta, Pilot, Official Global Launch    | X and P | Need the Track P gates listed in section 5             |

Every Track X release must carry this statement on each public entry point (organisation profile, every
README, documentation home, website):

> Tiwizi Protocol v0.1.0-alpha.1 is an experimental Developer Preview. It is not suitable for production
> credentials, real personal data, regulated deployments or operational reliance. No independent security
> audit, legal production approval or independent interoperability verification has been completed.

## 3. Track X gates (all required for each experimental publication)

| Gate | Requirement                                                                                                                                             | Evidence                                                                                            | Approver                          |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------- |
| X1   | Clean publication history: no private development history, CI logs, confidential, personal or internal legal material in any commit that becomes public | Full-history content scan including nested archives; history assessment in the publication manifest | Maintainers, founder              |
| X2   | Secret scanning passes on the full history of every repository, including archive contents, with narrow, documented exceptions and a working canary     | gitleaks per repository plus the archive-content scan                                               | Maintainers                       |
| X3   | Every repository installs, builds and tests from a clean checkout; cross-repository validation passes against the exact candidates                      | Per-repository CI on the candidate commits; integration report                                      | Maintainers                       |
| X4   | Licences approved for the exact snapshots; copyright holder confirmed; NOTICE and third-party notices present                                           | Founder approval recorded; `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`                            | Founder (counsel where available) |
| X5   | Contribution terms approved before any external contribution is accepted                                                                                | Approved contributor-rights policy; DCO check configured                                            | Founder                           |
| X6   | Naming position: trademark policy adopted, or the preliminary search's risk explicitly accepted                                                         | Trademark policy; preliminary search record                                                         | Founder                           |
| X7   | Vulnerability disclosure works without placeholders: GitHub private vulnerability reporting enabled on every public repository; conduct contact named   | `SECURITY.md`; repository settings checked after publication                                        | Founder, maintainers              |
| X8   | The experimental statement (section 2) on every public entry point; known limitations published; no claim beyond evidence                               | Publication checklist                                                                               | Maintainers                       |
| X9   | No organisation named as partner, adopter, sponsor or endorser without its written authorisation                                                        | Content scan; founder confirmation                                                                  | Founder                           |
| X10  | Founder approval of the exact snapshots: repository, commit, visibility                                                                                 | Signed approval naming each commit                                                                  | Founder                           |

Track X does **not** include publishing packages to npm or container images to a registry. Each needs a
separate approval (package names and scope, licence metadata, provenance) and remains out of scope for
v0.1.0-alpha.1.

Pending specification decisions (DP-1 to DP-10) do **not** block a Track X release when their status and
implications are documented. They remain pending and are discussed in public.

## 4. What a Track X release may and may not say

May say: what exists; how to build, run and test it from source; the measured evidence (test counts,
interoperability checks, official-suite results with their failures); what is missing.

May not say: production-ready, secure, audited, certified, compliant, W3C-conformant, "used by", "trusted
by", "partnered with", or any adoption, usage or deployment figure.

## 5. Track P gates (unchanged substance; current verdicts)

| Gate | Requirement                                                      | Verdict on 2026-12-09                                                                                                                   |
| ---- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| P-A  | Core reference engineering complete                              | Verified for the synthetic scope only                                                                                                   |
| P-B  | Specification consistency                                        | Partial: DP-1 to DP-10 pending                                                                                                          |
| P-C  | Official standards conformance                                   | Partial: 3,382 of 4,405 library-level cases pass, 291 recorded failures; no protocol-interface suite executed; no W3C conformance claim |
| P-D  | Independent interoperability                                     | Not met: one independent library cross-check (42 checks), no independent implementation of the protocol                                 |
| P-E  | Internal security assessment                                     | Partial: internal, not independent                                                                                                      |
| P-F  | Independent security audit                                       | Not started                                                                                                                             |
| P-G  | Legal, privacy, licensing and governance approval for production | Not started                                                                                                                             |
| P-H  | Production operations readiness                                  | Not met                                                                                                                                 |
| P-I  | Approval for production use                                      | Not given                                                                                                                               |

No Track P gate may be marked passed without the named evidence and, for P-D, P-F and P-G, an external party.

## 6. Versioning of releases

Pre-releases use `0.1.0-alpha.N`. The frozen v0.1 specification is unaffected by software pre-release
numbers. A coordinated release is identified by the coordinated release manifest in tiwizi-conformance and by
the publication manifest that names every repository commit.
