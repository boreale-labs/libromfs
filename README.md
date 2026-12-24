<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/banner-light.webp">
  <img src=".github/readme/banner-dark.webp" alt="libromfs: Boréale's fork of libromfs, files embedded in a C++ binary" width="760">
</picture>

</div>

# libromfs

A fork of [libromfs](https://github.com/WerWolv/libromfs) by WerWolv, a library that embeds a folder of files into a C++ binary with CMake. The `aurore` branch is upstream's 2023 version plus what is listed below.

It exists for [Aurore](https://github.com/boreale-labs/Aurore), the UI library of [Boréale](https://boreale.dev/?utm_source=github&utm_medium=readme), which includes it as the submodule `library/lib/extern/libromfs`. Aurore's `AURORE_LIBROMFS` option uses it to build an app's resources into the program: always on Android, iOS and webOS, on request on the desktop.

[![Build](https://github.com/boreale-labs/libromfs/actions/workflows/build.yml/badge.svg)](https://github.com/boreale-labs/libromfs/actions/workflows/build.yml)
[![status: internal fork](https://img.shields.io/badge/status-internal%20fork-orange)](README.md)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Upstream's README, with the API](docs/upstream-readme.md)

> [!NOTE]
> Looking for libromfs itself? Take it from [WerWolv/libromfs](https://github.com/WerWolv/libromfs), which has moved on since this fork's base.

## What differs from upstream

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

> [!WARNING]
> CI cross-compiles a project that embeds a resource for the Switch 2, with [ounce-devkit](https://github.com/ouncebrew/ounce-devkit)'s libounce. It has never been run on a console.

## Following upstream

- `master` mirrors `WerWolv/libromfs` and takes no commit of ours.
- `aurore` starts from [`c8e0549`](https://github.com/WerWolv/libromfs/commit/c8e0549) (June 2023). Upstream's later work (`#embed`, zlib compression, its tests) is not in it yet.
- When a change is taken, it is with `git cherry-pick -x`, so that the commit keeps its author and says where it comes from.

## Use it

```cmake
set(LIBROMFS_PROJECT_NAME ${PROJECT_NAME})
set(LIBROMFS_RESOURCE_LOCATION "${CMAKE_SOURCE_DIR}/romfs")
# When cross-compiling: a generator built for the host beforehand.
# set(LIBROMFS_PREBUILT_GENERATOR /path/to/libromfs-generator)
add_subdirectory(libromfs)
target_compile_features(my_app PRIVATE cxx_std_23)  # its header needs it
target_link_libraries(my_app PRIVATE ${LIBROMFS_LIBRARY})
```

The generator is built for the host with `cmake -S generator -B build-generator && cmake --build build-generator`. In the code, `romfs::get("path/to/file.txt")` returns the file; the rest of the API is in [upstream's README](docs/upstream-readme.md).

## Layout

| Folder | Content |
|---|---|
| [`generator/`](generator/) | `libromfs-generator`, which writes the resources as C++ (arguments: project name, folder) |
| [`lib/`](lib/) | The library: `romfs/romfs.hpp` and its source |

## Contributing

Pull requests go to the `aurore` branch and are squashed, except those that bring upstream's commits, merged with a merge commit. Bugs of this fork go to [its issues](https://github.com/boreale-labs/libromfs/issues), bugs libromfs has too to [libromfs's](https://github.com/WerWolv/libromfs/issues).

## How it's made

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

## License and credits

**MIT**, unchanged from libromfs: see [`LICENSE`](LICENSE). libromfs is the work of WerWolv and its contributors; this fork keeps their copyright and credits.

This fork is not affiliated with or endorsed by the libromfs project.
