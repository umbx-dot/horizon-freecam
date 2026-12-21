# Freecam+ for Horizon

![Freecam+ icon](icon.png)

A native mod for [Horizon](https://github.com/horizon-rust/horizon). Press a key and your camera leaves your body. Fly it anywhere and look around freely while your player stays exactly where you left it, facing the same way.

## Controls

| Input | Action |
|---|---|
| **U** | Turn freecam on or off (change it in Options, Mods, Freecam+) |
| W A S D | Move the camera |
| Space and Left Shift | Move up and down |
| Left Ctrl | Move twice as fast while held |
| Mouse | Look around. Your player does not turn |
| Mouse wheel | Change the speed. It is remembered |

Your body stays visible where you left it, and chat and menus work as usual while the camera is away.

## Settings

Open Options, Mods, Freecam+.

| Setting | Default | What it does |
|---|---|---|
| Through walls | On | When off, the camera stops at solid blocks |
| Speed | 1 block per tick | A slider from 0.05 to 8. The mouse wheel changes it while you fly |

The toggle key (U by default) is in Options, Controls.

## Multiplayer

Only your camera moves. Your player sends no movement and no rotation, so the server sees you standing still. The camera can only show chunks your game has loaded. Some servers do not allow freecam, so check their rules first.

## Install

In the Horizon launcher, open Mods and install Freecam+, or use Add from GitHub with this repository's link. Then build your native mods in the launcher as usual.

## Build from source

Freecam+ is a `.hmod`: Rust source that the launcher compiles against the prebuilt Horizon build pinned in `horizon-mod.toml` (`[native] horizon`). You need Rust and the `cargo horizon-mod` tool from Horizon.

| Command | What it does |
|---|---|
| `cargo horizon-mod check` | Fetches the pinned build's SDK into `.horizon/sdk/` and checks the mod compiles |
| `cargo test --lib` | Runs the tests of the camera logic |
| `cargo horizon-mod build` | Writes `target/horizon-mod/freecam_plus.hmod` |
| `python tools/make_icon.py` | Redraws `icon.png` |

Freecam+ uses Horizon's mod API: the toggle key mapping, `input_key`, `client_tick_post`, `movement_input`, `camera_pose`, `player_turn` (mouse look), `mouse_scrolling` and two settings the game draws in Options, Mods. It uses no mixin, so it is not tied to one Horizon build: it is made for the build pinned in `horizon-mod.toml`, and the launcher also compiles it for other builds where nothing it uses has changed (`cargo horizon-mod build` packs the `uses.json` that tells it).

## Horizon updates

Horizon publishes a new Nightly every week. Most of them need nothing from Freecam+: it uses only the mod API, and the package's `uses.json` lets the launcher build it for every Nightly where nothing it uses has changed.

The [`horizon-nightly` workflow](.github/workflows/horizon-nightly.yml) checks that every Monday with [`tools/horizon-nightly.mjs`](tools/horizon-nightly.mjs). When the mod no longer fits the Nightly, or its `Cargo.lock` no longer agrees with the game's, it opens a pull request that moves it there: pin, lock, patch version, a built and checked package. If the code no longer compiles against the new build, the pull request is a draft with the compiler errors and the API changes behind them. Merging the pull request publishes the version: the [release workflow](.github/workflows/release.yml) builds `freecam_plus-<version>.hmod`, attaches it to a release `v<version>` and puts the registry's `[[versions]]` record in the release notes.

The same by hand, with Node 18 or newer and `cargo` and `cargo-horizon-mod` on `PATH`:

| Command | What it does |
|---|---|
| `node tools/horizon-nightly.mjs status` | Whether the mod fits the current Nightly and its lock agrees with the game's |
| `node tools/horizon-nightly.mjs update` | Moves it to the Nightly, only when it needs that |
| `node tools/horizon-nightly.mjs install` | Copies the built package into Horizon's `horizon-native-mods` folder |

Once per repository: turn on Actions (a fork starts with scheduled workflows off) and, under Settings, Actions, General, allow GitHub Actions to create pull requests.

## License

MIT. See [LICENSE](LICENSE).
