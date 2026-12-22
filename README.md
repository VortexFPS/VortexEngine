# Vortex Engine builds

Prebuilt [Godot](https://godotengine.org) export templates for
[Vortex Arena](https://github.com/VortexFPS/VortexArena). An export template is the engine program that a
Godot game is packaged into; these are Godot 4.6.3 (.NET) with a few patches the game needs.

**Players do not need anything from here.** Get the game from
[VortexArena releases](https://github.com/VortexFPS/VortexArena/releases) or the
[launcher](https://github.com/VortexFPS/VortexLauncher).

## Using them

The game repository names the exact file and SHA-256 it builds with in
`tools/engine-patches/engine.lock.json`, and fetches it with `./vx engine`.

| File | For |
| --- | --- |
| `godot.windows.template_release.x86_64.mono.exe` | Windows client and server |
| `godot.linuxbsd.template_release.x86_64.mono` | Linux client and server |
| `godot.linuxbsd.template_release.arm64.mono` | ARM64 Linux server |
| `godot.macos.template_release.universal.mono.zip` | macOS client (Apple silicon and Intel), in the zip form Godot's exporter opens |

## Building a new set

1. Change the patches in VortexArena's `tools/engine-patches/`.
2. Run the **build-templates** workflow here with the next `vortex_rev` and `publish` turned on.
3. Copy the hashes from the job summaries into VortexArena's `engine.lock.json`.

Published files are never replaced, because the game pins them by hash.

## Licence

Godot is MIT licensed; see `LICENSE-GODOT.txt` and `COPYRIGHT-GODOT.txt`. The patches are in the VortexArena
repository, each with a link to the upstream change it comes from.
