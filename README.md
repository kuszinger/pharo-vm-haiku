# Pharo VM for Haiku OS (Pharo 12, 64-bit)

This repository contains the porting patches, build recipe, and documentation for running the 64-bit **Pharo 12 Virtual Machine** on **Haiku OS** (R1/beta6 x86_64).

---

## 1. Overview

The Pharo VM has been ported to native Haiku with support for:
* **Headless and Interactive execution modes**
* **Native GUI via SDL2, Cairo, and Haiku `app_server`**
* **Asynchronous socket networking (`aio`)**
* **Standard Pharo 12 plugins** (dynamic `.so` libraries bundled and loaded via relative RPATH)
* **HaikuPorts package build recipe** (`pharo_vm-12.0.recipe`)

---

## 2. Porting Details & Changes

### 2.1. CMake Platform Support (`cmake/Haiku.cmake`)
* On Haiku, POSIX threads (`pthread`), dynamic loader (`dl`), and real-time extensions (`rt`) are integrated directly into `libroot.so`. No extra `-lpthread`, `-ldl`, or `-lrt` link flags are required.
* Networking primitives in `SocketPlugin` are linked against `libnetwork.so`.
* Executable and library targets use `$ORIGIN` RPATH to reliably locate external plugins.

### 2.2. Plugin Loading (`ioLoadModule`)
* Configured proper relative RPATHs so `ioLoadModule` in `src/externalPrimitives.c` dynamically finds and loads internal and external plugins (`libFilePlugin.so`, `libSocketPlugin.so`, `libLargeIntegers.so`, `libSqueakSSL.so`, etc.).

### 2.3. Asynchronous I/O and Sockets (`aio.c`)
* Haiku does not support Linux-specific `epoll` or traditional BSD `kqueue`, and `FIOASYNC` ioctl is not supported on all file descriptors.
* Implemented a standard POSIX `select()`-based event loop fallback for `__HAIKU__`.
* Replaced non-standard `O_ASYNC` with `fcntl(fd, F_SETFL, arg | O_NONBLOCK)` guarded by `#ifdef O_ASYNC` and `#ifdef SIGIO`.
* Sockets and network stream tests run reliably.

### 2.4. GUI and Display (`SDL2DisplayPlugin`)
* Interactive/GUI sessions leverage Haiku's native SDL2 driver (`SDL_VIDEODRIVER=haiku`), Cairo, and FreeType.
* Renders directly into native Haiku `app_server` windows via OpenGL (with automatic software fallback to `llvmpipe` when hardware acceleration is unavailable).

---

## 3. HaikuPorts Recipe

The port includes a ready-to-use HaikuPorts recipe in [`haikuports/`](file:///home/kuszi/dev/pharo-vm-haiku/haikuports/):
* `haikuports/pharo_vm-12.0.recipe`
* `haikuports/patches/pharo_vm-12.0.patchset`

The recipe uses:
* The official Pharo VM 12 git snapshot as main source.
* Pre-generated C sources archive hosted in this repository's [Releases](https://github.com/kuszinger/pharo-vm-haiku/releases/tag/v12.0-haiku-beta6) (necessary because generating VM C sources requires an already working headless Pharo VM via VMMaker).

### Building with `haikuporter`
In your HaikuPorts tree under `dev-lang/pharo_vm`:
```bash
haikuporter -y --no-source-packages pharo_vm-12.0
```
This produces `pharo_vm-12.0-1-x86_64.hpkg`, which can be installed with:
```bash
pkgman install pharo_vm-12.0-1-x86_64.hpkg
```

---

## 4. Usage & Running Pharo on Haiku

Once the package is installed, the `pharo` command is available in the system path (`/boot/system/bin/pharo`).

### Interactive GUI Mode
To open a Pharo image in a graphical window:
```bash
pharo /path/to/Pharo.image --interactive
```

### Headless Execution
To evaluate Smalltalk code without opening a GUI window:
```bash
pharo --headless /path/to/Pharo.image eval "10 factorial"
```

### Running Test Suites
To run Smalltalk test cases from the command line:
```bash
pharo --headless /path/to/Pharo.image test Network-Tests
```

---

## License

Pharo VM is released under the [MIT License](https://github.com/pharo-project/pharo-vm/blob/pharo-12/LICENSE).
Haiku port files and patches are provided under the same MIT license.
