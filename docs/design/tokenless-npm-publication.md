# Tokenless npm publication

Task #21 belongs to Plasius-LTD/plasius-ltd-site Story #2571, Feature #1597 and Epic #1596. The inherited flag is `platform.public-artifact-integrity.enabled`; authentication and artifact checks are unconditional.

Reuse the reviewed Schema 1.5.4 publication shell and isolation contract. Remove every obsolete registration input, forwarded opt-in, bootstrap boundary and stored npm credential branch. This already registered package needs no registration exception. Preserve its own build, source tests, privacy checks, sealed inventory, release preparation and version/changelog generation. Do not replace package-specific validation with a generic template.

Require both GitHub OIDC request variables in the hosted main `cd.yml` production publisher. Use distinct empty user/global npm configuration files and clean them on success or failure; pin the approved npm publishing client. Recheck current main immediately before npm publication, after attestations. Never fall back to a credential. Dependency/build code stays outside the production OIDC job.

Tests run the actual publication shell with success, npm failure, fetch failure, stale main and each missing OIDC variable. They assert sealed-tarball arguments, distinct empty configs accepted by npm, cleanup and bounded output. Former bootstrap assertions become permanent rejection checks; all functional, privacy, source coverage and package gates remain. Historical registration documentation is explicitly superseded. README, Unreleased and ADR 0006 describe the change.

Completion requires protected source/main CI, an eligible ordinary OIDC CD release, matching registry bytes and provenance, signatures, clean consumers, required post-release checks and current owner-authenticated trust readback. Secret absence or historical OIDC metadata alone is insufficient. Preserve other owners' work and runner membership. Rollback holds publication and fixes the approved route; never restore npm credentials or publish locally.

The retained registration helper always rejects without reading credentials or contacting npm; its API and all former input/status cases remain as refusal regressions. The shared read-only pack phase has no production environment or OIDC permission and cannot mutate releases.
