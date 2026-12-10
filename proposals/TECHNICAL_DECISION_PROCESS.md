# Technical decision process — draft

> **DRAFT — NOT ADOPTED.** Needs founder approval. Describes how technical decisions are proposed, reviewed
> and recorded across the Tiwizi repositories.

## Kinds of decision

| Kind                           | Examples                                                                              | Process                                       | Recorded in                                     |
| ------------------------------ | ------------------------------------------------------------------------------------- | --------------------------------------------- | ----------------------------------------------- |
| Normative (protocol-affecting) | Specification text, identifiers, contexts, schemas, proof formats, outcome vocabulary | RFC (`RFC_PROCESS.md`), then founder decision | `pending/` → `approved/`; tiwizi-spec changelog |
| Cross-repository engineering   | Dependency direction, artifact format, release manifest, supported runtimes           | Architecture decision record (ADR)            | `decisions/adr/`                                |
| Repository-local engineering   | Internal refactoring, tests, tooling                                                  | Pull request review                           | The pull request                                |
| Security-sensitive             | Fixes for undisclosed vulnerabilities                                                 | Private security process (`SECURITY.md`)      | Advisory after disclosure                       |

## Rules

1. **Frozen artifacts are never edited in place.** The v0.1 specification, context, schema, identifiers and
   proof format change only through a new versioned specification. tiwizi-spec CI enforces their digests.
2. **No silent normative change.** An implementation change that alters what conforming implementations
   must do needs an RFC, even when it looks like a bug fix.
3. **Lazy consensus for engineering.** An ADR or pull request is accepted when a maintainer other than the
   author approves and no maintainer objects within a stated review period (proposed: 3 working days for
   ADRs, none for repository-local changes).
4. **Evidence.** Every decision record lists the tests or evidence that support it and what remains
   unverified.
5. **Founder approval** is required for normative decisions, licence and contributor-rights decisions,
   stage transitions and publication. It is recorded only in `approved/`.
6. **Dependency direction.** Repositories depend only "downstream": tiwizi-spec → tiwizi-sdk-js →
   tiwizi-cli / tiwizi-server → tiwizi-verifier → tiwizi-conformance. A change that would add a reverse
   dependency needs an ADR.

## Open decisions

The ten specification decisions DP-1 to DP-10 are **PENDING** (`pending/FOUNDER_DECISION_REGISTER.md`).
No implementation change anticipates their outcome.
