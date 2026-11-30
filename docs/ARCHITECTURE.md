# Architecture

Penumbra VR Framework is one user-facing project with asymmetric integrations.
Shared runtime code owns behavior that is genuinely game-neutral; each game keeps
its renderer, native object access, physics/gameplay ownership and exact-build
binary data behind a backend or product adapter.

## Product boundary

| Game | Integration model | Current role |
| --- | --- | --- |
| Overture | Framework-owned source product built from the imported HPL1/game host | Proven behavioral reference and first shared-runtime consumer |
| Black Plague | Exact-build binary backend loaded through a managed bootstrap | Active second-backend integration and portability proof |
| Requiem | Exact-build binary backend sharing the ALUT bootstrap and `redist` deployment transaction with Black Plague | Active third consumer; representative gameplay headset evidence, broader validation pending |

Rework `23c890f` is the proven Overture baseline. It is reference evidence, not a
runtime or build dependency of the Framework-owned Overture product.

## Layers and ownership

### Shared runtime

Shared runtime owns reusable policy and data contracts:

- OpenVR session/pose data and renderer-neutral eye information;
- tracking-space transforms, world yaw/recenter and play-mode semantics;
- logical input state, action mapping and haptic policy;
- settings types, limits, persistence semantics and editor policy;
- metric locomotion and accepted-body-motion policy;
- hand pose conditioning, grab/contact mathematics and reusable interaction
  policy;
- stereo/render-target policy and visual calibration that does not depend on a
  specific HPL renderer layout;
- reusable spatial-audio policy such as HRTF configuration and environmental
  parameter data.

Shared runtime does not contain game RVAs, binary signatures, native player/body
layouts or model-specific grip/socket values.

### Backends/adapters

A backend owns the narrow native boundary required by its game:

- renderer/frame entry points and camera/native object access;
- character body, collision and native movement state;
- entity enumeration, object ownership and mechanism lifecycle;
- native input/action calls and UI state;
- exact-build hooks, signatures, calling conventions and structure fields;
- game-specific audio/render integration.

One exact callsite has one owner. Other consumers bind through explicit status or
fan-out instead of stacking independent hooks over the same instruction.

### Profiles/data

Profiles and source-controlled assets own values that are demonstrated but not
universal policy: controller bindings, rig/bone mappings, model/tool sockets,
localization, exact-build manifests, deployment payloads and recommended
configuration data.

## Evidence model

Implementation state is deliberately distinct from validation state:

`planned` → `implemented` → `host-tested` → `live-tested` → `headset-validated` → `supported`

A compile, unit test or exact-image verifier does not imply live or headset
validation. Evidence is scoped to the game/build/capability that produced it.
`docs/SUPPORTED_BUILDS.md` records executable identity and support level;
`docs/TRILOGY_PARITY_PLAN.md` records capability consumption.

Exact binary facts live primarily in `manifests/<game>/<sha256>.json` and backend
constants with provenance. Versioned prose summarizes conclusions instead of
retaining session-by-session reverse-engineering chronology.

## Overture architecture

`products/overture` is an autonomous source/build/package host. Its compile path
bridges the game/HPL source into Framework adapters and shared runtime:

```text
PenumbraOverture / HPL1Engine
        |
OvertureSourceIntegration
        |
OvertureBackend
        |
shared runtime policies
```

The product preserves its own game resources, shaders, audio wrapper, controller
assets, installer and release documentation. Framework changes must keep the
Overture product green while shared behavior evolves.

## Black Plague architecture

Black Plague uses the allowlisted Steam x86 build. The normal development
installation deploys an ALUT proxy bootstrap, the Framework probe, OpenVR assets,
hand texture, localization and generated HRTF configuration through the payload
contract in `assets/deployment/manifest.json`.

The bootstrap validates the exact executable and waits for the demonstrated
runtime-readiness boundary before deeper renderer hooks become active. The probe
uses process-lifetime residency: shutdown restores owned hooks/resources but the
DLL remains loaded until game exit because live evidence disproved safe unload.

