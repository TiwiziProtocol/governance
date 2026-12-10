# Pending specification decisions — discussion drafts

DP-1 to DP-10 are **pending founder decisions** about the next specification version. Each file states the
options, the engineering recommendation (no authority), compatibility, privacy and security considerations and
the current approval status. None is adopted; the frozen v0.1 specification is unchanged and v0.1.1 is not
adopted. They do not block the v0.1.0-alpha.1 Developer Preview because their implications are documented.

Once this repository is public, the founder may open one GitHub Discussion per draft (category: _Specification
decisions_), linking back to the file.

| Draft             | Topic                                                  | Engineering recommendation                                                          |
| ----------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| [DP-1](DP-01.md)  | Overlapping contributions (SPEC-018)                   | A with O1 (same issuer, same subject, any activity)                                 |
| [DP-2](DP-02.md)  | Historical key authorisation (SPEC-026)                | Normative outcome semantics; mechanism pluggable (B informative); adopt TIW-VER-006 |
| [DP-3](DP-03.md)  | Credential validity period                             | B (A acceptable if vocabulary must not change)                                      |
| [DP-4](DP-04.md)  | Status freshness and anti-rollback (SPEC-025)          | C                                                                                   |
| [DP-5](DP-05.md)  | Identifier form                                        | B                                                                                   |
| [DP-6](DP-06.md)  | HTTPS identity and key-document hosting                | A plus TIW-ISS-002 (issuer identifier syntax)                                       |
| [DP-7](DP-07.md)  | Error codes                                            | B                                                                                   |
| [DP-8](DP-08.md)  | Holder binding, presentation, privacy extension points | A now; B and C as v0.2 inputs after privacy review                                  |
| [DP-9](DP-09.md)  | Conformance claims and vectors                         | B now; C once two independent implementations pass                                  |
| [DP-10](DP-10.md) | `issuerTrust` vocabulary                               | C                                                                                   |
