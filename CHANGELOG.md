# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-13

### Fixed

- wayfreeze: a rotated output freezes upright again with dmabuf capture (the default): it
  takes waycapture 0.1.1, whose dmabuf buffers carry the transform the capture frame
  reports, not the output's.

## [0.1.1] - 2026-12-13

### Fixed

- wayfreeze: the binary's crate takes its description from the workspace, so Cargo no longer warns about an unused `workspace.package.description`.

## [0.1.0] - 2026-12-13

### Added

- wayfreeze: `kwin` feature, freezing on KDE on KWin's ScreenShot2 images, uploaded into
  shared memory, when the compositor lacks ext-image-copy-capture; `data/wayfreeze.desktop`
  grants it.
- wayfreeze-wayland: `freeze_images` freezes outputs on images the CPU has, uploaded into
  shared memory (waycapture-wayland's `shm::Image`).
- `wayfreeze`, a new binary, and `wayfreeze-app`: `wayfreeze -- cmd` freezes every output on
  its own capture (dmabuf on the compositor's GPU, else shm, never converted), runs `cmd`
  and exits with its status; plain `wayfreeze` prints `ready` once frozen and holds the
  freeze until it is killed or its stdin closes.

- New crate `wayfreeze-wayland` (BSD-2-Clause AND MIT): `freeze` shows each output's
  `CapturedBuffer` (dmabuf or shm) as it is on a layer-shell overlay, sized by
  `wp_viewporter`; dropping the `Freeze` or `unfreeze` takes them away.
  waycapture-wayland's `output::core_transform_to_wl` is public for it.

### Changed

- wayfreeze has its own repository, split from wayshot's monorepo branch
  (`experimental/monorepo`, 598cf66).
- Every crate moved into `crates/`.
- The crate rules moved from `docs/CRATES.md` to `crates/README.md`.
- `crates/README.md` is the crate spec for every family (`waycapture`, `wayshot`, `waypicker`,
  `waycast`, `wayfreeze`, `waysip`); `crates/EXCEPTIONS.toml` lists where the code doesn't
  follow it yet, and the `crates` gate accepts exactly those.

### Removed

- CONTRIBUTING.md, CODE_OF_CONDUCT.md and `.envrc` (direnv for a Nix flake that is gone),
  left from the old repository.
- The Makefile: build with cargo; the README shows how to install the `.desktop` files that
  `kwin` builds need.

- `waysip --freeze` and waysip's `freeze` feature, with its crates.io `libwayshot` 0.10 and
  `image` dependencies: freeze with `wayfreeze -- waysip` instead.

- waycapture-wayland's freeze: `screenshot_freeze`, `RegionCapturer::Freeze`,
  `FreezeCallback`, `Error::FreezeCallbackError` and its layer-shell, `wl_compositor` and
  viewporter bindings, with the `wayland-protocols-wlr` dependency. Freezing is
  `wayfreeze`'s (`wayfreeze-wayland` shows the captures).

### Fixed

- On a compositor without ext-image-copy-capture (KDE, GNOME), every binary said "bind
  error: the requested global was not found in the registry": it now names the protocol
  (`Cannot find required wayland protocol: ext_image_copy_capture_manager_v1`).
- wayfreeze-wayland: `freeze_images` uploads as ARGB or XRGB8888 (`upload_format`), the
  formats every compositor has: KWin refused XBGR8888, its own screenshots' format.

