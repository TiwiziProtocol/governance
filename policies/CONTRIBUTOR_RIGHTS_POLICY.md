# Contributor rights policy

> **Partly APPROVED by the founder on 2026-12-10** (decision D-04): the Developer Certificate of Origin 1.1 is
> adopted for software contributions, and no CLA is used. The royalty-free patent commitment for normative
> specification contributions remains **PROPOSED**, subject to legal review.
> **External contributions are not accepted or merged yet**: they stay paused until a Code of Conduct contact
> is designated and the specification patent commitment is approved. Pull requests from people outside the
> maintainer group are closed with a pointer to this notice until then. Issues and discussions are welcome.

## 1. Summary

| Contribution                                   | Mechanism                                                             |
| ---------------------------------------------- | --------------------------------------------------------------------- |
| Software, tests, tooling, documentation        | Developer Certificate of Origin 1.1 (DCO), signed off in every commit |
| Specification text, contexts, schemas, vectors | DCO **and** the specification contribution commitment (section 4)     |
| Ideas, issues, discussion                      | No sign-off; posting them grants nothing beyond the site's own terms  |

A contributor licence agreement (CLA) is **not** proposed: the DCO gives a clear provenance record per
commit at much lower friction, and nothing in the current plans needs the relicensing rights a CLA would
grant. This should be revisited only if a future need is demonstrated.

## 2. Developer Certificate of Origin

Every commit must carry a `Signed-off-by:` line with the contributor's real name (or a consistently used
pseudonym the maintainers can associate with the contributor) and an email address the contributor controls,
for example by committing with `git commit -s`. The sign-off certifies the following text, reproduced verbatim:

```text
Developer Certificate of Origin
Version 1.1

Copyright (C) 2004, 2006 The Linux Foundation and its contributors.

Everyone is permitted to copy and distribute verbatim copies of this
license document, but changing it is not allowed.


Developer's Certificate of Origin 1.1

By making a contribution to this project, I certify that:

(a) The contribution was created in whole or in part by me and I
    have the right to submit it under the open source license
    indicated in the file; or

(b) The contribution is based upon previous work that, to the best
    of my knowledge, is covered under an appropriate open source
    license and I have the right under that license to submit that
    work with modifications, whether created in whole or in part
    by me, under the same open source license (unless I am
    permitted to submit under a different license), as indicated
    in the file; or

(c) The contribution was provided directly to me by some other
    person who certified (a), (b) or (c) and I have not modified
    it.

(d) I understand and agree that this project and the contribution
    are public and that a record of the contribution (including all
    personal information I submit with it, including my sign-off) is
    maintained indefinitely and may be redistributed consistent with
    this project or the open source license(s) involved.
```

## 3. Employer and third-party rights

Contributors are responsible for having the right to contribute: if an employer, client or institution may
own their work, they must have its permission before signing off. Third-party material (code, text, test data,
images, fonts) must keep its licence and attribution and be listed in the repository's
`THIRD_PARTY_NOTICES.md`; material without a verifiable licence compatible with the repository is not accepted.

## 4. Specification contribution commitment (draft, needs legal review)

Specification contributions also make the following commitment, intended to keep the protocol implementable
royalty-free. Its wording must be reviewed by counsel before adoption; until then it is a statement of intent.

> For any patent claim I am entitled to license that would necessarily be infringed by implementing the
> normative parts of a Tiwizi Protocol specification version that includes my contribution, I commit to
> license that claim to every implementer on royalty-free, non-discriminatory terms, limited to implementing
> that specification version. This commitment does not extend to optional or informative parts, to other
> specifications, or to implementations that do not conform.

Open questions for counsel: whether to adopt an existing framework instead (for example the W3C Patent Policy
model or the Open Web Foundation Agreement 1.0), the scope of "necessarily infringed", defensive termination,
and how the commitment interacts with CC BY 4.0.

## 5. AI-assisted contributions

Contributions prepared with AI tools are accepted on the same terms: the contributor signs off, is responsible
for the contribution as if written by them, confirms it contains no material they lack the right to submit,
and discloses substantial AI assistance in the pull request description. Commits may carry
`Co-Authored-By:` trailers naming the tool, as the existing history does.

## 6. Enforcement

A required DCO status check is configured on every public repository when contributions open. Commits
without a valid sign-off are not merged. Maintainers may ask for provenance of any contribution.
