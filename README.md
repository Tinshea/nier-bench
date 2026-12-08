<p align="center">
  <img src="assets/banner.jpg" alt="nier-bench: a built-in style benchmark for NieR:Automata" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB" alt="Python 3.12">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C" alt="C++20">
  <img src="https://img.shields.io/badge/DirectX-12-107C10" alt="DirectX 12">
  <img src="https://img.shields.io/badge/PresentMon-2.x-0071C5" alt="PresentMon 2.x">
  <img src="https://img.shields.io/badge/platform-Windows-lightgrey" alt="Windows">
  <img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-blue" alt="PolyForm Noncommercial 1.0.0">
  <img src="https://img.shields.io/badge/status-specification-orange" alt="Specification stage">
</p>

# nier-bench

A **built-in style benchmark for NieR:Automata**, the kind recent PC games ship with: one command starts the game, a sequence of prepared scenes plays without anyone touching the keyboard, and a report comes out with frame times, stutter, GPU time, video memory, image quality and a comparison with previous runs.

NieR:Automata has no benchmark mode, so this project builds one around the game: saves at chosen places, scripted paths and camera moves, an in-process probe loaded by NAMS / YoRHa Protocol, and [PresentMon](https://github.com/GameTechDev/PresentMon) for displayed frames.

It is the test bench of [**nier-fsr-yp**](https://github.com/Tinshea/nier-fsr-yp), the FSR 3.1 / FSR 4 and frame generation plugin for the game: the goal is to compare its settings with numbers you can trust, and to catch regressions between builds.

> **Status: specification.** Nothing runs yet. The full design is in [`SPEC.md`](SPEC.md) (in French), written so the work can be done phase by phase.

---

## What it will measure

| Area | Metrics |
|---|---|
| **Performance** | rendered and displayed FPS (frame generation counted apart), median, 1 % and 0.1 % lows, worst frame, stutters per minute, frame pacing |
| **GPU / CPU** | GPU busy time per frame, GPU-bound vs CPU-bound share, optional GPU time per render pass |
| **Upscaler** | FSR cost per frame, FSR version and mode, generated frames, object velocity sent (read from the nier-fsr-yp log) |
| **Memory** | video memory (local and shared), process memory, FidelityFX context sizes |
| **Latency** | PresentMon's estimate, with and without frame generation |
| **Image quality** | FLIP, SSIM and PSNR against a reference, temporal flicker, ghosting behind moving objects, sharpness, zoomed side-by-side crops |
| **System** | GPU, driver, CPU, display mode, game / NAMS / plugin fingerprints, the exact settings used |

Every configuration runs **three times, interleaved**, and results come with **95 % confidence intervals**. A difference is only called "faster" or "slower" when the interval excludes zero.

## How a run works

```
nierbench run --preset standard --matrix config/matrix.toml
```

1. **Preflight and safety copies.** The game must be closed and Steam running. Saves, `lodmod.toml` and the plugin settings are copied and fingerprinted.
2. **Configuration.** The tested settings are written (render scale, FSR version and mode, frame generation...).
3. **Launch and load.** The game starts on the main display, the benchmark save is loaded, and the run waits for the game's 60 FPS post-load cap to end, by detecting it rather than waiting a fixed time.
4. **Scenes.** Each scene walks 2B to its spot in closed loop, then records named segments: static views, camera pans, runs, real-time cutscenes, combat.
5. **Restore.** Everything is put back and checked byte for byte. If anything differs, the series stops.
6. **Report.** One self-contained HTML file plus JSON and CSV.

## Scenes

| Scene | What it stresses |
|---|---|
| Amusement Park, fireworks | transparent effects, particles, lights |
| Resistance Camp | interior, NPCs, small lights |
| City Ruins overlook | foliage, draw distance, shadows |
| Desert | large surfaces, heat haze, harsh light |
| Forest Kingdom | dense alpha-tested foliage |
| Flooded City | water and reflections |
| Combat arena | effects and many moving objects (statistical, not deterministic) |
| Real-time cutscene | fully repeatable camera |

Scenes are made from **your own saves**: you stand where the scene should start, save in the slot reserved for the benchmark, and run `nierbench scene capture <id>`. No save files are distributed.

## Safety first

The benchmark works on a real player's game. The rules it follows:

- it only writes to **one save slot that you reserve for it**, after you agree;
- it never saves in game, and never touches your other slots, `GameData.dat` or your settings outside a run;
- every file it changes is copied first and **restored and verified by SHA-256** after the run, even after a crash (a pending-restore marker is checked at the next start);
- it never sends keys to another window, and stops if you touch the keyboard or mouse during a run.

## Roadmap

| Phase | Goal | State |
|---|---|---|
| B0 | Foundations: paths, safety module, PresentMon, user decisions | Not started |
| B1 | Minimal probe (`nier_bench.dll`): frame and GPU times, video memory, named pipe | Not started |
| B2 | Runner and one scene, end to end, three identical runs within 2 % | Not started |
| B3 | Configuration matrix, repeats, statistics, HTML report, run comparison | Not started |
| B4 | Repeatable viewpoint: imposed camera paths, real-time cutscenes (research) | Not started |
| B5 | Image quality: captures, reference, FLIP / SSIM / PSNR, flicker, ghosting | Not started |
| B6 | All scenes and presets (`quick`, `standard`, `full`, `iq`, `latency`) | Not started |
| B7 | Polish: guided setup, launcher updates, clear errors | Not started |

## Requirements (planned)

- Windows 10 / 11, NieR:Automata (Steam) running through **NAMS / YoRHa Protocol**
- Python 3.12, and to build the probe: MSVC (C++20) and CMake
- PresentMon 2.x (downloaded and checked by `nierbench doctor`)
- Optional: [nier-fsr-yp](https://github.com/Tinshea/nier-fsr-yp) for FSR settings and FSR-specific metrics

## Disclaimer

Unofficial fan project, not affiliated with Square Enix, PlatinumGames, the YoRHa Protocol / NAMS authors, AMD or Intel. NieR:Automata is a trademark of Square Enix. Use at your own risk; keep your own backups of your saves.

## License

[PolyForm Noncommercial 1.0.0](LICENSE): free to use, study, modify and share for any noncommercial purpose; commercial use is not allowed.
