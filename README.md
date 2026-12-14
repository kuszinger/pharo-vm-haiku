# Pharo VM – Haiku OS R1/beta6 Portolás & Tapasztalatok

Ez a dokumentum összefoglalja a **Pharo VM (Pharo 12, 64-bit)** Haiku OS-re történő sikeres portolásának lépéseit, architektúráját, a felmerült hibákat, azok javításait és a HaikuPorts csomagkészítés állapotát.

---

## 1. Architektúra & Környezet

* **Hoszt gép (Linux / Workstation):**
  * Helyi munkakönyvtár: `/home/kuszi/dev/sthaiku/` és `/home/kuszi/dev/pharo-vm-haiku/`
  * Feladat: VMMaker forrásgenerálás (Pharo 12 C kódok legenerálása Linux alatt, mivel a generátor headless Pharo VM-et igényel).
* **Target gép (Haiku OS R1/beta6 x86_64 VM):**
  * Libvirt / KVM VM név: `haiku-x64` (indítás: `virsh -c qemu:///system start haiku-x64`)
  * IP cím: `192.168.122.99` (SSH: `ssh user@192.168.122.99`, passwordless kulcsos elérés)
  * Munkakönyvtár a Haiku-n: `/boot/home/smalltalk/pharo-vm/`
  * Teszt image: `/boot/home/smalltalk/test-image/Pharo.image`
  * Csomagkészítés: `/boot/home/smalltalk/haikuports/` és `/boot/home/haikuports-tree/dev-lang/pharo_vm/`

---

## 2. A Forráskód-generálás és Build Folyamat (Pipeline)

### 2.1. C Források generálása (Linux alatt)
A Pharo VM C forráskódjának jelentős részét (interpreter, JIT, primitívek, beépített és külső pluginok C kódjai) a Smalltalk VMMaker generálja.
Haiku-n a kiinduláskor nem állt rendelkezésre működő VM az image futtatásához, ezért a generálás Linuxon történt:
```bash
# Repo clone (pharo-12 branch, commit: 0b4d5a5d8e817d5998b6944ed59fead8061ca383)
git clone https://github.com/pharo-project/pharo-vm.git
git checkout pharo-12

# CMake konfiguráció forrásgenerálással
cmake -B build -G Ninja -DGENERATE_SOURCES=ON
ninja -C build generate-sources
```
Az elkészült források a `generated/64/` mappába kerültek, és ebből készült az archívum:
`pharo-vm-generated-64-0b4d5a5.tar.gz`.

### 2.2. Haiku-ra átvitel és CMake konfiguráció
A Haiku VM-en a fordítás már natívan futott:
```bash
cmake -B build -G Ninja \
  -DGENERATE_SOURCES=OFF \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DPHARO_VM_BUILD_SLICER=OFF \
  -DBUILD_TESTING=OFF
ninja -C build -j4
```

---

## 3. Megoldott Problémák és Portolási Tapasztalatok

### 3.1. Rendszerspecifikus CMake: `cmake/Haiku.cmake`
* Haiku alatt nincs külön `libdl` (`-ldl`), a dinamikus betöltő (`dlopen`, `dlsym`) a standard `libroot`-ban található.
* Nincs szükség `-lrt` és `-lpthread` könyvtárakra sem (szintén `libroot`).
* A platform neve `Haiku`, így a build rendszer automatikusan a `cmake/Haiku.cmake` fájlt olvassa be.

### 3.2. Külső Pluginok és Könyvtárak Betöltése (`ioLoadModule`)
* **Tünet:** A VM lefordult, de a headless indításkor hibát jelzett:
  `Failed to load module: LargeIntegers`, `FilePlugin`, stb., és az image elhasalt az indulási deferred action-öknél.
* **Ok:** A Haiku dinamikus betöltője (`runtime_loader`) és a Pharo `ioLoadModule` (`src/externalPrimitives.c`) nem találta meg automatikusan a bináris melletti könyvtárban lévő `.so` fájlokat, illetve az RPATH hiányos volt.
* **Megoldás:**
  - CMake szinten beállításra került a megfelelő `$ORIGIN` és relatív `RPATH` a VM bináris és a pluginok számára.
  - Mind a 19 beépített `.so` modul (`libLargeIntegers.so`, `libFilePlugin.so`, `libSocketPlugin.so`, `libSqueakSSL.so`, stb.) sikeresen betöltődik.

