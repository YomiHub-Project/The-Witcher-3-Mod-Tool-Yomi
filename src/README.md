# src/windows

Game-specific Windows code of this extension, compiled into Yomi-Game Mod Launcher at build time (`tools_src/fetch_ext_src.ps1` reads `extensions.lock` and downloads these files pinned by commit + SHA-256).

This game uses only the shared engines of the app core (3Dmigoto / .pak / asset mods), so it has no game-specific Windows code: shared code is kept once in the core instead of being copied into every extension.

# src/android

Kotlin counterpart for the Android app (Google Antigravity). Same rule: only game-specific code lives here.