The ordinary Steam **Play** bootstrap path has reached gameplay VR on the
allowlisted build. Subsequent presentation-pacing and packaged-hand-texture corrections have
scoped maintainer gameplay acceptance. The current installed trilogy checklist
is recorded in `releases/1.0.7-headset-acceptance.json`; broader hardware and
progression remain separate.

### Presentation and tracking

The active path is conceptually:

```text
OpenVR pose
   |
tracking/world-yaw policy
   |
visibility preparation -----> per-eye camera transaction
                                |              |
                           left eye        right eye
                                \              /
                                 compositor submit
```

A compositor pose sequence is consumed once. When the game reaches an eye render
without a fresh visibility-owned sequence, the renderer can acquire a fresh pose
for that outer loop instead of alternating a native-only frame. Camera/GL state
is restored transactionally around eye work.

Diagnostics are observational and must not become a presentation dependency.
Render-thread telemetry uses non-blocking publication: if its diagnostic lock is
busy, that sample is dropped and counted instead of stalling the VR frame. Locks
that protect functional tracking, camera, gameplay or lifecycle state remain
blocking where correctness requires serialization.

This is a framework-wide invariant. Black Plague is the first consumer where the
rule is enforced explicitly because its probe publishes render-thread telemetry.
Overture does not currently use that probe path, so its existing diagnostic and
profiling paths remain subject to a later audit against the same invariant.
Requiem must follow the rule as equivalent instrumentation is introduced.

Author-authored map-start yaw remains game-owned. The backend compensates only the
mapped native spawn-yaw delta out of VR world yaw so door/map transitions do not
silently redefine the user's tracked world. The per-eye camera transaction also
publishes the eye-derived native camera position together with view/projection
matrices. Black Plague billboards and beams use that position for camera-facing
orientation, so it must describe the same eye as the matrices until the original
camera state is restored. Camera-facing particles have a separate per-eye refresh
boundary because geometry generated for one eye cannot be reused blindly for the
other.

Black Plague's `room_scale_camera` composition consumes backend-owned fresh
feet/reconciliation samples without native game calls. A yaw change suppresses
old horizontal prediction while preserving calibrated height and the accepted
world anchor. A tracking-origin change still rejects the placement. The native
body adapter retains freshness/generation and physics-update ownership.

### Body and locomotion

The native physics loop remains the single owner of `iCharacterBody::Update`.
The adapter never calls it a second time. VR contributes horizontal intent and
observes/filters the displacement accepted by the native collision solver.

Shared policy provides:

- HMD-relative metric walk/sprint (`3/4.5 m/s` normal trilogy policy);
- physical room-scale translation;
- accepted-motion reconciliation and tracking-anchor carry;
- physical/button/hybrid crouch intent;
- accepted-travel footstep cadence.

Black Plague owns the exact body/collision boundary, native step behavior,
movement-state restrictions and player lifecycle checks. Physical HMD motion
must never credit lateral/backward collision correction as accepted head motion;
the current release projects actual body motion onto the requested physical
direction and clamps it to the request length.
The BP body observer also owns motion attribution: a pure physical request's
initial horizontal collision residual must not re-enter the head anchor as
locomotion carry. Native motion outside that solve and real mixed stick intent
retain their independently observed carry; shared reconciliation consumes the
backend's explicit attribution rather than inferring it from total travel.

Physical room-scale requests retain the Rework 5 cm bound. Stick locomotion
keeps its metric displacement independently of that bound, including mixed
requests, so its speed does not depend on update frequency. Both binary hosts
also adapt their independently verified native step-success blocks: an accepted
VR ascent cannot advance past the ray-measured surface height. Native step
selection, collision and the one physics update remain backend-owned; the shared
policy contains only the positive-height bound.

### Hands and interaction

OpenVR actions publish grip/aim/skeletal inputs. Shared hand policy conditions
finger channels and provides reusable contact/grab math. Black Plague maps those
outputs onto its exact native entities and physics.

