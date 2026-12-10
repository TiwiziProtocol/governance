# Tiwizi Protocol — governance

Tiwizi Protocol (ⵜⵉⵡⵉⵣⵉ) is an open specification and open-source reference infrastructure for verifiable
volunteering and human contributions. Founded in Morocco. Built for the world.

This repository holds how the project is governed: founder decisions, open specification decisions, proposed
policies, the RFC process and release records.

> **Status: v0.1.0-alpha.1 Public Developer Preview candidate (experimental).** Not suitable for production
> credentials, real personal data, regulated deployments or operational reliance. No independent security
> audit, legal production approval or independent interoperability verification has been completed.
> Approved on 2026-12-10: the release policy, the licensing policy and DCO 1.1 for software contributions
> ([`approved/PUBLICATION_DECISIONS.md`](approved/PUBLICATION_DECISIONS.md)). Policies still marked
> **PROPOSED** are not in force.

## How to read this repository

Each document's authority comes from its folder or its status banner. A document never has more authority
than that.

| Location         | Authority                                                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `approved/`      | Founder-approved direction with its date and conditions. Direction is not a release approval.                                                   |
| `pending/`       | Open decisions. **All ten specification decisions (DP-1 to DP-10) are PENDING.**                                                                |
| `rfcs/pending/`  | Discussion drafts for DP-1 to DP-10. No authority.                                                                                              |
| `policies/`      | Proposed policies: release, licensing, contributor rights, specification contributions, vulnerability disclosure, trademark, maintainer review. |
| Root files       | Proposed community files: governance, maintainers, contributing, code of conduct, security, support.                                            |
| `proposals/`     | Earlier drafts still in use: charter, technical decision process, RFC process, versioning, an MPL evaluation.                                   |
| `decisions/adr/` | Engineering architecture decision records.                                                                                                      |
| `release/`       | Release notes, changelog and known limitations of each release candidate.                                                                       |
| `publication/`   | Publication approval matrix.                                                                                                                    |

## Index

- Publication decisions of 2026-12-10: [`approved/PUBLICATION_DECISIONS.md`](approved/PUBLICATION_DECISIONS.md)
- Founder decisions (public edition) and directions: [`approved/FOUNDER_DECISIONS.md`](approved/FOUNDER_DECISIONS.md),
  [`approved/FOUNDER_DIRECTIONS.md`](approved/FOUNDER_DIRECTIONS.md)
- Open specification decisions: [`pending/FOUNDER_DECISION_REGISTER.md`](pending/FOUNDER_DECISION_REGISTER.md) and
  [`rfcs/pending/`](rfcs/pending/README.md)
- Release policy, Track X (experimental publication) and Track P (production readiness): [`policies/RELEASE_POLICY.md`](policies/RELEASE_POLICY.md)
- Licensing: [`policies/LICENSING_POLICY.md`](policies/LICENSING_POLICY.md)
- Contributions: [`CONTRIBUTING.md`](CONTRIBUTING.md), [`policies/CONTRIBUTOR_RIGHTS_POLICY.md`](policies/CONTRIBUTOR_RIGHTS_POLICY.md),
  [`policies/SPECIFICATION_CONTRIBUTION_POLICY.md`](policies/SPECIFICATION_CONTRIBUTION_POLICY.md)
- Governance and maintainers: [`GOVERNANCE.md`](GOVERNANCE.md), [`MAINTAINERS.md`](MAINTAINERS.md),
  [`policies/MAINTAINER_REVIEW_GUIDELINES.md`](policies/MAINTAINER_REVIEW_GUIDELINES.md), [`proposals/CHARTER.md`](proposals/CHARTER.md)
- RFCs: [`proposals/RFC_PROCESS.md`](proposals/RFC_PROCESS.md), template [`rfcs/0000-template.md`](rfcs/0000-template.md)
- Security: [`SECURITY.md`](SECURITY.md), [`policies/VULNERABILITY_DISCLOSURE_POLICY.md`](policies/VULNERABILITY_DISCLOSURE_POLICY.md),
  [`templates/SECURITY_ADVISORY_TEMPLATE.md`](templates/SECURITY_ADVISORY_TEMPLATE.md)
- Names: [`policies/TRADEMARK_POLICY.md`](policies/TRADEMARK_POLICY.md)
- Conduct and support: [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), [`SUPPORT.md`](SUPPORT.md)
- Release candidate v0.1.0-alpha.1: [`release/v0.1.0-alpha.1/`](release/v0.1.0-alpha.1/RELEASE_NOTES.md),
  known limitations [`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md)
- Publication approval matrix: [`publication/PUBLICATION_APPROVAL_MATRIX.md`](publication/PUBLICATION_APPROVAL_MATRIX.md)

## Repositories

| Repository                                                                 | Responsibility                                                                           |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [tiwizi-spec](https://github.com/TiwiziProtocol/tiwizi-spec)               | Frozen v0.1 specification, JSON-LD context, JSON Schema; draft proposals                 |
| [tiwizi-sdk-js](https://github.com/TiwiziProtocol/tiwizi-sdk-js)           | TypeScript SDK: core, issuer, verifier and SDK packages                                  |
| [tiwizi-cli](https://github.com/TiwiziProtocol/tiwizi-cli)                 | `tiwizi` command-line tool                                                               |
| [tiwizi-server](https://github.com/TiwiziProtocol/tiwizi-server)           | HTTP API, reference server, Docker deployment                                            |
| [tiwizi-verifier](https://github.com/TiwiziProtocol/tiwizi-verifier)       | Web verifier                                                                             |
| [tiwizi-conformance](https://github.com/TiwiziProtocol/tiwizi-conformance) | Vectors, official-suite runners, interoperability harnesses, cross-repository validation |
| governance                                                                 | This repository                                                                          |
| [docs](https://github.com/TiwiziProtocol/docs)                             | Documentation portal (not deployed)                                                      |
| [website](https://github.com/TiwiziProtocol/website)                       | Landing page (not deployed)                                                              |
| [.github](https://github.com/TiwiziProtocol/.github)                       | Organisation profile and default community files                                         |

## Not in this repository

Confidential agreements, legal advice, partnership material, internal security assessments, research notes
and the private development history are not here and must not be added. No organisation is a confirmed
partner, adopter, sponsor or endorser of the project.

## Licence

CC BY 4.0; Apache-2.0 for software scripts and CI in scripts/ and .github/ (`LICENSE-CODE`). Copyright 2026 Jawad Benhammou. See [`LICENSE`](LICENSE), [`LICENSE-CODE`](LICENSE-CODE), [`NOTICE`](NOTICE)
and [`REUSE.toml`](REUSE.toml) for path-level SPDX identifiers. Third-party material keeps its own licence:
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Names and logos are covered by the
[trademark policy](https://github.com/TiwiziProtocol/governance/blob/main/policies/TRADEMARK_POLICY.md), not by these licences.
