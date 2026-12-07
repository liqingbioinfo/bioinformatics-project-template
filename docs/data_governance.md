# Data governance

Complete this document for the actual project. No approvals or access rights are implied by this template.

- Data owner/custodian and authorized contacts: TBD
- Data classification and permitted uses: TBD
- Ethics approvals, consent scope and applicable agreements: TBD
- Approved storage, compute locations and access controls: TBD
- De-identification and handling of linkage keys: TBD
- Permitted derived outputs and disclosure review: TBD
- Retention, archival and deletion requirements: TBD
- Incident reporting and responsibility: TBD
- Third-party software/data licensing and publication/IP constraints: TBD

## Source-control boundaries

Track code, documentation, configuration examples and reviewed synthetic fixtures. Keep research data, individual-level outputs, credentials and local configuration outside Git. Store real secrets in the approved secret-management mechanism.

`.gitignore` does not remove already tracked files and is not a security boundary. Review `git status` and `git diff --cached` before committing. The synthetic-fixture exception in `.gitignore` is only for small, entirely artificial fixtures reviewed for inclusion.

Review repository visibility and sharing before publication. The repository's code license does not override dataset access agreements.
