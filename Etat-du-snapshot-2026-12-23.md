# Source review — 23 December 2026

**Kolor — Kolor Studio (bilingual desktop tool; no new package version asserted)**

The source now exports a pedagogical palette candidate in addition to the existing production and UCKK candidate paths.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- education_artifact.py reads the native palette catalog/editable channels and emits koa.education-artifact/1 with tool=kolor and status=candidate.
- The exported information is a palette and an explicit justification (nonempty, at most 1,000 characters); the CLI creates a new JSON file rather than overwriting an existing file.
- The export is not the full pose sheet, not image approval and not UCKK admission. Keep production asset review and pedagogy distinct.
- The original 38 character roles and 152 pose crops remain the documented studio scope; a new release and external acceptance are not established by the candidate export.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `README.md` | `fde33190b633f198d1d4bebb17098293bf2b3439f5d0037f71cb1f6d8023dd4c` |
| `education_artifact.py` | `1a6e4b8ffcbd0c68ca2e3dd210f4b3e7c5a2db2a0a689666f74ac470316c52f8` |
| `Kolor_Studio.pyw` | `4f692ab62b8869e13375f3f4ed05963c7e1e3c38a202c5513a403b26be5140bc` |

## Wiki navigation

- [Home](Home)
- [Exports and Integration](Exports-and-Integration)
- [Command Line Reference](Command-Line-Reference)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.
