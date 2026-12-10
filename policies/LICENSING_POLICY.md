# Licensing policy

> **APPROVED by the founder on 2026-12-10** (decision D-03 in
> [`../approved/PUBLICATION_DECISIONS.md`](../approved/PUBLICATION_DECISIONS.md)). Copyright holder: Jawad
> Benhammou (`Copyright 2026 Jawad Benhammou`). The founder confirmed holding the rights needed to license the
> original project material; this is not independent legal clearance and does not override third-party
> licences. The licences do not cover trademarks, brand assets, third-party material or material outside the
> founder's rights.

## Configuration

| Repository           | Software                       | Documentation and other original content | Notes                                                                   |
| -------------------- | ------------------------------ | ---------------------------------------- | ----------------------------------------------------------------------- |
| `tiwizi-spec`        | —                              | CC BY 4.0                                | Covers the specification, contexts, schemas and proposals               |
| `tiwizi-sdk-js`      | Apache-2.0                     | Apache-2.0                               | Third-party files keep their own licence (see `THIRD_PARTY_NOTICES.md`) |
| `tiwizi-cli`         | Apache-2.0                     | Apache-2.0                               |                                                                         |
| `tiwizi-server`      | Apache-2.0                     | Apache-2.0                               |                                                                         |
| `tiwizi-verifier`    | Apache-2.0                     | Apache-2.0                               |                                                                         |
| `tiwizi-conformance` | Apache-2.0                     | Apache-2.0                               | Upstream test material keeps its own licence                            |
| `governance`         | —                              | CC BY 4.0                                | Scripts in `scripts/` are Apache-2.0                                    |
| `docs`               | Apache-2.0                     | CC BY 4.0 (`content/`, screenshots)      | Included upstream files (`sources/`) keep their repository's licence    |
| `website`            | Apache-2.0                     | CC BY 4.0 (`site/` text and design)      |                                                                         |
| `.github`            | Apache-2.0 (scripts, workflow) | CC BY 4.0 (profile and community files)  |                                                                         |

## Rules

1. Third-party material is never relicensed. It keeps its licence and attribution, recorded in
   `THIRD_PARTY_NOTICES.md` of the repository that contains it.
2. Material whose redistribution rights cannot be established is excluded or replaced, without weakening
   protocol behaviour or removing necessary test coverage.
3. Package metadata (`license` in `package.json`) is set only when the licence is activated, together with
   any approved package-namespace migration, because it changes the package artifacts that other repositories
   pin.
4. The copyright line names the holder the founder confirms. No holder is assumed.
5. The licence of a contribution follows the licence of the repository at the time of contribution, under the
   approved contributor-rights policy ([`CONTRIBUTOR_RIGHTS_POLICY.md`](CONTRIBUTOR_RIGHTS_POLICY.md)).
