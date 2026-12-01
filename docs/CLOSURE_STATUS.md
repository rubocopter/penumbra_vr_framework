# Framework release status

Technical state reviewed 2026-12-01. See the [documentation index](README.md)
for ownership and navigation.

## Current stable release — v1.0.15

[Version 1.0.15](releases/1.0.15.md) combines the previously local 1.0.14 work,
experimental Neural and the current trilogy maintenance fixes. Setup includes
the x64 companion and DirectNR forwarder with local-model import/removal; NVIDIA
model bytes are not distributed. Neural defaults off and may worsen quality or
performance. Missing/unsupported initialization keeps the original image.

The maintainer accepted the locally installed cable/rope stability correction.
New seated-reach, startup render multiplier and narrative/ending presentation
remain host-tested with headset retests pending. No full authored playthrough,
independent clean-PC acceptance or universal headset validation is inferred.
The [1.0.15 artifact record](releases/1.0.15-validation.json) pins the four public
files and eight shipped PE hashes, built from clean
`aaf02a8b9eb92ea584f48bed2d49b70257f941f2`. Release passes 89 Framework tests,
298 Overture checks and 15 real-GPU stereo cases, including absent helper/model,
late output, worker exit and watchdog fallback. The final Setup passes EN/ES
standalone extraction, topology A–F and 1.0.13 upgrade/repair/exact restoration.
Packaged optional Neural import/removal preserves the previous INI and source
model; full root removal cleans owned Neural, while Requiem-only removal keeps
the shared component. These installation checks use isolated roots, not live
gameplay. All four hosted CI jobs pass at the build-source commit.

The release tag additionally includes documentation and this artifact record;
the matching Source ZIP identifies the exact clean commit used for the binaries.
The maintainer promoted 1.0.15 to the stable/latest release on 2026-10-29 without
replacing its tag or verified assets. The original build report and packaged
manifest retain their build-time `release-candidate` channel as provenance;
the current repository release channel is `stable`. Release classification
does not change the scoped validation evidence above. Optional Neural and the separate Linux/Proton ZIPs carry the experimental label. On 2026-11-30,
the four published asset sizes and SHA-256 digests were checked against the
existing stable artifact record; all matched.

## Experimental Linux/Proton — v1.0.15-linux-test2

The v1.0.15 release page contains separate manual ZIPs for Overture and the
shared Black Plague/Requiem install. Both reuse the refreshed test1 payload and
include the restore check for invalid settings paths. The [current release
record](releases/1.0.15-linux-test2.md) identifies the archives, source and host
evidence. Proton/Wine, SteamVR and headset acceptance remain open.

### Historical Linux prerelease — v1.0.15-linux-test1

Published 2026-11-26 and refreshed the same day. The two manual ZIPs and
checksum file match the public asset digests on 2026-11-30. The [release notes](releases/1.0.15-linux-test1.md)
and [artifact record](releases/1.0.15-linux-test1-validation.json) identify the
original tag, refreshed source reference and embedded binary identities.
The stable Overture executable is reused; the binary probes and Neural
companion differ from the stable package.

The 30 November host review passed both refreshed archive fixtures and 20
Python installer tests (one Windows symlink-privilege skip). The Windows x86
payload and optional x64 helper have no demonstrated Linux/Proton runtime,
SteamVR or headset acceptance. The Linux helper has its own backup/restore
contract; use the [Overture](OVERTURE_MANUAL_LINUX.md) or
[shared-root](BLACK_PLAGUE_REQUIEM_MANUAL_LINUX.md) guide. Windows release
acceptance and Linux host fixtures do not establish Proton compatibility.

## Source and host verification — 2026-11-30

The reviewed source checkpoint is `c2d17074ba6da978f9040e343906a2024a47c04f`
(`codex/linux-proton-overlay`), based on `origin/main` at `861d5c5e4f003bbfc36ec55ee893f59bf352acb2`.
The post-stable changes are the Neural defaults (`da3a875`), landing-page
refresh and Proton overlay packaging/recovery. Source defaults are distinguished
from shipped artifacts in [VR configuration](VR_CONFIGURATION.md).

The local Release CTest preset passed 89/89 against the existing build tree;
no fresh compilation was performed for this documentation review. Metadata
validation passed for 7 catalogue entries, 2 exact-build manifests, 42 actions,
6 action sets and 8 controller bindings. The 298 Overture and 15 GPU checks
above are historical stable-release evidence. No game was launched during the
November 30 audit.

## Open problems and evidence boundaries

- **Requiem levels09–11:** cable/rope stability and reach accepted locally on
  2026-10-29; authored oil ignition, barrel/connection routes, bridge travel
  and both endings remain open for pinned headset acceptance.
- **New v1.0.15 headset checks:** seated reach, startup render multiplier and
  narrative text/terminal UI; host-tested, pending pinned headset confirmation.
- **Requiem level04 sewer water/crouch:** unresolved. The diagnostic
  samples native capsule height; there is no confirmed recovery correction.
- **Requiem level08 orb/keypad:** corrections are host-tested; actual acquisition,
  GUI operation and progression remain pending in-headset confirmation.
- **Requiem levers and sphere throwing:** Caelus reports both working perfectly
  after the latest corrections; no installed hash was supplied. This scoped
  feedback does not validate every mechanism or the stable release artifacts.
- **Requiem level05 buttons and filing cabinets:** native-area and slider fixes
  retain host evidence; actual activation/progression remains unverified.
- **Requiem level03/07 progression:** broader puzzle outcomes remain separate;
  the level07 sphere's physical lip stoppage has no established cause.
