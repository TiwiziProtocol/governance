# Tiwizi Protocol charter — draft

> **DRAFT — NOT ADOPTED.** Prepared during multi-repository publication preparation. It needs founder
> approval and legal review before it has any effect. It grants no rights and creates no body. Where it
> restates founder direction it cites the decision; everything else is proposal.

## 1. Mission

Tiwizi Protocol (ⵜⵉⵡⵉⵣⵉ) is an open specification and open-source reference infrastructure for
interoperable, verifiable records of human contributions, starting with volunteer contributions
(FD-01, FD-08). Founded in Morocco. Built for the world (FD-02, FD-12).

## 2. Scope

In scope:

- the Tiwizi specifications (currently the frozen v0.1 volunteer contribution credential) and their
  vocabularies, contexts, schemas and test vectors;
- reference implementations (SDK, CLI, HTTP API and reference server, web verifier), conformance tooling
  and documentation;
- the processes that change them (RFCs, technical decisions, releases).

Out of scope: operating a mandatory central service or trust authority (FD-07), certifying third-party
products, and any processing of real personal data by the project itself.

## 3. Principles

1. **No mandatory central authority.** Verifiers apply their own trust policy (FD-07).
2. **Compatibility.** Frozen identifiers and formats are never changed in place; change requires a new
   versioned specification (see `VERSIONING_AND_COMPATIBILITY.md`).
3. **Honest claims.** No conformance, security, audit or adoption claim without evidence, and every
   claim states what was not checked.
4. **Separate outcomes.** Verification results are reported as separate outcomes, never as a single
   "verified" flag.
5. **Privacy by default.** Minimal data, pseudonymous subjects, synthetic data in all public materials.

## 4. Bodies and roles (proposed)

| Body or role                 | Proposed responsibility                                                   | Status                                           |
| ---------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------ |
| Founder                      | Strategic direction, stage transitions, final approval until a TSC exists | In place (FD-06)                                 |
| Maintainers                  | Day-to-day review and merge in one or more repositories                   | Proposed ([`MAINTAINERS.md`](../MAINTAINERS.md)) |
| Technical Steering Committee | Specification and cross-repository technical decisions, RFC acceptance    | Future; composition TBD                          |
| Security response team       | Private vulnerability handling                                            | Proposed ([`SECURITY.md`](../SECURITY.md))       |
| Code of conduct committee    | Enforcement of the code of conduct                                        | Proposed (`CODE_OF_CONDUCT.md`)                  |

## 5. Decision making

Technical decisions follow `TECHNICAL_DECISION_PROCESS.md`; protocol-affecting changes follow
`RFC_PROCESS.md`. Until a TSC is chartered, the founder is the final approver. Founder decisions are
recorded in `approved/` (in force) or `pending/` (open); nothing else records an approval.

## 6. Intellectual property (pending)

Licensing direction: Apache-2.0 for software, CC BY 4.0 for specifications (FD-04). **Not activated**:
no licence file is in force until counsel and the founder approve. Contributor rights are
proposed as a Developer Certificate of Origin plus a specification patent commitment ([`CONTRIBUTOR_RIGHTS_POLICY.md`](../policies/CONTRIBUTOR_RIGHTS_POLICY.md)), not yet approved. Trademark policy is proposed ([`TRADEMARK_POLICY.md`](../policies/TRADEMARK_POLICY.md)).

## 7. Amendment

This charter, once adopted, changes only by founder approval (later: TSC supermajority plus founder
confirmation, to be defined) after a public comment period of at least 14 days.
