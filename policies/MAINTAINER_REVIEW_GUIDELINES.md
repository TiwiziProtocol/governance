# Maintainer review guidelines

> **PROPOSED — awaiting founder approval.**

## Before merging any pull request

1. **Provenance.** Every commit has a valid DCO sign-off; third-party material has a compatible licence and is
   listed in `THIRD_PARTY_NOTICES.md`; substantial AI assistance is disclosed.
2. **Scope.** No new protocol feature in v0.1. Frozen identifiers (`urn:volunteer-protocol:v0.1:*`,
   `VolunteerContributionCredential`, the v0.1 context and schema identifiers, the proof format) are unchanged.
   Normative changes need an accepted RFC and a founder decision.
3. **Tests.** New behaviour has tests; no existing test is removed, skipped, weakened or replaced by a mock to
   make CI pass. Test counts in `EVIDENCE.md` are updated from actual runs.
4. **CI.** All required checks pass, including the secret scan. Scanner exceptions are narrow, documented and
   keep the canary test working.
5. **Security.** Changes to verification, status, key handling, network resolution, authentication or
   deployment get a second maintainer review when a second maintainer exists; until then the founder reviews
   and records the reasoning in the pull request.
6. **Privacy.** Synthetic data only. No real names, emails, keys, tokens or partner material in code, fixtures,
   logs or screenshots.
7. **Claims.** Documentation does not claim production readiness, audits, certification, W3C conformance,
   adoption or partnerships beyond recorded evidence.
8. **Cross-repository effects.** Changes that alter a pinned artifact follow the release coordination order
   (spec → sdk-js → cli/server → verifier → conformance → docs) and update the coordinated release manifest.

## Review conduct

Be specific, kind and prompt. Explain why a change is requested. Separate blocking issues from suggestions.
Apply the code of conduct to reviews as to everything else.

## Merging

Squash or rebase merges keep the history linear. The merge commit message keeps the sign-offs. Release
branches and tags are created only under the release policy.
