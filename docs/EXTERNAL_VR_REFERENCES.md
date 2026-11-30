# External VR implementation references

GitHub survey: **2026-11-09**. This is a maintainers'/agents' source index for
investigating *specific* open Penumbra VR gates. It does not change the
`ROADMAP.md` work order, `TRILOGY_PARITY_PLAN.md` capability/evidence ladder, or
the Rework `23c890f` behavioral baseline. External project claims are not
Penumbra tests. Before adapting anything, follow
`REWORK -> FRAMEWORK -> DIFFERENCE -> CAUSE -> SOLUTION`, locate the actual
source and owning native boundary, and record per-game evidence. Do not copy
game-specific offsets, assumptions, or unreviewed third-party code into runtime.

## Highest-value primary sources

### 1. Amnesia: A Machine for Pigs VR — HPL2/OpenVR source port

- Source: <https://github.com/nvdg-public/amfp-vr> (GPL-3.0; public repo,
  updated 2026-10-26). README describes a 32-bit, source-integrated Frictional
  Games HPL2 game with OpenVR 2.15.6, tracked hands, independent object grabbing,
  native doors/levers/wheels, physical crouch, and spatial UI. Index and Quest 2
  are reported as physically tested; these claims have not been reproduced here.
- **Read code first:**
  [`VRSystemInput.cpp`](https://github.com/nvdg-public/amfp-vr/blob/main/src/HPL2/core/sources/vr/VRSystemInput.cpp)
  (`GetFingerCurls`, action handles),
  [`LuxVR.h`](https://github.com/nvdg-public/amfp-vr/blob/main/src/Game/src/game/LuxVR.h)
  (game-side stance/hand configuration),
  [`LuxPlayerState_InteractGrab.cpp`](https://github.com/nvdg-public/amfp-vr/blob/main/src/Game/src/game/LuxPlayerState_InteractGrab.cpp),
  [`LuxPlayerState_InteractSwingDoor.cpp`](https://github.com/nvdg-public/amfp-vr/blob/main/src/Game/src/game/LuxPlayerState_InteractSwingDoor.cpp),
  [`LuxPlayerState_InteractLever.cpp`](https://github.com/nvdg-public/amfp-vr/blob/main/src/Game/src/game/LuxPlayerState_InteractLever.cpp), and
  [`LuxArea_Liquid.cpp`](https://github.com/nvdg-public/amfp-vr/blob/main/src/Game/src/game/LuxArea_Liquid.cpp).
- **Possible use:** compare how a *related but distinct* HPL engine routes VR
  stance through native player state and how it leaves constrained mechanisms
  with their native owners. The liquid/stance source is a **diagnostic lead**
  for Requiem level04, not evidence of its cause or of a compatible fix.
- **Limits:** HPL2 state classes, physics/game layouts, water rules, hand rigs,
  and build details are not the Black Plague/Requiem HPL1 binary contract.
  No automatic porting or licensing assumption from common engine ancestry.

### 2. SOMAVR — HPL3/OpenGL injected VR mod

- Source: <https://github.com/phunkaeg/SOMAVR> (MIT for mod code; public
  work-in-progress, last push 2026-09-10). Its README distinguishes experimental
  builds from headset findings and describes native-state interaction,
  constraint-preserving manipulation, stereo, focus/transition handling and
  instrumented exact-build hooks.
- **Read code/evidence first:**
  [`HPLInputBridge.cpp`](https://github.com/phunkaeg/SOMAVR/blob/main/src/dll/HPLInputBridge.cpp),
  [`HPLInteractionBridge.cpp`](https://github.com/phunkaeg/SOMAVR/blob/main/src/dll/HPLInteractionBridge.cpp),
  [`HPLAuthoredInteractionBridge.cpp`](https://github.com/phunkaeg/SOMAVR/blob/main/src/dll/HPLAuthoredInteractionBridge.cpp),
  [`INTERACTION_FOLLOW_REVIEW_2026-09-09.md`](https://github.com/phunkaeg/SOMAVR/blob/main/docs/INTERACTION_FOLLOW_REVIEW_2026-09-09.md),
  [`HANDS_BOOTSTRAP_RE.md`](https://github.com/phunkaeg/SOMAVR/blob/main/docs/HANDS_BOOTSTRAP_RE.md), and
  [`BUILD_HISTORY.md`](https://github.com/phunkaeg/SOMAVR/blob/main/docs/BUILD_HISTORY.md).
- **Possible use:** follow the *method* of locating the native state/callback
  owner, instrumenting before altering behavior, guarding hook ownership,
  invalidating stale tracking/player generations, and distinguishing eye-render
  differences from game-state mutations. Especially relevant to Requiem
  mechanism/progression triage and an evidence-first startup-crash investigation.
- **Limits:** 64-bit HPL3 and **OpenXR**; different engine, injection model,
  runtime, signatures and binary interfaces. SOMAVR does not identify the cause
  of Penumbra's `SDL_mutexP` crash and its claimed tests are project-specific.

### 3. Valve OpenVR — normative input/skeleton reference

- Source: <https://github.com/ValveSoftware/openvr> (BSD-3-Clause),
  [SteamVR Skeletal Input](https://github.com/ValveSoftware/openvr/wiki/SteamVR-Skeletal-Input),
  [Hand Skeleton](https://github.com/ValveSoftware/openvr/wiki/Hand-Skeleton), and
  [driver input documentation](https://github.com/ValveSoftware/openvr/blob/master/docs/Driver_API_Documentation.md).
- **Possible use:** independently verify five-finger summary ordering, 31-bone
  skeleton space, tracking level, with/without-controller motion range and
  controller input-profile semantics against our
  `src/runtime/openvr_controller_input.cpp`, `src/runtime/vr_hand_pose.cpp`
  and `products/overture/scripts/generate-bindings.ps1`.
- **Current gate:** the reported Index finger mismatch is unresolved and
  non-blocking. Get a finger-by-finger physical input/visible-rig trace before
  changing channel order or copying reference skeleton transforms. Existing
  host tests only prove internal mapping, not device sensor identity. Keep
  profile-specific mappings outside generic runtime.

### 4. VR modding playbook — comparison and debugging method

- Source: <https://github.com/phunkaeg/vr-modding-playbook> (MIT; public repo,
  updated 2026-10-21). It surveys shipped VR mods, including JKXR and The Dark
  Mod VR; it is secondary analysis, **not** evidence for our exact builds.
- **Read first:**
  [input and locomotion](https://github.com/phunkaeg/vr-modding-playbook/blob/main/docs/03-input-and-locomotion.md),
  [debugging methodology](https://github.com/phunkaeg/vr-modding-playbook/blob/main/docs/06-debugging-methodology.md),
  [engine integration safety](https://github.com/phunkaeg/vr-modding-playbook/blob/main/docs/07-engine-integration-safety.md), and
  [render-pass hazards](https://github.com/phunkaeg/vr-modding-playbook/blob/main/docs/14-render-pass-hazard-atlas.md).
- **Possible use:** check that VR input re-enters each game's *existing*
  gameplay input/callback funnel; design bounded, build-identified witnesses
  that separate unexercised gates from disproved hypotheses. The Framework
  already implements native ownership and input arbitration; use the survey to
  investigate a reproduced difference, not to rewrite those systems.

## Conditional references (only for a matching regression)

| Source | What to inspect | Reason to defer |
| --- | --- | --- |
| [fholger/thedarkmodvr](https://github.com/fholger/thedarkmodvr) (OpenXR, development on hold; last push 2022-05-23) | OpenGL eye transfer and `WGL_NV_DX_interop2` presentation, [renderer/vr](https://github.com/fholger/thedarkmodvr/tree/master/renderer/vr), only if diagnosing an actual graphics interop/eye-copy defect. | Its released mod is seated/gamepad VR without motion controllers; it does not demonstrate our tracked-hand or OpenVR integration. |
| [Team-Beef-Studios/Doom3Quest](https://github.com/Team-Beef-Studios/Doom3Quest) (Quest/OpenGL ES) | Source-level VR PDA/menu interaction, arm IK and body/cinematic presentation, as a design comparator when a specific UI/hand defect is reproduced. | Different engine, runtime, controller and GLES multiview path; not evidence for HPL/OpenGL desktop eye handling. |

## Specific open-gate triage order

1. **Requiem level04 underwater crouch:** first use the pinned
   `TRILOGY_PARITY_PLAN.md` evidence and our native stance/physics ownership.
   Compare AMFP's stance/liquid classes only to choose *what to measure* at
   water entry/exit, desired versus accepted stand, gravity/vertical state and
   solver feedback. No guessed capsule/head offset, jump force or global speed
   change. A headset reproduction with a pinned game/mod hash is required.
2. **Requiem intermittent `SDL_mutexP` crash:** existing nine dumps identify
   invalid arguments near `0x5A9DA3`, with upstream cause unknown. Look at
   SOMAVR's bounded startup identity/lifecycle diagnostics as a methodology
   example. No other researched repo provides a demonstrated Penumbra fix.
   Seek discriminating native lifetime/thread/callsite evidence before a patch.
3. **Index finger mismatch:** first use the Valve contract and gather isolated
   physical sensor/channel and resulting rig-bone measurements on the actual
   controller. Do not reverse mapping from an on-screen impression.
4. **Mechanisms, screen GUI and progression:** only for a concrete failure,
   compare native lifecycle/callback design in AMFP/SOMAVR. Preserve the
   already-tested BP/Requiem constraints, exact-build hook owner, and game
   script behavior; test the actual player progression route.

## Scope, credibility and follow-up

- Surveyed GitHub project README, API metadata (existence, license, last push),
  source-tree paths, and selected source/document passages on 2026-11-09.
  External in-headset claims are **author reports**, not independent verification.
  No external code was imported, compiled, installed or exercised in a headset.
- The previously known [OpenXR Simulator](https://github.com/elliotttate/OpenXR-Simulator)
  emulates **OpenXR** and is not a direct host-test replacement for this
  Framework's **OpenVR** runtime. The Meta
  [Immersive Web Emulator](https://github.com/meta-quest/immersive-web-emulator)
  targets **WebXR**. Neither is evidence for Penumbra binary backend behavior.
- The historical `KozGit/DOOM-3-BFG-VR` link referenced by Doom3Quest currently
  returns GitHub 404; do not assume its source is retrievable or hunt for
  replacements. Doom3Quest's own public code remains separately available.
- Recheck exact source commits, build assumptions and licenses before adapting
  code. Imported third-party implementations require provenance review in
  `THIRD_PARTY.md`; architecture/validation claims remain owned by the existing
  versioned documents. Research alone creates no support claim or new gate.
- Queries to repeat/expand: `Penumbra HPL VR source`, `Amnesia HPL2 VR GitHub`,
  `SOMA VR HPL3 OpenXR native interaction`, `OpenVR finger skeleton bindings`,
  `Doom3 VR physical GUI IK`, `OpenGL OpenXR stereo interop`,
  `VR mod native input locomotion interaction source`.

## Follow-up survey — 2026-11-23

Additional public ports were checked against the current trilogy ledger and
source where available. These are comparison leads for an observed deficiency;
they create no new roadmap commitment, support claim or game-specific behavior
contract. The existing AMFP/Rework comparisons remain the primary starting
point for HPL crouch, water and native interaction ownership.

| Project and evidence | Behavior worth comparing | Penumbra-specific limit / potential use |
| --- | --- | --- |
| [BowmanFox/portal1vr](https://github.com/BowmanFox/portal1vr), Windows x86/SteamVR/OpenVR. Inspected [`L4D2VR/cameracollision.h`](https://github.com/BowmanFox/portal1vr/blob/main/L4D2VR/cameracollision.h), [`L4D2VR/vr.cpp`](https://github.com/BowmanFox/portal1vr/blob/main/L4D2VR/vr.cpp), README and regression-test descriptions. | Stereo-eye/near-plane-aware camera clearance uses a bounded native trace, with safe handling of solid starts; runtime initialization logs failures and can retry. Its README distinguishes x86 host tests from Pico headset observations and pending retests. | A **diagnostic comparator** if a reproducible Penumbra near-wall visual-clipping or startup-initialization failure emerges. Never add a guessed head collider or alter the existing character-body ownership. The repository has no detected GitHub license metadata; inspect provenance before considering reuse. |
| [Raicuparta/two-forks-vr](https://github.com/Raicuparta/two-forks-vr), OpenVR/Unity, MIT. Inspected [`LaserInputModule.cs`](https://github.com/Raicuparta/two-forks-vr/blob/main/TwoForksVr/src/LaserPointer/LaserInputModule.cs), [`InputPromptsPatches.cs`](https://github.com/Raicuparta/two-forks-vr/blob/main/TwoForksVr/src/VrInput/Patches/InputPromptsPatches.cs) and [`RoomScaleBodyTransform.cs`](https://github.com/Raicuparta/two-forks-vr/blob/main/TwoForksVr/src/PlayerBody/RoomScaleBodyTransform.cs). | Ray/cursor dispatch preserves pointer down, drag, up, drop and native UI handlers; prompts reflect active SteamVR action source and hand; body room-scale adjustments are suspended during authored navigation/animation and recentered on return. Release notes also describe optional static-camera cinematics and more legible note presentation. | Candidate **UX tests** for BP/Requiem GUI drag, contextual control prompts and post-cinematic orientation. Existing HPL `SendMousePos`, native button edges, subtitle layout and yaw policy already cover significant portions. Unity event and character-controller code cannot be moved into HPL. |
| [Team-Beef-Studios/JKXR](https://github.com/Team-Beef-Studios/JKXR), GPL-2.0/OpenXR, inspected README and [`VrInputDefault.cpp`](https://github.com/Team-Beef-Studios/JKXR/blob/main/Projects/Android/jni/OpenJK/JKXR/VrInputDefault.cpp). | Gesture-driven Use/Interact re-enters the game command path, with tracked-hand menu interactions and user-facing VR control help. | Optional **interaction-affordance** reference for native buttons/hand reach where a reproducible Penumbra limitation remains. Current free-body and constrained-mechanism ownership already has live/headset evidence; do not replace it with JKXR's game/engine input assumptions. |
| [Team-Beef-Studios/Lambda1VR](https://github.com/Team-Beef-Studios/Lambda1VR), GPL-3.0/OpenXR, inspected release notes and [`VrInputDefault.c`](https://github.com/Team-Beef-Studios/Lambda1VR/blob/master/Projects/Android/jni/src/Lambda1VR/VrInputDefault.c). | Reports hand-proximity/gesture `Use` for buttons/wheels/dials, and a controller-driven quick-save gesture. | Possible prompt/haptic design comparison for mechanisms and reach; no assumption that GoldSrc's Use lifecycle, climb or save commands apply to HPL. |
| [OpenMW-VR](https://gitlab.com/madsbuvi/openmw/-/tree/openmw-vr), OpenXR engine fork. Inspected the [`openmw.vr` API](https://openmw-vr.readthedocs.io/en/latest/reference/lua-scripting/openmw_vr.html) and version/manual pages. | Exposes per-controller active state and per-interaction-profile available input capabilities to scripts. | Compare only **capability visibility and fallback diagnostics** when investigating missing Vive/WMR/non-Sense actions. The Framework already owns an OpenVR action graph and per-controller bindings; OpenMW's OpenXR/Lua API is not directly compatible. |
| [tinsarfal/SourceVR](https://github.com/tinsarfal/SourceVR), Quest/PICO standalone port. Checked README, GitHub tree (four entries on `main`, no published gameplay implementation there) and [releases](https://github.com/tinsarfal/SourceVR/releases). | Author release notes report corrections for underwater detection, crouch, room-scale ladders, held-object portal collision, scripted camera scenes, save imports and puzzle progression. | A **scenario checklist lead** for Requiem water/crouch, progression and save/load regressions, **not an implementation source**. Without public gameplay code or Penumbra evidence, it cannot establish a native fix or API contract. |

### Bounded candidate investigations

1. **Requiem level04 water/crouch:** the existing native state and water-entry
   evidence remains authoritative. SourceVR's author-reported regressions suggest
   testing the entry/exit, held-crouch, blocked-stand, physical/joystick, jump and
   reload combinations separately. Follow the existing AMFP/native-body trace
   before proposing any HPL behavior change.
2. **BP/Requiem menus, notes and Requiem keypad:** first run the existing headset
   checklist. If native GUI controls prove difficult, capture cursor ownership,
   focus, pressed/drag/released edges and the hovered native widget. Compare
   Two Forks' complete pointer lifecycle and active-action prompts with our
   already-implemented native GUI and binding routes. Preserve game callbacks.
3. **Near-wall eye clipping and scene transitions:** only after a real headset
   reproduction, measure eye-plane visibility against accepted native player
   motion. Portal1VR's checked trace and stereo-clearance method are diagnostic
   references. Treat script-owned cameras, cutscenes, menus and mirror focus as
   independent transitions; never invent physical colliders or per-game offsets.
4. **Device-specific UX and physical interactions:** Vive/WMR binding omissions,
   Index finger identity and BP hand/contact imperfections already have owning
   evidence gates. Compare profile-aware prompts (Two Forks/OpenMW) or optional
   gesture feedback (JKXR/Lambda1VR) only when a real device/interaction trace
   distinguishes the deficiency from an existing working path.

Research method: GitHub README/release/API review, selected source inspection
and current local capability/architecture comparison on 2026-11-23. No external
code was copied, installed, built or headset-tested. External demonstrations,
project test claims and release notes remain author evidence. Repeat the source
and license review at a pinned commit before any implementation.
