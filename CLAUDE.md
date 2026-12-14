# CLAUDE.md — Vita3K-Android-V

Vita3K-Android-V is the Victorious fork of [Vita3K/Vita3K-Android](https://github.com/Vita3K/Vita3K-Android), the Android branch of Vita3K, an experimental PlayStation Vita emulator. Default branch: `android`.

It belongs to the **Victorious Arcade**, the gaming group (with Dolphin-V, Shipwright-Ports-V, Vita3K-Android-V, VictorLink64, victorops-zombies, BOZ, VictorBreach and VictorQuest), which is separate from the Victorious Fleet: do not add fleet integration (DroidCommand bridges, fleet signing key, fleet index) here.

## State of the fork

- **No Victorious changes yet.** The fork is identical to upstream at `72cee29` (2025-02-22).
- Upstream has not moved since that date either. Its README says this repo holds Android code *before* it is merged into the main [Vita3K/Vita3K](https://github.com/Vita3K/Vita3K) repository, that Android-only pull requests go here and everything else goes to the main repo, and that the branch **can be force-pushed**.
- `.github/workflows/` has `android.yml`, `c-cpp.yml`, `codeql-analysis.yml` and `labeler.yml`, but GitHub Actions has never run on this fork, so nothing here has been built in CI.

Before building anything Victorious on top of this fork, check whether the main Vita3K repository now carries the Android code, and decide with the owner which one to base on. Work on a frozen branch would be hard to carry forward.

## Rules for this fork

- Keep Victorious changes small and in their own files where possible, so a rebase onto newer upstream stays possible.
- Never add game images, firmware or keys. Users supply their own legally dumped firmware and games.
- Format C++ with the repo's `.clang-format` (`format.sh`); upstream checks it with `.github/format-check.sh`.

## Build

Follow the Android section of [building.md](building.md): Android SDK and NDK (`ANDROID_NDK_HOME` set), vcpkg for the arm64-android dependencies it lists, and the submodules under `external/` (`git submodule update --init --recursive`). Build from Android Studio or with the repo-root `gradlew`. An unpatched SDL builds and runs but crashes when loading a custom GPU driver; building.md explains.

*Victorious Framework*
