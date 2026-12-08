<p align="center"><img src="docs/img/header.png" width="760" alt="animate: live screens and animated paints on MX Bikes models. No app."></p>

# Animate

[Download](https://github.com/Frostn1/animate/releases/latest) · [Creator guide](https://github.com/Frostn1/frostmod/blob/main/docs/ANIMATE.md) · [Source](https://github.com/Frostn1/frostmod/blob/main/src/animate.cpp)

<p>
<img src="docs/img/badges/mxbikes.svg" alt="MX Bikes plugin">
<img src="docs/img/badges/windows.svg" alt="Windows x64">
<img src="docs/img/badges/signed.svg" alt="Signed by Creste LLC">
<img src="docs/img/badges/updates.svg" alt="Updates itself">
</p>

**Live screens and animated paints on MX Bikes models, from one plugin file.**

`animate.dlo` is an MX Bikes plugin. It finds a model's screen by its `frost_custom` texture and draws live game data on it every frame (lap time, PB, rpm, speed, gear), straight from the game's own telemetry. It also plays animated paints. The rider needs no app and no account.

> **Drop `animate.dlo` into `MX Bikes\plugins` → start the game → done.**

<p align="center"><img src="docs/img/log.png" width="760" alt="animate.log updating itself from one version to the next"></p>
<p align="center"><sub>A real <code>plugins\animate.log</code> from a test install: the plugin finds a newer release, installs it, and the next game start runs it.</sub></p>

## Download

Get **[animate.dlo from the latest release](https://github.com/Frostn1/animate/releases/latest)** and copy it into `<MX Bikes>\plugins\`. Every release is code-signed by Creste LLC with Azure Artifact Signing.

## How it updates

<p align="center"><img src="docs/img/how.png" width="560" alt="Game starts, newer tag, signature check, swap"></p>

- **Off the game's threads.** At each game start, a background thread asks this repo's `releases/latest` for a newer tag than its own version. The game never waits on it.
- **GitHub only.** The download is fetched only over https from GitHub's release hosts, into `animate.dlo.new`.
- **Signature first.** Windows (`WinVerifyTrust`) must confirm the file is signed by Creste LLC. If it isn't, the file is deleted and nothing changes.
- **Swap, then next start.** A loaded plugin can be renamed but not overwritten. So the running file becomes `animate.dlo.old` and the new one takes its name. The next start runs it and deletes `.old`.
- **Your choice.** Add `[plugin]` and `update = off` to `plugins\animate.ini` to keep the version you have.

## What's in it

- **Live screens.** Up to eight screens per model: a watch, a dash, a single big value, glowing rims, a race number plate and strings of bulbs.
- **Animation packs.** Screen designs from pictures, sprite sheets driven by rpm, speed, gear or time, text and bars. `]` and `[` switch packs in game.
- **Animated paints.** Paints that move, from frames or Lottie.
- **Glow.** Screens can light themselves, with a halo round them.
- **Plays nice.** With MXB App drawing on a screen, Animate leaves that screen to the app.

## Docs

| Guides | Examples |
| --- | --- |
| [Creator guide: screens, packs, config](https://github.com/Frostn1/frostmod/blob/main/docs/ANIMATE.md) | [Pack: big-rpm](https://github.com/Frostn1/frostmod/tree/main/docs/animate/packs/big-rpm) |
| [Screen templates](https://github.com/Frostn1/frostmod/blob/main/docs/LAPTIMER.md) | [Pack: rev-bars](https://github.com/Frostn1/frostmod/tree/main/docs/animate/packs/rev-bars) |

## Develop

The source lives in [Frostn1/frostmod](https://github.com/Frostn1/frostmod) (`src/animate.cpp`). This repo holds the releases, which FrostMod's release build publishes here.

```
cmake -B build -A x64
cmake --build build --config Release --target animate
```

<p align="center"><img src="docs/img/footer.png" width="760" alt="animate"></p>

<p align="center"><sub>Source: MIT licence, in <a href="https://github.com/Frostn1/frostmod">Frostn1/frostmod</a>. Release binaries are code-signed by Creste LLC.</sub></p>
