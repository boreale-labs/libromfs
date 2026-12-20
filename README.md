<div align="center">

<img src=".github/readme/banner.png" alt="libromfs" width="100%">

### libromfs — Embed your resources in the binary, on every console

**resources · CMake · generator · C++23**

[![Build](https://github.com/boreale-labs/libromfs/actions/workflows/build.yml/badge.svg)](https://github.com/boreale-labs/libromfs/actions/workflows/build.yml)
[![status: internal fork](https://img.shields.io/badge/status-internal%20fork-orange)](README.md)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

</div>

---

This is a **fork of [libromfs](https://github.com/WerWolv/libromfs)** by WerWolv,
a small library that embeds static resources into a C++ binary with CMake. The
`aurore` branch is where [Aurore](https://github.com/boreale-labs/Aurore), the
Switch-like interface library of
[Boréale](https://boreale.dev/?utm_source=github&utm_medium=readme), takes it as a
submodule instead of carrying a copy.

## 🔧 What differs from upstream

The `aurore` branch starts from upstream commit `c8e0549` (2023) and adds what
Aurore's consoles need:

- **A prebuilt generator**: `LIBROMFS_PREBUILT_GENERATOR` points at a
  `libromfs-generator` built for the host once. It takes the project name and the
  resource folder as arguments, so one binary serves every app, including
  cross-compiled ones (Switch, 3DS, Vita, PS4, Android, webOS).
- **Optional Boost.Filesystem**: `USE_BOOST_FILESYSTEM` for toolchains without
  `std::filesystem`.
- **Loose files first** (development): when `AURORE_RESOURCES_DIR` names a folder laid
  out like the resources folder, a file found there is used instead of the embedded
  one, so XML, images or translations change without a rebuild. Only files inside
  that folder are read: a path leaving it (absolute, `..`, or a symlink out) is
  refused and the embedded copy is used.
- **C++23**, like Aurore: `std::span` and `<filesystem>` from the standard library.

**Switch 2** (checked 2026-12-20): the CI's `Switch 2 (libounce)` job cross-compiles a
project that embeds a resource with [ounce-devkit](https://github.com/ouncebrew/ounce-devkit)'s
libounce on devkitA64, using the prebuilt host generator. It needs no change to the library.
Compile only, never run on a console.

Upstream has moved on since (`#embed`, zlib compression, tests). Taking those
changes is tracked in the Boréale plans; this fork stays on the 2023 base until it
does.

## 📖 Documentation

The upstream README, which documents the CMake variables and the API, is kept in
[`docs/upstream-readme.md`](docs/upstream-readme.md). Mind the differences above.

## 🤝 Contributing

Pull requests go to the `aurore` branch and are squashed. Bugs in this fork go to
this repository's issues; bugs that also exist in upstream go to the
[libromfs tracker](https://github.com/WerWolv/libromfs/issues).

## 🧭 How it's made

[![Human-led, AI-assisted](https://raw.githubusercontent.com/boreale-labs/boreale/main/branding/badge-ai.svg)](https://boreale.dev/how/?utm_source=github&utm_medium=readme)

The fork is maintained by [JigSawFr](https://github.com/JigSawFr), a full-stack
engineer who has shipped production software for years, with AI coding
assistants as part of the toolbox.

- **I decide**: what is taken from upstream, and what ships.
- **AI helps write**: adapting patches, docs and tests.
- **I review everything**: every change is read, built and tested before it
  reaches `aurore`.

The original libromfs code is the work of WerWolv and its contributors; nothing
here calls an AI service.

## 📜 License and credits

**MIT**, unchanged from libromfs: see [`LICENSE`](LICENSE). libromfs is the work of
WerWolv and its contributors; this fork keeps their copyright and credits. Part of
[Boréale](https://boreale.dev/?utm_source=github&utm_medium=readme) with
[PlayGuard](https://github.com/boreale-labs/PlayGuard),
[PlayShelf](https://github.com/boreale-labs/PlayShelf) and
[Aurore](https://github.com/boreale-labs/Aurore).
