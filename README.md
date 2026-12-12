# alligatormon — Arch Linux PKGBUILD

Arch packaging for [Alligator](https://github.com/alligatormon/alligator), an
aggregator for system and software metrics.

The package is named `alligatormon`, the name upstream already uses for its
RPM/DEB/pkg releases; the installed program, unit and config are named
`alligator`. (`alligator-git` on AUR is an unrelated Kirigami RSS reader that
also installs `/usr/bin/alligator`, so this package `provides`/`conflicts` with
`alligator`.)

## Install

```sh
git clone https://github.com/centrino1500/alligatormon-aur.git
cd alligatormon-aur
makepkg -si
sudo systemctl enable --now alligator.service
curl -s localhost:1111/metrics | head
```

`conan` is a make-dependency and is not in the official repos — use the
[`conan`](https://aur.archlinux.org/packages/conan) AUR package (an AUR helper
resolves it automatically). `check()` runs the upstream unit suite (43985
assertions at 3.1.0) before packaging.

## What it installs

| Path | Purpose |
| --- | --- |
| `/usr/bin/alligator` | the daemon |
| `/usr/lib/systemd/system/alligator.service` | unit; reads `EnvironmentFile` from `/etc/default/alligator` and `/etc/sysconfig/alligator` |
| `/etc/alligator.conf` | system + disk + network collectors, scrape endpoint `:1111`, persistence (config file, kept on upgrade) |
| `/etc/default/alligator` | `OPTS` and `ALLIGATOR__*` overrides (kept on upgrade) |
| `/etc/grok-patterns/patterns.conf` | grok patterns |
| `/var/lib/alligator` | `puppeteer-alligator.js`, `parseJks.so`, persistence dump |

## Build notes

- Dependencies come from **Conan**, not from system libraries:
  `src/CMakeLists.txt` resolves jansson, pcre, xxHash, libuv and libuuid through
  `find_package()` with CMake config files that the distro does not ship. The
  first build compiles the whole graph into `${CONAN_HOME:-$HOME/.conan2}`; a
  clean chroot has no cache and therefore takes considerably longer.
- `alligator-varlib.patch` adds the `ALLIGATOR_VARLIB` cache variable
  (default unchanged) so the build stages `puppeteer-alligator.js` and
  `parseJks.so` in the build directory instead of writing into the host
  `/var`.
- `-o jemalloc/*:enable_cxx=False`: jemalloc 5.3.0 calls `std::__throw_bad_alloc`,
  removed from libstdc++ 16.
- `alligator-meson-native.ini` passes `gssapi=disabled` to libpq's Meson build:
  the recipe autodetects host Kerberos and compiles `fe-secure-gssapi.c` in, but
  does not list `gssapi_krb5` in `cpp_info`, so the static libpq does not link on
  a system that ships krb5 development files.
- eBPF collectors stay off (`-o '&:bpf=False'`): they need a static `libbpf.a`,
  `bpftool` and `/sys/kernel/btf/vmlinux`, and Arch packages libbpf shared only.

## Tracking a new release

Edit `pkgver` in `PKGBUILD`, then refresh the metadata and rebuild:

```sh
makepkg --printsrcinfo > .SRCINFO
makepkg -si
```

## AUR

AUR account creation and new-package creation are currently frozen (see the
[Arch news on the active AUR malicious packages incident](https://archlinux.org/news/active-aur-malicious-packages-incident/)),
so this tree lives here until that is lifted. It is submission-ready
(`PKGBUILD` + `.SRCINFO`):

```sh
git clone ssh://aur@aur.archlinux.org/alligatormon.git
cp PKGBUILD .SRCINFO alligator* alligatormon/
cd alligatormon && git add -A && git commit -m "3.1.0-1" && git push origin master
```

Until then, submissions can also be sent to `aur-requests@lists.archlinux.org`.
