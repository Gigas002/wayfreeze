# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-14

### Changed

- Dependency requirements name only the major version (`clap = "4"`, not `"4.6"`).
- On waycapture 0.2, whose API names no consumer (`CaptureConnection`, …). Live tests run
  when `WAYCAPTURE_LIVE_TESTS=1` (was `WAYSHOT_LIVE_TESTS` or `WAYSIP_LIVE_TESTS`).

## [0.1.2] - 2026-12-13

### Fixed

- wayfreeze: a rotated output freezes upright again with dmabuf capture (the default): it
  takes waycapture 0.1.1, whose dmabuf buffers carry the transform the capture frame
  reports, not the output's.

## [0.1.1] - 2026-12-13

### Fixed

- wayfreeze: the binary's crate takes its description from the workspace, so Cargo no longer warns about an unused `workspace.package.description`.

## [0.1.0] - 2026-12-13

First release: wayfreeze, split from wayshot's monorepo (`experimental/monorepo`, 598cf66),
over [waycapture](https://github.com/gigas002/waycapture). It replaces wayshot's and
waysip's `--freeze`.

### Added

- `wayfreeze -- cmd`: freezes every output on its own capture (dmabuf on the compositor's
  GPU, else shm, never converted), runs `cmd` and exits with its status; plain `wayfreeze`
  prints `ready` once frozen and holds the freeze until killed or its stdin closes.
- `kwin` feature: freezing on KDE on KWin's ScreenShot2 images; `data/wayfreeze.desktop`
  grants it.
- Crates `wayfreeze-wayland` (the frozen overlay) and `wayfreeze-app`.