Free bodies, native `Move` interactions and constrained mechanisms are distinct
ownership families. Free-body placement can be Framework-owned after native
selection, while doors/sliders/hinges preserve native lifecycle and joints and
consume only demonstrated shared servo/contact behavior. Unknown mechanism
families fail closed. While a Framework-owned `Grab=6` body is held, Black Plague
reproduces Rework's active/enabled/non-autodisable lifecycle. Single rigid props
consume its tracked transform. A closed dynamic
component with at least two bodies instead receives bounded Newton contact
velocity corrections across its connected dynamic bodies and contact/angular
drive on the selected body; it never writes
one bone's matrix independently of the joint solver. Animation companions do
not consume dynamic-graph capacity. Release restores native ownership.
Native `Grab=6` Objects with world/static endpoints have a separate constrained
contact route using that bounded dynamic-component correction. Static roots,
animation companions and disconnected components receive no writes. Newton
retains joint limits and script ownership; constrained holds receive neither a
wrist angular-velocity override nor tracked throwing velocity on release.
Black Plague and Requiem consume one runtime implementation of the bounded
contact-velocity and wrist calculations in `vr_articulated_grab_policy.hpp`.
Their native graph discovery, accepted-state lifecycle, solver calls and body
layouts remain backend-owned. The extraction preserves the existing BP
algorithm and its Requiem consumer rather than introducing another grab model.
VR Push release consumes Rework's transition-only behavior through the native
state owner; it omits BP's subsequent camera-directed release impulse, including
guarded cancellation. Native-origin Push retains its original release handler.
Hinge application converts the origin-based servo's linear velocity to velocity
at the native centre of mass. Joint limits, controllers and script callbacks
remain game-owned.

Palm collision controls visible/resolved hand placement; raw controller aim
remains available for pointing and bounded acquisition assistance. Tool sockets
and rig-specific axes stay in per-game/profile data.

### UI and settings

Black Plague consumes the shared settings schema through
`%LOCALAPPDATA%\PenumbraVR\settings.ini` and a native `VR Settings` page inserted
through the verified first-level Start menu boundary. The native widget
lifecycle and English/Spanish labels live in
`src/adapters/hpl1/native_vr_settings_menu.inl`, consumed by BP and Requiem.
Each backend supplies independently mapped RVAs, native layouts and supported
setting rows; shared runtime retains the setting semantics. Requiem observes
its already-owned native input update to populate an existing Start page on the
game thread even when its initial activation predates hook installation. Input/presentation settings that are
safe to refresh apply live; render-scale/audio startup settings keep their
restart semantics.

Inventory/notebook activation reuses mapped native actions. The current release
keeps drag, default-use and contextual item actions distinct at their verified
native query boundaries, and redirects the native `UseItem=4` pick through the
active controller aim while preserving the game's red/green usability result.
Black Plague's top-level inventory dispatcher explicitly consumes right button
`2` without forwarding it, even though the slot/context implementations still
handle that button. The backend therefore adapts only that verified target
boundary: the VR context-action edge is forwarded directly to the active native
context or hovered inventory widget while all other inventory dispatch remains
native.
The native 800x600 draw queue is captured once into a transparent surface and
composited into both eyes. During gameplay it carries HUD/messages on the
head-relative plane with configurable `SubtitleScale`; this scales the whole
captured queue. The shared GameMessage-only font-call adapter additionally centers
the complete message block and doubles its native font/spacing, using Rework
wrapping with native glyph metrics. BP and Requiem supply their independently
verified callers and font/string ABI to
`src/adapters/hpl1/native_message_presentation.inl`. Radio/menu callers retain their native
layout; fade and shadow state stay game-owned. Inventory keeps the stereo world visible and places
that queue on a world-anchored panel at Rework's 1.1 m / 1:750 geometry.
Notebook follows the off hand at Rework's 1:1450 geometry. Full-screen menus
retain their separate captured-panel route. Panel projection and pointer use
the same world transform. BP and Requiem consume shared runtime panel/HUD
geometry; Requiem now applies live `SubtitleScale`, `UiScale` and `UiDistance`
through its render owner and exposes those consumed settings in its native VR
page. The maintainer accepted inventory/notebook, context
actions and UseItem in the installed trilogy checklist. Subtitle scaling and
broader layout/hardware coverage remain separate validation gates.

