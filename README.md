# ToyGine2 Images

Docker images for toygine2 CI/CD pipelines, automatically rebuilt when upstream dependencies are updated. Images are published to [GitHub Container Registry](https://github.com/orgs/ToymanInteractive/packages).

## Images

| Image                    | Description                                                                                                                             |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| toygine2.gba.toolchain   | [devkitARM](https://devkitpro.org/wiki/Getting_Started) toolchain for building ToyGine2 targeting the Nintendo Game Boy Advance         |
| toygine2.md.toolchain    | [ClownMDSDK](https://github.com/Clownacy/clownmdsdk) toolchain for building ToyGine2 targeting the Sega Mega Drive/Genesis (`m68k-elf`) |
| toygine2.n64.toolchain   | [Libdragon](https://github.com/n64brew/libdragon) toolchain for building ToyGine2 targeting the Nintendo 64 (`mips64-elf`)              |
| toygine2.gcc.toolchain   | [GCC](https://gcc.gnu.org/) built from the latest release for building and testing ToyGine2 on Linux                                    |
| toygine2.clang.toolchain | [Clang](https://clang.llvm.org/) with libc++ from the latest LLVM release for building and testing ToyGine2 on Linux                    |
| toygine2.docs.toolchain  | [Doxygen](https://www.doxygen.nl/) (built from source) and Graphviz on the GCC image for checking ToyGine2's documentation              |

Every build on `main` publishes `latest`, the UTC build date (`20261002`) and the compiler version: `clang-<version>` in the Clang image, `doxygen-<version>` in the docs image, `gcc-<version>` elsewhere (`gcc-16.2.0` for GCC, `gcc-16.1.0` for devkitARM). The compiler tag follows later builds with the same compiler, so a workflow pinned to it keeps its compiler and still gets updates to the rest of the image.

To pin the whole image, use its digest (`@sha256:...`). Nightly cleanup keeps `latest`, every compiler tag and the 10 newest dated builds, so a dated tag lasts about 10 rebuilds.

```yaml
build:
  runs-on: ubuntu-latest
  container: ghcr.io/toymaninteractive/toygine2.gcc.toolchain:gcc-16.2.0
```

Every image has `python3` for the helper scripts toygine2 CI runs inside the container, such as `tools/builder/bmf_from_csv.py`. The devkitPro base images already include it, and the Debian-based images install it.

Every image also has the [GitHub CLI](https://cli.github.com/) (`gh`) in `/usr/local/bin`. Debian packages only 2.23 (bookworm, the devkitPro base) and 2.46 (trixie), so the images download a pinned upstream release and verify its sha256. Because the download runs on the build platform, the relabel-only devkitPro images still build without emulation.

A weekly workflow bumps the pin in every Dockerfile in one pull request. Pass the token as `GH_TOKEN`, and grant the job the permission the command needs:

```yaml
release:
  runs-on: ubuntu-latest
  container: ghcr.io/toymaninteractive/toygine2.gba.toolchain:latest
  permissions:
    contents: write # gh release upload
  steps:
    - run: gh release upload "$GITHUB_REF_NAME" build/rom.gba
      env:
        GH_TOKEN: ${{ github.token }}
```

Every image also sets `safe.directory = *` in `/etc/gitconfig`. A mounted checkout belongs to the host user, so without it git stops with `detected dubious ownership` whenever it runs as another uid, such as root in a container started without `--user`.

### GBA (Nintendo Game Boy Advance)

`Dockerfile.gba` extends the upstream [devkitARM](https://devkitpro.org/wiki/Getting_Started) image for building ToyGine2 targeting the Nintendo Game Boy Advance.

The toolchain is installed into `/opt/devkitpro/devkitARM`, and `DEVKITPRO` and `DEVKITARM` are set.

Run (build a Makefile project mounted from the host):

```sh
docker run --rm -v "$PWD":/workspace -w /workspace \
    ghcr.io/toymaninteractive/toygine2.gba.toolchain:latest \
    make -C path/to/project
```

The image also includes a headless [mGBA](https://mgba.io/) build for running ROMs in CI. `mgba-headless` is installed in `/usr/local/bin`, which is already on `PATH`.

The [emibios](https://github.com/coolbho3k/emibios) GBA BIOS replacement is installed as `/usr/local/share/emibios/gba_bios.bin`. Unlike the retail BIOS, it can be redistributed (LGPL-3.0-or-later). Pass it with `-b`. mGBA logs `BIOS checksum incorrect` because it compares against the retail BIOS; emulation still runs normally:

```sh
docker run --rm -v "$PWD":/workspace -w /workspace \
    ghcr.io/toymaninteractive/toygine2.gba.toolchain:latest \
    mgba-headless -b /usr/local/share/emibios/gba_bios.bin build/rom.gba
```

### Genesis (Sega Mega Drive/Genesis)

`Dockerfile.md` builds the [ClownMDSDK](https://github.com/Clownacy/clownmdsdk) toolchain for building ToyGine2 targeting the Sega Mega Drive/Genesis (`m68k-elf`).

The toolchain is installed into `/opt/clownmdsdk`.

`Dockerfile.md` patches `toolchain.cmake` in ClownMDSDK v4.0.0 (`e249280afb851dc2b568a85c68451cceccfde19e`) before the smoke test. CMake rejects the compile and link options that its `add_executable()` wrapper adds to `IMPORTED` targets, so `find_package(Git)` broke configure when `FindGit` created `Git::Git`. The patch makes the wrapper return early for imported targets; regular executables still get every v4 flag. It lives in [`patches/clownmdsdk-toolchain-imported.patch`](patches/clownmdsdk-toolchain-imported.patch) and is also embedded in `Dockerfile.md`, since the build context is empty.

Run (build a Makefile project mounted from the host):

```sh
docker run --rm -v "$PWD":/workspace -w /workspace \
    ghcr.io/toymaninteractive/toygine2.md.toolchain:latest \
    make -C path/to/project
```

The image also includes the [BlastEm](https://www.retrodev.com/blastem/) emulator for running ROMs headless in CI. It is installed in `/opt/blastem` and added to `PATH`. `-b <frames>` runs that many frames without a window and exits with status 0. Messages the ROM writes to the Gens KMod debug register are printed to stdout as `KDEBUG MESSAGE: ...`. Pass `-t` whenever stdout is not a terminal, otherwise BlastEm tries to open a terminal emulator for its debugger and hangs:

```sh
docker run --rm -v "$PWD":/workspace -w /workspace \
    ghcr.io/toymaninteractive/toygine2.md.toolchain:latest \
    blastem -t -b 600 build/rom.bin
```

### Nintendo 64

`Dockerfile.n64` builds the [Libdragon](https://github.com/n64brew/libdragon) toolchain for building ToyGine2 targeting the Nintendo 64 (`mips64-elf`). The image contains binutils, GCC, newlib, the libdragon library built from the `preview` branch, and its host tools (`n64tool`, `mksprite`, `audioconv64` and others).

Everything is installed into `/opt/libdragon`. The image sets `N64_INST` to this path, and libdragon's `n64.mk` uses that variable to find the toolchain.

The toolchain script and the library are pinned to separate commits. The script changes far less often than the library, and a shared pin would rebuild GCC on every library bump.

Run (build a Makefile project mounted from the host):

```sh
docker run --rm -v "$PWD":/workspace -w /workspace \
    ghcr.io/toymaninteractive/toygine2.n64.toolchain:latest \
    make -C path/to/project
```

The image ships no emulator yet, so ROMs are built in CI but not run.

### GCC (Linux host)

`Dockerfile.gcc` builds the latest [GCC](https://gcc.gnu.org/) release (C and C++ only) from source for building and testing ToyGine2 on Linux. Debian's own GCC is older, and Ubuntu 26.04 ships only a pre-release GCC 16 snapshot.

The compiler is installed into `/usr/local`, so `gcc`, `g++`, `c++` and a `cc` symlink are on `PATH`, and CMake and make find them without `CC` or `CXX`. Its `libstdc++` is registered with the dynamic loader, so test binaries run against it rather than Debian's older copy. The image also contains binutils, CMake, Ninja, make, git, GnuPG (`gpg`, `gpg-agent`, `dirmngr`), Python 3 and lcov.

The version and the tarball's sha256 are pinned in the Dockerfile. A weekly workflow checks for a new GCC release, verifies its GNU signature and opens a pull request with the new pin.

lcov comes from its upstream release, because Debian's package depends on a compiler and would add GCC 14 to the image. Its version and checksum are pinned in `Dockerfile.gcc` and `Dockerfile.clang` and bumped by hand.

Run (configure, build and test a CMake project mounted from the host):

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/workspace -w /workspace \
    ghcr.io/toymaninteractive/toygine2.gcc.toolchain:latest \
    sh -c 'cmake --preset linux-release && cmake --build --preset linux-release && ctest --preset linux-release'
```

### Clang (Linux host)

`Dockerfile.clang` packages the latest [LLVM](https://llvm.org/) release for building and testing ToyGine2 on Linux with libc++. clang, clang-tidy, clang-format, libc++, libc++abi, libunwind and compiler-rt come from the official release archive. lld is rebuilt from the same release's sources, because the archive's lld needs ICU 70 from Ubuntu 22.04 and Debian ships ICU 76. The image has no GCC compiler.

Everything is installed into `/usr/local`. Config files next to the compiler (`clang.cfg`, `clang++.cfg`) make libc++, lld, compiler-rt and libunwind the defaults, so `clang++ main.cpp` and a plain CMake configure need no extra flags. `cc` and `c++` point to `clang` and `clang++` and use the same defaults. The image has no libstdc++ headers, so `-stdlib=libstdc++` does not work here; use the GCC image for that. CMake picks `llvm-ar` and `llvm-ranlib` for Clang by itself.

lcov is installed as in the GCC image. `gcov` is a symlink to `llvm-cov`, which runs in gcov mode under that name, so lcov and CMake scripts find it without `--gcov-tool`. lcov 2.x rejects some of Clang's coverage data (`unexpected line number '0'` for static initializers); capture with `--ignore-errors format,inconsistent`.

clang-tidy loads `clang++.cfg`, and so libc++, only when the compile command gives the compiler's absolute path. CMake's `compile_commands.json` does, so `clang-tidy -p build` needs nothing extra. Without a compilation database, pass the config after `--`: `clang-tidy main.cpp -- --driver-mode=g++ --config=/usr/local/bin/clang++.cfg -std=c++23`.

The version and the checksums of the release archives and the source tarball are pinned in the Dockerfile. A weekly workflow takes them from the latest LLVM release and opens a pull request with the new pin.

Run (configure, build and test a CMake project mounted from the host):

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/workspace -w /workspace \
    ghcr.io/toymaninteractive/toygine2.clang.toolchain:latest \
    sh -c 'cmake --preset linux-release && cmake --build --preset linux-release && ctest --preset linux-release'
```

### Docs (Doxygen)

`Dockerfile.docs` adds [Doxygen](https://www.doxygen.nl/) and [Graphviz](https://graphviz.org/) to the GCC image for toygine2's documentation check. toygine2's `docs` target requires Doxygen 1.18.0, but Debian trixie packages 1.9.8 and the upstream prebuilt binary is x86-64 only. The image therefore builds Doxygen for both platforms from the release's source tarball, using the GCC image's compiler. Graphviz comes from Debian; `dot` draws the class, include and call graphs.

Doxygen is built without libclang, so `CLANG_ASSISTED_PARSING` is unavailable. A Doxyfile that still sets the `CLANG_*` tags gets one warning per tag on stderr, and the run still succeeds.

The image is built on the GCC image's `gcc-16.2.0` tag, so it also has CMake, Ninja, GCC and the rest of that image. Every GCC image build on `main` triggers a rebuild. The Doxygen version and the source tarball's sha256 are pinned in the Dockerfile. A weekly workflow takes them from the latest Doxygen release and opens a pull request with the new pin.

Run (generate the documentation of a CMake project mounted from the host):

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/workspace -w /workspace \
    ghcr.io/toymaninteractive/toygine2.docs.toolchain:latest \
    sh -c 'cmake --preset linux-debug -DTOYGINE_BUILD_DOCS=ON && cmake --build --preset linux-debug --target docs'
```
