# Release source and notices

Framework v1.0.0 was the first public Framework release. Current stable
v1.0.15 and experimental Proton distribution evidence are documented in
[CLOSURE_STATUS.md](CLOSURE_STATUS.md).

The versioned release builder supplies `PenumbraVR-Source-1.0.15.zip` alongside
the installer. It contains the exact committed Framework/Overture/HPL source,
build scripts, dependency headers/link inputs and retained notices, plus the
upstream source archives pinned by `assets/deployment/redistribution.json`.
The setup archive also carries those upstream archives under `sources/`.
Never publish the setup alone without its corresponding source and checksums.

OpenAL Soft is dynamically loaded as an app-local `OpenAL32.dll`. The carried
x86 DLL is byte-identical to `bin/Win32/soft_oal.dll` in the official
[1.25.2 binary release](https://github.com/kcat/openal-soft/releases/tag/1.25.2).
Its LGPL COPYING and PFFFT notice are supplied; the unmodified upstream
[1.25.2 source](https://openal-soft.org/openal-releases/openal-soft-1.25.2.tar.bz2)
is pinned and supplied in full. Users can replace this library; installer hash
verification reports the change and does not silently adopt it.

AngelScript 2.7.1b's official SDK header matches the vendored header after
newline normalization. The complete
[official SDK](https://www.angelcode.com/angelscript/downloads.html) and retained
header notice accompany the release source. Legacy library compiler flags
have not been reconstructed; byte-for-byte binary rebuilds are not claimed.

The release uses game-owned legacy SDL, Cg, Newton, codecs and ALUT libraries
from the player's licensed installation, rather than harvesting system DLLs.
OpenVR's Valve license, HPL GPL/assets/shader notices, OALWrapper's license,
community translation readmes and texture provenance are retained in product
subfolders. Optional translation/texture components default off; their notices
remain available even when the component is not selected.

The Microsoft x86 app-local CRT is selected from the explicit official Visual
Studio redist directory by pinned hashes. It is a build input, not a DLL copied
from Windows. Distribution remains subject to that toolchain's redistribution
terms. The historical mixed dependency bundle is retained in the source tree
as build/provenance input; it does not establish blanket relicensing rights.
Review `THIRD_PARTY.md` and the recorded provenance before any future
redistribution update.

## Experimental Linux/Proton distribution

The manual overlays use Windows payloads, optional resources and notices. No
retail game or NVIDIA model bytes are included. The refresh source reference
and per-archive PE hashes are recorded in the [Linux prerelease record](releases/1.0.15-linux-test1.md).
The original prerelease tag and refreshed asset source reference differ. The
stable Windows Source ZIP is pinned to its own clean build commit and must
retain that provenance; it does not identify every refreshed Linux binary.

## Building the versioned release

Use a clean committed checkout, Visual Studio 2022 C++ Win32 tools, CMake
3.25+, Windows PowerShell 5.1, .NET SDK 9.0.317 (stable servicing patches
accepted), the vendored OpenVR SDK, and an official VS
`VC/Redist/MSVC/<version>/x86/Microsoft.VC143.CRT` directory whose two DLLs
match `products/overture/runtime-dependencies.json`. Do not supply system DLLs.
Download the two official source inputs named and SHA-256 pinned by
`assets/deployment/redistribution.json` into a separate source-input directory.
The builder validates every input before creating artifacts.

```powershell
.\tools\Build-PenumbraVrRelease.ps1 `
  -OutputDirectory .\dist\v1.0.15-release `
  -RuntimeDirectory 'C:\path\to\official\x86\Microsoft.VC143.CRT' `
  -SourceDirectory 'C:\path\to\pinned-source-inputs'
```

The output directory must be new. The builder compiles/tests root Release and
the autonomous Overture product, then exports exact committed source, upstream
sources, notices, `PenumbraVR-Setup-1.0.15.exe`, `PenumbraVR-Source-1.0.15.zip`,
`build-report.json` and `SHA256SUMS.txt`. `-PackageOnly` skips repeating root
build/tests and records that limitation; it still builds/tests Overture.
The report records commit, toolchain, x86 game and x64 Neural PE imports/version/hash, pinned inputs
and acceptance gates. Archive timestamps and ordering are fixed; equality
requires identical file bytes. This does not claim deterministic compiler
output from different machines or reconstructed historical static-library flags.
The builder does not tag, upload, publish or launch games.

## Experimental Neural distribution

The package includes the x64 companion and MIT DirectNR forwarder, with matching
source and license notices. DirectNR and forwarder are pinned to LowPopLabs
revision `0bb6bf86e13ac19a85d7693062c1f74cfcd5f77f`. NGX definitions are fetched
from the hash-verified NVIDIA commit recorded in `tools/neural_post/CMakeLists.txt`.
The NVIDIA SDK license is retained; this software contains source code provided
by NVIDIA Corporation. The model `nvngx_dlssnr.dll` is user-supplied, never in
the Setup or Source ZIP. The installer imports a selected local copy only.
No local game files, model bytes, private logs or machine-specific INIs are
release/source inputs. The helper/forwarder use a static CRT and need no separate
x64 Visual C++ runtime install. Core game processes remain x86.
