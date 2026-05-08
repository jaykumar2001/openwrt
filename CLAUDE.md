# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
# Initial setup (required once, or after adding feeds)
./scripts/feeds update -a
./scripts/feeds install -a

# Configure target, board, toolchain, and packages
make menuconfig

# Full firmware build
make

# Build a single package
make package/<category>/<name>/compile
make package/<category>/<name>/{clean,compile,install}

# Check build prerequisites
make prereq

# Clean build artifacts (keeps toolchain)
make clean

# Deep clean (removes toolchain too, forces rebuild)
make dirclean

# Show .config changes relative to defaults
./scripts/diffconfig.sh

# Feed management
./scripts/feeds list
./scripts/feeds search <name>
```

**Parallel builds**: `make -j$(nproc)` significantly speeds up full builds.

**Output**: Built firmware images land in `bin/targets/<arch>/<subtarget>/`.

## Architecture

### Build Dependency Chain

```
tools → toolchain (binutils + gcc + libc) → kernel → packages → firmware image
```

The top-level `Makefile` orchestrates this. `make world` is the standard full-build target.

### Key Directories

- `package/` — All package recipes (core + `feeds/` symlinks from installed feeds)
- `target/linux/` — Per-architecture kernel configs and patches (48 architectures)
- `toolchain/` — GCC, binutils, musl/glibc, kernel-headers recipes
- `include/` — Build system modules (`package.mk`, `kernel.mk`, `image.mk`, etc.)
- `scripts/` — Feed manager, download helper, diffconfig, checkpatch
- `bin/` — Build output (firmware images, package `.ipk` files)
- `staging_dir/` — Intermediate install prefix (headers, libs for cross-compilation)
- `build_dir/` — Extracted and patched source trees

### Feeds

Feeds are external Git repositories of packages. Defined in `feeds.conf.default` (or `feeds.conf` if overriding). `./scripts/feeds install` creates symlinks under `package/feeds/`. The standard feeds are: `packages`, `luci`, `routing`, `telephony`.

## Package Makefile Conventions

Every package lives in its own directory with a `Makefile` following this structure:

```makefile
include $(TOPDIR)/rules.mk

PKG_NAME:=example
PKG_VERSION:=1.2.3
PKG_RELEASE:=1
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://example.com/releases/
PKG_HASH:=<sha256>          # Mandatory: verified on download
PKG_LICENSE:=GPL-2.0-only
PKG_FIXUP:=autoreconf       # Use for autotools packages
PKG_INSTALL:=1              # Run upstream 'make install' into PKG_INSTALL_DIR
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/example
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Short description
  DEPENDS:=+libcap +EXAMPLE_WITH_FOO:libfoo
endef

define Package/example/config
  source "$(SOURCE)/Config.in"   # Optional: sub-options via Kconfig
endef

define Package/example/install
  $(INSTALL_DIR) $(1)/usr/bin
  $(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/example $(1)/usr/bin/
endef

$(eval $(call BuildPackage,example))
```

**Key variables**: `$(1)` in install rules is the package staging root. `$(PKG_INSTALL_DIR)` is where upstream `make install` placed files.

**Build system includes** (in `include/`):
- `package.mk` — Core build rules (download → extract → patch → configure → compile → install)
- `autotools.mk`, `cmake.mk`, `meson.mk` — Build system integration
- `kernel.mk` — Kernel module packages
- `image.mk` — Firmware image generation

### Patches

Patches live in `package/<name>/patches/` numbered sequentially (e.g., `100-fix-foo.patch`). They are applied with Quilt during the `Build/Prepare` phase. Patches must apply cleanly with `patch -p1`.

To refresh patches after modifying sources:
```bash
make package/<name>/prepare QUILT=1
cd build_dir/target-*/example-*/
quilt push -a   # apply all patches
# edit source, then:
quilt refresh   # update the current patch
```

### Config.in

`Config.in` files use Kconfig syntax and define package-level build options that appear in `make menuconfig`. They are sourced from the package's `define Package/.../config` block. Conditional `DEPENDS` in the Makefile reference these symbols (e.g., `+EXAMPLE_WITH_FOO:libfoo`).