- **Requiem intermittent startup crash:** SDL mutex failure observed, root
  cause and correction unknown. No speculative fix is warranted.
- **Other known limits:** minor finger/contact intersection and monolith
  resistance, incomplete broader interaction/effects coverage, Index finger
  mismatch and other-controller physical validation.
- **Deployment breadth:** local PS VR2 runtime and installer fixture results
  are not full-playthrough, independent clean-PC or new-Setup headset acceptance.

[TRILOGY_PARITY_PLAN.md](TRILOGY_PARITY_PLAN.md) owns capability evidence;
[VR_HEADSET_TEST_CHECKLIST.md](VR_HEADSET_TEST_CHECKLIST.md) owns acceptance
steps; [SUPPORTED_BUILDS.md](SUPPORTED_BUILDS.md) owns executable hashes.
[ROADMAP.md](ROADMAP.md) owns the maintenance and release decision policy.
A build or test cannot substitute for live or headset validation.

## Distribution and installation

The unified installer recognizes supported game files, owns Overture separately
from the shared Black Plague/Requiem root, verifies dependencies, distributes
eight controller profiles and optional localization/settings, and supports
transactional update, repair and exact original-file restoration. Host fixtures
cover topology A–F, modified-file rejection, repair and component transitions.
See [installer design](INSTALLER_DESIGN.md),
[dependency audit](RUNTIME_DEPENDENCIES.md) and
[source/notices](SOURCE-AND-NOTICES.md) for the authoritative contracts.

### Independent clean-PC acceptance (still pending)

| Scenario | Distinct installation risk | Independent PC |
| --- | --- | --- |
| A | Overture only and launcher restoration | Pending |
| B | Black Plague only and shared-root ownership | Pending |
| C | Black Plague + Requiem, one shared redist | Pending |
| D | Overture + Black Plague, independent roots | Pending |
| E | Entire trilogy, selective removal and retention | Pending |
| F | Add components later in either order, repair/restore | Pending |

The maintainer's accepted real installations and host fixtures are separate
evidence. A new acceptance record should pin the Setup and game hashes,
Windows/GPU/dependencies, licensed Steam/manual target, components and
configuration, manual Steam Play launch, VR input and relevant save/load or
progression plus restoration. Do not infer one game's acceptance from another.

## Historical releases

Historical changes and individual version notes are retained in
[CHANGELOG.md](CHANGELOG.md) and [docs/releases](releases/).
The [2026-10-10 installed-trilogy acceptance](releases/1.0.7-headset-acceptance.json)
and [v1.0.8 BP focused acceptance](releases/1.0.8-headset-acceptance.json)
retain their scoped hashes. Each version's validation JSON records its clean
source and exact artifacts. v1.0.1–v1.0.4 are superseded by v1.0.5;
their historical tags and records remain available. The
[release preparation audit](RELEASE_PREPARATION_AUDIT.md) is a historical
pre-v1.0.0 snapshot, not the current installer backlog.

## Historical local progression candidate — v1.0.14

The 2026-10-28 candidate, revised 2026-10-29, adds the Requiem remaining-level interaction wiring
described in [the notes](releases/1.0.14.md). It is not a stable/full-playthrough
acceptance claim. Actual authored cable/rope/connection and ending completion
remain headset gates; water/crouch recovery and the SDL crash remain unresolved.
This historical record describes the local 1.0.14 artifact before the 1.0.15 release.

The exact local installer, matching source and checksums are pinned in the
[1.0.14 artifact record](releases/1.0.14-validation.json), built from clean
`5eec4f8628fc2557881882d01b18b8a472d0e255`. Both Framework configurations pass
88/88 tests; Overture passes 298 checks. EN/ES standalone extraction, payload
hashes, source bytes, topology A–F, 1.0.13 upgrade/repair/exact restoration and
20 uninstall-safety cases pass in isolated roots. The revised 2026-10-29 Steam
shared-root deployment matches the exact package, preserving personal settings
and game executable hashes; no game was launched. This remains a local candidate.

## Historical public maintenance candidate — v1.0.13

**v1.0.13**, dated 2026-10-27, adds bounded native inventory pickup and ScreenGui
controller input for Requiem level08, retaining all preceding maintenance
corrections. **The developer has not tested this version in-game or in a VR
headset. Both level08 changes require headset validation; completion of the
level has not been demonstrated.** See [release notes](releases/1.0.13.md).

The interaction implementation passed 79 Framework host tests in Debug and
Release and 298 Overture Release checks. Final versioned installer/package
verification is recorded separately in the release artifact record; these host
results do not establish actual gameplay or independent clean-PC acceptance.
Matching committed source, dependency sources, provenance and checksums accompany
the candidate. Previous headset evidence does not transfer to this build.

The [artifact record](releases/1.0.13-validation.json) pins four final files,
the exact clean build commit and six shipped x86 PE identities. The final Setup
passed bilingual standalone extraction, embedded payload hashes, topology A-F,
upgrade from v1.0.12, repair and exact restoration in isolated roots. The source
ZIP matches every file of the build commit and its pinned upstream inputs.
Hosted CI passed on that build source. The release tag adds only documentation.
No installed game was modified and no game was launched during validation.

The v1.0.0 installer, published 2026-09-29, had maintainer real installation,
removal and game-entry acceptance across the trilogy and fixture validation
of component ownership and restoration. The exact accepted artifact is
identified in the [installer record](releases/1.0.0-installer-ui-candidate.md).
This is not independent clean-PC or all-headset certification.
