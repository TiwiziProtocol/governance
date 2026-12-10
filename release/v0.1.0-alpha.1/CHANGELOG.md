# Project changelog

## 0.1.0-alpha.1 — Public Developer Preview (candidate, not released)

- Split the single private development repository into nine repositories with clean, single-commit histories:
  tiwizi-spec, tiwizi-sdk-js, tiwizi-cli, tiwizi-server, tiwizi-verifier, tiwizi-conformance, governance, docs,
  website.
- Cross-repository dependencies pinned by immutable commit and verified by digest (vendored SDK tarballs,
  source snapshots, specification pins); a coordinated release manifest in tiwizi-conformance.
- Licences activated (Apache-2.0, CC BY 4.0; copyright 2026 Jawad Benhammou) with NOTICE files, SPDX path
  annotations (`REUSE.toml`) and package `license` metadata; release policy (Track X / Track P) and DCO 1.1
  adopted; vulnerability disclosure via GitHub private vulnerability reporting, trademark policy and other
  policies proposed.
- Discussion drafts for pending specification decisions DP-1 to DP-10.
- No protocol or product feature added; frozen v0.1 specification unchanged.
