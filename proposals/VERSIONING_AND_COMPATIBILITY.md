# Versioning and Compatibility Policy — Draft

> **DRAFT — NOT ADOPTED.** Prepared for Developer Preview preparation. Pending approvals: founder, legal counsel, contributor-rights decision (DCO/CLA), and — where noted — independent review. Nothing here grants rights, opens a contribution programme, or authorises publication. Repository is private; data is synthetic.

## Versions are separate

- **Specification version** (`spec/v0.1`): identifies the credential profile. Changing normative content of a released version is not allowed; changes ship as a new version.
- **Package/implementation versions**: semantic versioning (MAJOR.MINOR.PATCH). Packages are currently `0.1.0`, private and unpublished; before 1.0, MINOR may include breaking changes, which must be documented.
- **Deployment artefacts** (images, configs) carry their own tags; they never change protocol identifiers.

## Frozen v0.1 compatibility

The following are frozen for v0.1 and are not renamed for branding: package namespace `@volunteer-protocol/*`, credential type `VolunteerContributionCredential`, context `urn:volunteer-protocol:v0.1:context`, vocabulary URNs `urn:volunteer-protocol:v0.1:*`, schema `$id`, the proof format (`DataIntegrityProof`, `eddsa-rdfc-2022`, `assertionMethod`). The vocabulary URNs are provisional pending namespace review, but any change is a **new spec version**, via RFC.

## Historical verification

Credentials issued under v0.1 must remain verifiable by later implementations through documented historical-verification policy, for as long as support is declared. Dropping support requires an RFC, advance notice and a migration guide.

## Brand migration

Per `BRAND_MIGRATION_PLAN.md` (private archive): Tiwizi Protocol is the official name, but identifiers are only changed via a new spec version (e.g. v0.2) after clearance, with dual verification of old and new contexts. No rename merely for branding.

## Deprecation

Announce in docs and release notes, keep for a stated period (**TBD**), provide a migration path, and record in the capability matrix. Security fixes may shorten the period.

## Compatibility promises not made

No stability promise exists for unpublished packages, SQLite storage layouts, configuration files or the HTTP API beyond what a tagged release documents. Storage migrations must be tested and documented before any version claims upgrade support.
