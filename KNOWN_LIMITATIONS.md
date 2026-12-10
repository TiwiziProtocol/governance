# Known limitations — Tiwizi Protocol v0.1.0-alpha.1

> Tiwizi Protocol v0.1.0-alpha.1 is an experimental Developer Preview. It is not suitable for production
> credentials, real personal data, regulated deployments or operational reliance. No independent security
> audit, legal production approval or independent interoperability verification has been completed.

## Assurance

- **No independent security audit or penetration test.** All security testing is internal.
- **No independent implementation of the protocol.** The 42 interoperability checks compare the reference
  implementation with one independent Python implementation of the cryptography (Ed25519, RDF canonicalisation,
  `eddsa-rdfc-2022`), not of the Tiwizi profile.
- **No W3C conformance claim.** Official W3C suites run at library level: 4,405 case executions, 3,382 passed,
  291 recorded failures (classified, all in third-party library behaviour), 730 not applicable, 2 not executed.
  Protocol-interface suites (VC-API endpoints) are not executed.
- **No legal review** of licences, the specification patent commitment, data protection, retention or notices.

## Specification

- v0.1 is a frozen **draft** profile. Ten specification questions (DP-1 to DP-10) are open; see
  [`rfcs/pending/`](rfcs/pending/README.md). Behaviour in those areas may change in the next version.
- Identifiers use a provisional URN namespace (`urn:volunteer-protocol:v0.1:*`), frozen for v0.1.
- Scope is volunteer contributions only; no other credential types.

## Software

- **Nothing is published to npm or a container registry.** Build from source.
- Package names use the frozen `@volunteer-protocol/*` scope; a migration to `@tiwiziprotocol/*` is proposed,
  not done, and npm scope availability is unverified.
- Reference server: single writer, file-based signing key (no KMS or HSM), no high availability, no end-user
  authentication, no encrypted backups, no audit-log shipping, no network-scale denial-of-service protection.
- Keys, tokens and certificates in tests, vectors and quickstarts are synthetic and published on purpose.
  Never reuse them.
- The web verifier and the documentation portal are not deployed. Accessibility is checked with automated axe
  tests only; no testing with assistive-technology users.
- Node.js 24 only. Real-HTTPS and browser test suites need Linux network namespaces and sudo.

## Project

- Licences: Apache-2.0 for software, CC BY 4.0 for specifications and documentation (copyright 2026 Jawad
  Benhammou). They grant no rights in the project names or logos. No legal review has been completed.
- **External pull requests are not accepted yet.** DCO 1.1 is adopted for software; contributions stay paused
  until a Code of Conduct contact is designated and the specification patent commitment is approved.
- One maintainer. No technical steering committee yet. No Code of Conduct contact designated yet.
- No guaranteed response times for issues or vulnerability reports. No bug bounty.
- Trademark: no search amounting to clearance and no registration; see `policies/TRADEMARK_POLICY.md`.
- **No organisation has adopted, integrated, piloted or endorsed Tiwizi Protocol.** There is no real-data pilot.