Black Plague masks equipped flashlight/glowstick mesh and attached billboard
admission during UI visibility preparation and world drawing. This render-only
transaction restores the exact native flags, including already-hidden parts,
without changing the equipped item or its light state. It is independent of
hands updates, which may stop while an interface is active.

### Audio and visuals

HRTF configuration is written before OpenAL device creation. Black Plague also
has an exact-build OpenAL/EFX consumer for the shared mine-gallery reverb/bus
trim. The separate Rework distance/occlusion low-pass behavior still lacks a
safe target boundary.

Both binary backends publish their reconciled central head pose to a shared
tracked-listener adapter before temporary eye-camera overrides. The adapter owns
the named OpenAL listener/context imports, preserving native listener attributes
for fallback and restoring them on tracking/focus/presentation loss or teardown.
Position and physical head orientation use Rework's listener convention; no HPL
Scene layout is assumed and no audio context is created or made current.

The transferable Enhanced Visuals eye stage is available through a renderer-
neutral intermediate/MSAA/final-treatment path with direct-eye fallback. HPL
material/ambient behavior that is specific to Overture stays product-owned until
another backend demonstrates a real reusable boundary.

The two binary backends share a bounded OpenGL refraction-copy implementation.
Each backend owns and verifies its own graphics vtable and exact caller allowlist,
calls the native copy first and supplies an eye-scoped framebuffer/context.
The shared graphics code requires the core/ARB framebuffer API and checks both
read and draw framebuffer identity, texture unit, rectangle binding, viewport,
dimensions and size limits before copying the complete eye. It carries no game
RVAs and never changes bindings; experimental multisample rendering remains
outside the validated BP copy boundary.

### Experimental DirectNR stereo postprocessing

`src/graphics/neural_post_bridge.*` is an opt-in research path between the
completed OpenGL stereo render and the OpenVR compositor submission. Overture's
source adapter and the Black Plague/Requiem `OpenVrSession` adapter supply the
two final color textures, the same-frame OpenVR HMD sample, and per-eye
projection/eye-to-head transforms. The shared bridge owns only the OpenGL
capture/upload, IPC, timeout and original-pair fallback. It does not own game
render hooks, change tracking state or wait for a second pose.
An unsuccessful compositor pose wait invalidates the cached sample before any
later submission. Automatic internal width preserves the source eye aspect
ratio even when the protocol's 1280-pixel width limit requires reducing height.
The companion converts OpenVR projection tangents to the FOV angles in radians
required by DirectNR before synthesizing rotation-based motion vectors.

The x86 game sends both eyes through a process-scoped shared-memory protocol
(`neural_post_protocol.hpp`) to a separate x64 D3D11 DirectNR companion. The
companion uses a **locally supplied** NVIDIA NGX Neural Rendering runtime; no
NVIDIA binary is part of the Framework build or installer. Only one compositor
thread owns the bridge per game process. Initial model warmup is asynchronous;
later pairs are accepted only when both eyes complete for the same request ID
before the configured deadline. A missed frame deadline keeps original stereo
visible and reports Recovering. The render owner polls the outstanding request
without blocking or modifying its input, discards its late output and resumes
with a fresh pair and reset history. A worker fault or a request still pending
after two seconds disables the session and signals companion shutdown.
The render owner polls exit without blocking before
releasing IPC or reusing its process-scoped names. A settings revision retires
the previous worker and warms its replacement asynchronously; old revision
output cannot be submitted. GL transfer errors retain the original stereo pair.
HPL may leave GL errors pending after normal rendering; Neural clears that
inherited error boundary before checking its own transfers rather than treating
an unrelated renderer error as a permanent neural failure. Per-process startup,
activation and bypass reasons are logged under `PenumbraVR/logs/neural-game-*.log`
in local app data.

The transport stage is only an inference proxy. The final OpenGL resolve keeps
the original full-resolution eye and adds the difference between processed and
input proxies, following DirectNR's `CS_Resolve` residual behavior. DirectNR
explicitly selects UNORM views even for incoming sRGB resources, so the GL
resolve subtracts/filters/composes in the same encoded color space. An sRGB
original texture is encoded back after automatic sampling decode; the proxy
bytes must not receive another gamma conversion. Source alpha is preserved.
Capture explicitly saves/disables/restores framebuffer sRGB conversion so the
transport remains encoded bytes regardless of the game's inherited GL state.
An identity model must leave even one-pixel source detail unchanged when the
inference proxy is much smaller; enlarging the proxy as the final eye loses that
detail and is not a valid resolve.

