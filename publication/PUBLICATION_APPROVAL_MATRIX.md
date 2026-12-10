# Publication approval matrix — v0.1.0-alpha.1

Founder decisions of 2026-12-10: [`../approved/PUBLICATION_DECISIONS.md`](../approved/PUBLICATION_DECISIONS.md).
Publication itself is approved in principle; the exact final commits need a further founder approval before
any visibility change. "Checked" means verified by tooling or CI; it is never a legal opinion.

| Gate | Item                   | State                                          | Evidence                                                                                                  |
| ---- | ---------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| X1   | Exact snapshots        | AWAITING EXACT-COMMIT APPROVAL                 | One orphan commit per repository; SHAs in the final publication manifest                                  |
| X2   | Clean history          | CHECKED                                        | No private history; full-history secret and content scans including nested archives                       |
| X3   | Experimental statement | CHECKED                                        | Every README, the docs portal, the website and [`../KNOWN_LIMITATIONS.md`](../KNOWN_LIMITATIONS.md)       |
| X4   | Licences               | APPROVED (D-03), ACTIVATED                     | `LICENSE`, `NOTICE`, `REUSE.toml` (SPDX), package `license` metadata; copyright 2026 Jawad Benhammou      |
| X5   | Contributor terms      | APPROVED IN PART (D-04)                        | DCO 1.1 for software; specification patent commitment pending legal review; external contributions paused |
| X6   | Security reporting     | APPROVED (D-06, D-07); ENABLE AFTER VISIBILITY | GitHub private vulnerability reporting                                                                    |
| X7   | Organisation names     | CHECKED                                        | No organisation presented as partner, adopter, sponsor or endorser                                        |
| X8   | Third-party material   | CHECKED (not a legal opinion)                  | `THIRD_PARTY_NOTICES.md` per repository; third-party files annotated in `REUSE.toml`                      |
| X9   | Public CI              | VERIFY AFTER VISIBILITY                        | Anonymous clone and anonymous cross-repository validation                                                 |
| X10  | `.github` profile      | APPROVED (D-10)                                | Replaced during the final publication sequence                                                            |

DP-1 to DP-10 stay PENDING and do not block Track X. Track P gates are not met and are not required now.
