# Maintainer: Dmitry Schedrin <dmx@rambler-co.ru>
#
# Alligator for Arch Linux. The binary, the unit and the config files are named
# alligator; the package is named alligatormon, the name upstream already uses
# for its RPM/DEB/pkg releases. ("alligator-git" on AUR is an unrelated Kirigami
# RSS reader that also declares a conflict on alligator.)
#
# Sources are Conan packages, not system libraries: src/CMakeLists.txt resolves
# jansson, pcre, xxHash, libuv and libuuid through find_package() with CMake
# config files that the distro does not ship. Conan builds them from source on
# first use into ${CONAN_HOME:-$HOME/.conan2}; a clean chroot has no cache and
# therefore takes considerably longer.
#
# See misc/arch/PKGBUILD in the upstream repository for a build straight from a
# local checkout (working tree included).

_pkgname=alligator
pkgname=alligatormon
pkgver=3.1.0
pkgrel=1
pkgdesc="Aggregator for system and software metrics"
arch=(aarch64 x86_64)
url="https://github.com/alligatormon/alligator"
license=(Apache-2.0)
depends=(glibc libgcc systemd-libs)
makedepends=(
	autoconf
	automake
	bash
	bison
	clang
	cmake
	conan
	flex
	git
	go
	libtool
	libvirt
	make
	patch
	pkgconf
	python3
)
optdepends=(
	'smartmontools: system smart; collector'
	'ipmitool: system ipmi; collector'
	'nfs-utils: system nfs; collector'
)
provides=("${_pkgname}=${pkgver}")
conflicts=("${_pkgname}")
backup=(
	etc/alligator.conf
	etc/default/alligator
)
install=$_pkgname.install
options=(!buildflags)
source=(
	"git+https://github.com/alligatormon/alligator.git#tag=${pkgver}"
	alligator-varlib.patch
	alligator.conf
	alligator.default
	alligator-meson-native.ini
	alligator.install
)
sha256sums=('SKIP'
            '4ea994be0ce8e2bd0ca3bcbb73018ac441afab1f8ab2e4cc05fdcfdb664acbcb'
            '28f0021b7133925a7a202fc8f4fab2fea6ac79ed8d4dfe59a41e72484285adf3'
            'f54fdb59c4fb9f6fdc130a7c153abb5cf6dd8745709b2d48bb0e1c33a0a18dd5'
            '9f1bd4475e2a0b3e54c816d035708446275383c38d706090ef66e99ce8474f9a'
            '94e885263aa0619a3899c4ad4198c52a28c5bb6b22d9a9e0e9a21e3ddd2626b6')

prepare() {
	cd $_pkgname
	git submodule update --init --recursive

	# src/CMakeLists.txt stages puppeteer-alligator.js and the Go parseJks
	# module by writing straight into /var/lib/alligator, which an unprivileged
	# build user cannot do. The patch turns that path into the ALLIGATOR_VARLIB
	# cache variable (default unchanged) so build() can redirect it. Drop the
	# patch once the variable is upstream.
	#
	# makepkg keeps $srcdir between runs, so an already-patched tree must not
	# make this fail.
	local p="$srcdir/alligator-varlib.patch"
	if patch -p1 -f --dry-run -i "$p" >/dev/null 2>&1; then
		patch -p1 -i "$p"
	elif ! patch -p1 -R -f --dry-run -i "$p" >/dev/null 2>&1; then
		error "alligator-varlib.patch applies neither forward nor backward to src/CMakeLists.txt"
		return 1
	fi
}

build() {
	if ! command -v conan >/dev/null; then
		error "conan is required and is not in the official repos: install the AUR conan package"
		return 1
	fi

	export CONAN_HOME="${CONAN_HOME:-$HOME/.conan2}"
	if [[ ! -f $CONAN_HOME/profiles/default ]]; then
		conan profile detect
	fi

	cd $_pkgname/src

	conan install . --build=missing \
		-s build_type=Release \
		-o '&:bpf=False' \
		-o 'jemalloc/*:enable_cxx=False' \
		-c "tools.meson.mesontoolchain:extra_machine_files=['$srcdir/alligator-meson-native.ini']"

	# libfyaml, libatasmart and picohttpparser are built by their own
	# autotools/cc steps, not by Conan packages.
	conan build external/

	cmake -S . -B build \
		-DCMAKE_BUILD_TYPE=Release \
		-DCMAKE_TOOLCHAIN_FILE="$PWD/build/Release/generators/conan_toolchain.cmake" \
		-DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
		-DCMAKE_C_COMPILER=clang \
		-DCMAKE_CXX_COMPILER=clang++ \
		-DALLIGATOR_VARLIB="$srcdir/var-lib-alligator"
	cmake --build build --parallel
}

check() {
	cd $_pkgname/src
	./build/${_pkgname}_tests .
}

package() {
	cd $_pkgname/src
	DESTDIR="$pkgdir" cmake --install build

	# install(FILES build/alligator PERMISSIONS OWNER_*) lands at 0700.
	chmod 0755 "$pkgdir/usr/bin/$_pkgname"

	install -D -m 0644 "$srcdir/alligator.conf" "$pkgdir/etc/alligator.conf"
	install -D -m 0644 "$srcdir/alligator.default" "$pkgdir/etc/default/alligator"
	install -D -m 0644 ../LICENSE "$pkgdir/usr/share/licenses/$_pkgname/LICENSE"

	# The upstream unit reads /etc/sysconfig/alligator; Arch ships /etc/default.
	sed -i '\#^\[Service\]#a EnvironmentFile=-/etc/default/alligator' \
		"$pkgdir/usr/lib/systemd/system/${_pkgname}.service"
}
