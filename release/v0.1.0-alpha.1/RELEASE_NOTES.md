# Tiwizi Protocol v0.1.0-alpha.1 — Public Developer Preview (release candidate)

> **Candidate, not released.** No tag or GitHub release exists until the founder approves publication.

Tiwizi Protocol v0.1.0-alpha.1 is an experimental Developer Preview. It is not suitable for production
credentials, real personal data, regulated deployments or operational reliance. No independent security audit,
legal production approval or independent interoperability verification has been completed.

## What is in this preview

- **tiwizi-spec:** the frozen v0.1 draft profile for volunteer contribution credentials (W3C VC Data Model 2.0,
  Data Integrity `eddsa-rdfc-2022`, Bitstring Status List), JSON-LD context, JSON Schema, and a draft
  revision proposal awaiting decisions DP-1 to DP-10.
- **tiwizi-sdk-js:** TypeScript packages for Node 24: core model and validation, issuer (issuance, correction,
  revocation, status publication), verifier (separate outcomes for proof, issuer authorisation and status) and
  an SDK facade.
- **tiwizi-cli:** the `tiwizi` command for local issuance and verification, offline by default.
- **tiwizi-server:** HTTP API and reference server with a Docker quickstart using synthetic certificates.
- **tiwizi-verifier:** a web verifier that calls the verification API.
- **tiwizi-conformance:** portable vectors, official-suite runners, interoperability checks and
  cross-repository validation pinned by a coordinated release manifest.
- **docs, website, governance:** documentation portal, landing page source, decisions and proposed policies.

## Evidence (synthetic data, internal)

| Measure                                                                    | Result                                                                                        |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Engineering test executions across repositories                            | 507 (sdk 93, cli 70, server 139, verifier 136, conformance 30, docs 39) plus 9 website checks |
| Official W3C suite cases, library level                                    | 4,405: 3,382 passed, 291 recorded failures, 730 not applicable, 2 not executed                |
| Interoperability checks against an independent cryptography implementation | 42                                                                                            |
| Reference-server quickstart checks / web quickstart checks                 | 24 / 31                                                                                       |
| CI jobs across the nine repositories                                       | 27                                                                                            |

Counts are re-measured on the exact publication snapshots; the readiness report records the final numbers.

## Licensing

Apache-2.0 for software; CC BY 4.0 for the specification, governance documents, original documentation and
website content. Copyright 2026 Jawad Benhammou. Each repository's `REUSE.toml` gives path-level SPDX
identifiers; third-party material keeps its own licence.

## Not included

npm or container packages, a deployment, a domain, a package-namespace migration, any
specification change beyond frozen v0.1, any integration with an external organisation.

See [`../../KNOWN_LIMITATIONS.md`](../../KNOWN_LIMITATIONS.md).
