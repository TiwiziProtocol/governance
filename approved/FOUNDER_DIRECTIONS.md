# Founder directions given during publication preparation

These are directions the founder gave in writing during preparation for publication. They direct how
work is organised; they do **not** approve any release, licence, change of visibility or gate. Each entry
says what it does not authorise.

## FDIR-01 — Separate experimental publication from production readiness

**Recorded:** 2026-12-09, from the founder's multi-repository migration and public-launch preparation
directive.

**Direction:** Publishing the source as an _experimental_ project must be treated separately from
declaring the software _ready for production_. Experimental publication may be considered once its own
gates are met; production readiness keeps its own, stricter gates.

**What follows:** release gates are to be split into an experimental-publication track and a production
track. The original proposal
and is superseded by [`../policies/RELEASE_POLICY.md`](../policies/RELEASE_POLICY.md) (proposed, not yet approved).

**Does not authorise:** making any repository public, activating any licence, publishing to npm,
deploying anything, or treating any external assurance gate (independent security audit, legal approval,
independent interoperability, production readiness) as passed. The final visibility change needs a
separate founder approval of the exact publication snapshots.

## FDIR-02 — Repository structure

**Recorded:** 2026-12-09, same directive.

**Direction:** Split the development repository into these TiwiziProtocol repositories, kept private during
preparation: `.github`, `tiwizi-spec`, `tiwizi-sdk-js`, `tiwizi-cli`, `tiwizi-server`, `tiwizi-verifier`,
`tiwizi-conformance`, `governance`, `docs`, `website`. Do not rename or consolidate them without founder
approval. Preserve the original repository and its branches.

**Does not authorise:** public visibility, transfer or deletion of the original repository, relicensing,
normative changes or new protocol features.

## FDIR-03 — Publish an experimental Developer Preview before independent assurance

**Recorded:** 2026-12-09, from the founder's final open-source publication preparation directive.

**Direction:** Prepare Tiwizi Protocol for its first public, experimental open-source release,
**v0.1.0-alpha.1 — Public Developer Preview**, before independent security audits and production-readiness
assessments are complete, while stating its limitations transparently and following responsible
publication practices. The release is for developers, researchers, open-source contributors, independent
reviewers and potential ecosystem participants. It must not be presented as suitable for production
credentials, real personal data, regulated deployments or operational reliance.

**What follows:** the release policy in [`../policies/RELEASE_POLICY.md`](../policies/RELEASE_POLICY.md)
(approved on 2026-12-10) lets Track X gates be met without Track P gates. Pending specification decisions
(DP-1 to DP-10) do not block the Developer Preview when their implications are documented.

**Does not authorise:** changing the visibility of any repository, activating any licence, migrating the
package namespace, publishing to npm, deploying anything, or declaring any external assurance gate passed.
Each of these needs the founder's explicit approval; the decisions taken on 2026-12-10 are in
[`PUBLICATION_DECISIONS.md`](PUBLICATION_DECISIONS.md).