All three native VR menus expose a separate Neural page with nine controls:
enabled, internal height (automatic eye aspect), processing scale, intensity,
passes, style, central-region size, peripheral enabled and peripheral scale.
Accepted changes persist and publish a normalized settings revision to the
render owner; UI callbacks never own GL/NGX resources. The status row reflects
actual startup/warmup/processing/bypass, independently of the saved enabled flag.
Overture stores its preferences in its own VR config. BP/Requiem retain existing
shared settings ownership but isolate Neural keys under `Neural.BlackPlague`
and `Neural.Requiem` sections. Existing gameplay settings remain in `VR`.
Neural defaults to disabled. `NeuralPost.ini` (beside the executable or selected
by `PVR_NEURAL_POST_INI`) supplies local `HostPath`, `RuntimeDirectory` and
`TimeoutMs`; missing dependencies remain unavailable. Standalone GPU probes may
still use INI tuning when no game settings snapshot has been published.
The current DirectNR data uses head rotation to estimate motion and a constant
depth; object motion vectors and real scene depth are unavailable. External
frame generation, if used, follows this postprocess and does not re-enter it.
Game adapters invalidate neural history on artificial yaw, recenter and scene
discontinuities without changing existing gameplay/tracking owners.

The x86 OpenGL -> x64 DirectNR -> OpenGL roundtrip is host-tested with synthetic
stereo frames, including neural output, identity, invalid-pose and delayed-
companion fallback. A wide-eye synthetic case (448x256) additionally verifies
the capped automatic 1280x731 stage. Low-resolution identity and edited-proxy
cases verify fine source edges, alpha, sRGB input/conversion state and GL viewport/color-mask
restoration. This evidence does **not** establish game-live performance,
headset comfort, image quality or public support. The reproducible x64 companion
build lives in `tools/neural_post`, with pinned DirectNR source/license and a
hash-verified NVIDIA definitions header. `tests/neural_post` owns the explicit
GPU probe, including live revision changes and worker retirement. No ignored
research checkout is a build input. Setup now bundles the x64 helper/forwarder
and an optional local-model import/removal action. NVIDIA model bytes are never
part of the public package. `Install-PenumbraNeural.ps1` uses a separate
checksum-checked receipt and preserves the prior INI; full root removal removes
owned Neural support, while Requiem-only removal keeps the shared root.
Missing helper/model or unsupported initialization reports Unavailable and
retains original stereo. See `tools/neural_post/README.md`.

## Deployment direction

The shipped Windows product exposes one unified installer while retaining the
different integration models. Installer responsibilities are:

1. discover Steam/manual installations;
2. fingerprint exact builds and fail closed on unknown hashes;
3. plan every file/executable change before writing;
4. back up and verify originals;
5. apply known executable transforms and payloads transactionally;
6. verify installed hashes/state;
7. support repair and exact rollback.

`assets/deployment/manifest.json` is the payload ownership contract and
`assets/settings/recommended.json` is the optional recommended-profile input.
User calibration must not be silently overwritten.

The experimental Linux/Proton distribution uses separate manual archives and a
Python transaction helper. It applies the Windows payloads to licensed Windows
game files in Steam/Proton, with whole-redist backup/restore and explicit Wine
Documents settings ownership. Its receipts are independent from Windows Setup.
See [Linux release provenance](releases/1.0.15-linux-test1.md) and
[installer design](INSTALLER_DESIGN.md). Runtime compatibility remains an
independent acceptance gate.

## Implementation and evidence ownership

A shared subsystem is considered proven only when a real second consumer uses
it successfully. Current capability state belongs in `TRILOGY_PARITY_PLAN.md`,
build identity and evidence levels in `SUPPORTED_BUILDS.md`, and active work
order in `ROADMAP.md`.
