# Maintainer: Shadichy <shadichy@example.invalid>

pkgname=crubit
_commit='3a2d32dcd9f05dab87dec32d051d07761e508b7d'
pkgver=0.0.1.20261120.3a2d32dc
pkgrel=1
pkgdesc='Google Crubit C++/Rust bidirectional FFI bindings generator (cc_bindings_from_rs and rs_bindings_from_cc)'
arch=('x86_64')
url='https://github.com/google/crubit'
license=('Apache-2.0 WITH LLVM-exception')
depends=(
    'glibc'
    'gcc-libs'
    'clang-libs'
    'llvm-libs'
    'zlib'
    'rust'
)
makedepends=(
    'git'
    'rust'
    'clang'
    'llvm'
    'lld'
)
optdepends=(
    'abseil-cpp: Abseil headers used by optional Crubit C++ support headers'
)
options=('!lto')
source=(
    "crubit::git+https://github.com/google/crubit.git#commit=${_commit}"
    '0001-support-shared-system-clang-llvm.patch'
    '0002-llvm23-compat.patch'
)
sha256sums=(
    'SKIP'
    '6ec429050999da7f3cd1f1c0edafd7d86188e8afa288505e69042b29011ed83a'
    'ac22a72374736493a0edd64efb0b062fc6c4914a7534617c155864bf4b001e14'
)

_rustc_run() {
    if command -v rustup >/dev/null 2>&1; then
        rustup run nightly rustc "$@"
    else
        rustc "$@"
    fi
}

_cargo_run() {
    if command -v rustup >/dev/null 2>&1; then
        rustup run nightly cargo "$@"
    else
        cargo "$@"
    fi
}

prepare() {
    cd "${srcdir}/crubit"
    patch -Np1 -i "${srcdir}/0001-support-shared-system-clang-llvm.patch"
    patch -Np1 -i "${srcdir}/0002-llvm23-compat.patch"

    export CARGO_TARGET_DIR="${srcdir}/target"
    local host_triple
    host_triple="$(_rustc_run -vV | sed -n 's/^host: //p')"
    _cargo_run fetch --locked --target "${host_triple}"
}

build() {
    cd "${srcdir}/crubit"
    export LC_ALL=C.UTF-8
    export LANG=C.UTF-8
    export CARGO_TARGET_DIR="${srcdir}/target"

    # Explicitly target Arch Linux's /usr Clang/LLVM toolchain and libraries
    # so rs_bindings_from_cc matches /usr/lib/libclang-cpp.so & libLLVM.so
    # even when a newer standalone clang (e.g. /usr/local/bin/clang) is in PATH.
    export CC=/usr/bin/clang
    export CXX=/usr/bin/clang++
    export AR=/usr/bin/llvm-ar
    export CLANG_INCLUDE_PATH="$(/usr/bin/llvm-config --includedir)"
    export CLANG_LIB_SHARED_PATH="$(/usr/bin/llvm-config --libdir)"
    export CLANG_SHARED_LIBS='clang-cpp,LLVM'

    if [[ "$(/usr/bin/llvm-config --has-rtti)" == 'YES' ]]; then
        export CRUBIT_ENABLE_RTTI=1
    fi

    local llvm_major llvm_dev_date
    llvm_major="$(/usr/bin/llvm-config --version | cut -d. -f1)"
    llvm_dev_date="$(awk -v m="${llvm_major}" '
        $1 == "set(_crubit_llvm_branch_date_" m {
            gsub(/\)/, "", $2)
            print $2
        }
    ' cmake/rs_bindings_from_cc/hashes.cmake)"
    : "${llvm_dev_date:=20260714}"

    export CFLAGS="-O2 -pipe -ffile-prefix-map=${srcdir}=/usr/src/debug/crubit"
    export CXXFLAGS="-O2 -pipe -fno-exceptions -ffile-prefix-map=${srcdir}=/usr/src/debug/crubit -DCRUBIT_LLVM_DEV_DATE=${llvm_dev_date}"

    local rust_sysroot sep
    rust_sysroot="$(_rustc_run --print sysroot)"
    sep=$'\x1f'
    unset RUSTFLAGS
    export CARGO_ENCODED_RUSTFLAGS="-Clinker=/usr/bin/clang${sep}-Clink-arg=-fuse-ld=lld${sep}-Clink-arg=-Wl,-z,origin${sep}-Clink-arg=-Wl,-rpath,\$ORIGIN/../lib${sep}-Clink-arg=-Wl,-rpath,${rust_sysroot}/lib${sep}--remap-path-prefix=${srcdir}=/usr/src/debug/crubit"

    _cargo_run build --frozen --release \
        -p cc_bindings_from_rs --bin cc_bindings_from_rs \
        -p rs_bindings_from_cc --bin rs_bindings_from_cc
}

check() {
    cd "${srcdir}/crubit"
    export CARGO_TARGET_DIR="${srcdir}/target"

    _cargo_run test --frozen -p crubit_build

    env -u LD_LIBRARY_PATH "${srcdir}/target/release/cc_bindings_from_rs" --help >/dev/null
    env -u LD_LIBRARY_PATH "${srcdir}/target/release/rs_bindings_from_cc" --version >/dev/null
}

package() {
    # Deterministic, explicit installation only: no conditional or fallback install logic.
    install -Dm755 "${srcdir}/target/release/cc_bindings_from_rs" \
        "${pkgdir}/opt/crubit/bin/cc_bindings_from_rs"
    install -Dm755 "${srcdir}/target/release/rs_bindings_from_cc" \
        "${pkgdir}/opt/crubit/bin/rs_bindings_from_cc"

    install -dm755 "${pkgdir}/usr/bin"
    ln -s /opt/crubit/bin/cc_bindings_from_rs "${pkgdir}/usr/bin/cc_bindings_from_rs"
    ln -s /opt/crubit/bin/rs_bindings_from_cc "${pkgdir}/usr/bin/rs_bindings_from_cc"

    install -Dm644 "${srcdir}/crubit/BUILD.gn" \
        "${pkgdir}/opt/crubit/lib/third_party/crubit/BUILD.gn"
    install -Dm644 "${srcdir}/crubit/crubit.gni" \
        "${pkgdir}/opt/crubit/lib/third_party/crubit/crubit.gni"
    install -Dm644 "${srcdir}/crubit/LICENSE" \
        "${pkgdir}/opt/crubit/lib/third_party/crubit/LICENSE"
    install -Dm644 "${srcdir}/crubit/LICENSE" \
        "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

    local relpath
    for relpath in \
        support/BUILD.gn \
        support/annotations.h \
        support/annotations_internal.h \
        support/cpp_std.rs \
        support/ffi_11/BUILD.gn \
        support/internal/BUILD.gn \
        support/rs/BUILD.gn \
        support/rs_std/BUILD.gn \
        support/rs_std/internal/BUILD.gn
    do
        install -Dm644 "${srcdir}/crubit/${relpath}" \
            "${pkgdir}/opt/crubit/lib/third_party/crubit/${relpath}"
    done

    while IFS= read -r -d '' relpath; do
        install -Dm644 "${srcdir}/crubit/${relpath}" \
            "${pkgdir}/opt/crubit/lib/third_party/crubit/${relpath}"
    done < <(cd "${srcdir}/crubit" && find support -type f -print0 | LC_ALL=C sort -z)
}