### 3.3. Aszinkron I/O és Socket hálózat (`aio.c`)
* **Tünet:** `Network-Tests` futtatásakor a `SocketStreamTest>>#testNextIntoClose` teszt végtelen várakozásba (hang) fagyott, valamint `ioctl(FIOASYNC)` hibák keletkeztek.
* **Ok:** Haiku-n nincs hagyományos Linux `epoll`, és a BSD-féle kqueue sem úgy működik. Az aszinkron I/O POSIX `select()` alapú emulációt használ (`src/unix/aio.c`). Haiku-n a `FIOASYNC` ioctl nem támogatott minden leíróra.
* **Megoldás:**
  - `src/unix/aio.c`-ben `__HAIKU__` esetén `fcntl(fd, F_SETFL, O_NONBLOCK)` hívásra tértünk át az `ioctl(..., FIOASYNC)` helyett.
  - Ezzel a hálózati tesztek 103 tesztjéből **100 azonnal lefut zölden (~14.5 mp alatt)**. A fennmaradó 3 teszt a Haiku sajátos loopback viselkedése miatt nem ad azonnal hibát a lezárt socketre, de a rendszer működőképes.

### 3.4. GUI és Ablakkezelés (SDL2 + Cairo + app_server)
* **Tünet:** A terminálból indított grafikus felület nem nyitott ablakot a Haiku Asztalon.
* **Ok:** A headless móddal ellentétben a GUI-hoz szükséges az `SDL2DisplayPlugin`, a Haiku natív SDL2 videodriver (`SDL_VIDEODRIVER=haiku`), valamint a Cairo és Freetype támogatás. SSH-ból indítva a session környezeti változói nem érték el a grafikus `app_server`-t.
* **Megoldás:**
  - Bekötésre került az SDL2 és az `SDL2DisplayPlugin`.
  - A Haiku `app_server` támogatja az SDL2 natív ablakozást (OpenGL `llvmpipe` szoftveres rasterizerrel).
  - A `hey` segédprogrammal igazoltuk:
    - `Title of Window 0: "/boot/home/smalltalk/test-image/Pharo.image"`
    - `Frame of Window 0: BRect(352.0, 192.0, 1327.0, 856.0)`
    - `Hidden of Window 0: FALSE`
  - Készült egy közvetlen indító script: `/boot/home/smalltalk/run-pharo-gui.sh`.

---

## 4. HaikuPorts Csomagkészítés (`pharo_vm-12.0.recipe`)

Elkészült a hivatalos Haiku csomagolási struktúra:
* **Helye a Haiku-n:**
  * Recipe: `/boot/home/smalltalk/haikuports/pharo_vm-12.0.recipe`
  * Patchset: `/boot/home/smalltalk/haikuports/patches/pharo_vm-12.0.patchset`
  * C forrás tarball: `/boot/home/smalltalk/haikuports/pharo-vm-generated-64-0b4d5a5.tar.gz`
* **HaikuPorter fa:** `/boot/home/haikuports-tree/dev-lang/pharo_vm/`
* **Eredmény:**
  - A `haikuporter -y --no-source-packages pharo_vm-12.0` lefordul és létrehozza:
    `/boot/home/haikuports-tree/packages/pharo_vm-12.0-1-x86_64.hpkg` (2.4 MB)
  - A `pkgman install` telepíti a rendszerbe (`/boot/system/bin/pharo`).
  - `INSTALL()` javítás: a recipe-ben szimbolikus linket kap a `libPharoVMCore.so` a standard `$libDir`-be (`/boot/system/lib/`), így a rendszerből bárhonnan futtatott `pharo --version` hibátlanul fut.

---

## 5. VM és Rendszer Parancsok Gyorsreferenciája

### Haiku VM indítása (Linux terminálból):
```bash
virsh -c qemu:///system start haiku-x64
ssh user@192.168.122.99
```

### Gyors tesztek Haiku-n:
```bash
# Verzió ellenőrzése
pharo --version

# Headless kiértékelés
/boot/home/smalltalk/pharo-vm/build/build/vm/pharo --headless /boot/home/smalltalk/test-image/Pharo.image eval "10 factorial"

# GUI futtatása (Haiku Terminalból vagy asztalról)
/boot/home/smalltalk/run-pharo-gui.sh
```
