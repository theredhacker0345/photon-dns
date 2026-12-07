# Pocket Relay Release Evidence Record

**Record date:** 2026-08-17  
**Scope:** Local sandbox release-candidate evidence after the complete
gap-closure program. This record distinguishes verified source-side controls
from publication and physical-device steps that require maintainer-controlled
infrastructure or hardware.

## Verified local gates

| Gate | Result | Evidence |
|---|---|---|
| Deterministic policy and contract suite | **Passed** | `pnpm test`: 6 test files and 32 tests passed. |
| Type safety | **Passed** | `pnpm check` completed with `tsc --noEmit`. |
| JavaScript dependency closure | **Passed** | `pnpm run sbom:js` generated 721 production JavaScript components with zero unresolved edges. |
| Embedded Python dependency closure | **Passed** | `pnpm run sbom:python` generated a CycloneDX 1.6 SBOM with 49 pinned components, including `hermes-agent` 0.20.1 and `jiter` 0.10.0. |
| License gate | **Passed** | `pnpm run audit:licenses` reported 770 accepted, 0 manual-review, and 0 blocked components. |
| Release configuration | **Passed** | `pnpm run release:preflight` confirmed the Metro-only app graph, fixed Android package ID, SBOM and license evidence, and unsigned-by-default F-Droid release path. |
| Existing ARM64 APK integrity | **Verified, historical** | `android/app/build/outputs/apk/release/app-release.apk` is present at 73,732,724 bytes with SHA-256 `fdfd1ca6a835044a8b395f42203f6d412841abd1139ec06b01be5cb46f6afccd`. |

## Artifact boundary

The preserved APK is the previously built ARM64 artifact and has **not** been
rebuilt during this release-hardening pass, by design. It demonstrates that the
native packaging pipeline produced the measured artifact, but it must not be
represented as a binary of the post-gap-closure source tree. A fresh unsigned
APK from the published source commit is required before current-device
acceptance testing.

## F-Droid readiness boundary

Pocket Relay has a source-controlled unsigned-release configuration. In the
absence of a maintainer key, Gradle produces an unsigned release; when an
explicit maintainer release key is supplied, the release build uses that key
only and never inherits Android's debug key. F-Droid metadata and maintainer
notes identify the public repository and pinned commit instead of a premature
submission claim. F-Droid accepted the recipe in
[MR !46222](https://gitlab.com/fdroid/fdroiddata/-/merge_requests/46222) and
published version 1.0.0 (version code 1) on 2026-11-17, built and signed by
F-Droid from public commit `2a328d493b76b847c692c2841f4344bb38f425c0`.

F-Droid requires the build recipe's Git repository to be public, HTTPS, and
unauthenticated, while a build entry identifies its source through a
`commit`.[1] Its reproducibility process compares a F-Droid-built unsigned
artifact with an upstream-signed artifact using signature-compatible
comparison.[2] Publication is complete; the remaining step is to validate a
fresh ARM64 APK on physical hardware with the owner's credentials.

## References

[1] [F-Droid, *Build Metadata Reference*](https://f-droid.org/en/docs/Build_Metadata_Reference/)

[2] [F-Droid, *Reproducible Builds*](https://f-droid.org/en/docs/Reproducible_Builds/)
