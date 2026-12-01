# Documentation index

Windows stable is **v1.0.15** (2026-10-29). The same release page also
lists the experimental **v1.0.15-linux-test2** overlays for Proton/Wine. See [release status](CLOSURE_STATUS.md)
for current evidence and [maintenance gates](ROADMAP.md) for pending work.

## Players and testers

| Need | Document |
| --- | --- |
| Windows installation and download | [Project README](../README.md#install) |
| Linux/Proton Overture | [Manual overlay](OVERTURE_MANUAL_LINUX.md) |
| Linux/Proton Black Plague and Requiem | [Shared-root overlay](BLACK_PLAGUE_REQUIEM_MANUAL_LINUX.md) |
| Controller usage and customization | [Controls](CONTROLS.md), [generated default bindings](CONTROLLER_BINDINGS.md) |
| Graphics, comfort, audio and Neural | [VR configuration](VR_CONFIGURATION.md) |
| Repair, removal and diagnostics | [Troubleshooting](TROUBLESHOOTING.md) |
| Exact game/build compatibility | [Supported builds](SUPPORTED_BUILDS.md) |
| Reproduce a headset regression | [Headset checklist](VR_HEADSET_TEST_CHECKLIST.md) |

## Current technical state and maintenance

| Owner | Scope |
| --- | --- |
| [Release status](CLOSURE_STATUS.md) | Distribution channels, release acceptance and evidence limits |
| [Roadmap](ROADMAP.md) | Active maintenance and acceptance gates; release decisions |
| [Trilogy capability ledger](TRILOGY_PARITY_PLAN.md) | Per-game consumption, native boundaries and scoped evidence |
| [Supported builds](SUPPORTED_BUILDS.md) | Exact executable and artifact identities; validation terminology |
| [Headset checklist](VR_HEADSET_TEST_CHECKLIST.md) | Reproduction and acceptance procedures |

## Maintainers

- [Architecture](ARCHITECTURE.md) and [design decisions](DESIGN_DECISIONS.md): ownership, invariants and integration boundaries.
- [Rework porting contract](REWORK_PORTING_PLAN.md): behavioral reference, demonstrated adaptations and durable migration evidence.
- [Binary research workflow](BINARY_RESEARCH.md): exact-build research and retention.
- [Installer design](INSTALLER_DESIGN.md), [runtime dependencies](RUNTIME_DEPENDENCIES.md) and [source and notices](SOURCE-AND-NOTICES.md): deployment, packaging and redistribution.
- [Third-party provenance](THIRD_PARTY.md), [Overture product documentation](../products/overture/readme.md) and [Neural companion development](../tools/neural_post/README.md).
- [External VR references](EXTERNAL_VR_REFERENCES.md): optional research leads; their behavior does not establish Framework parity.

## Release records and history

- [Stable v1.0.15](releases/1.0.15.md) and [artifact record](releases/1.0.15-validation.json).
- [Experimental Linux test2](releases/1.0.15-linux-test2.md) with checksums and provenance.
- [Historical Linux test1](releases/1.0.15-linux-test1.md) and [artifact record](releases/1.0.15-linux-test1-validation.json).
- [Changelog](CHANGELOG.md) and [versioned release records](releases/).
- [Initial installer acceptance](releases/1.0.0-installer-ui-candidate.md) and [pre-release preparation audit](RELEASE_PREPARATION_AUDIT.md) are historical snapshots.

Earlier release records retain their original evidence and dates. Keep temporary
investigations in ignored `work/` and record durable conclusions in the owning
file above. Existing paths are retained for inbound links and agent instructions.
