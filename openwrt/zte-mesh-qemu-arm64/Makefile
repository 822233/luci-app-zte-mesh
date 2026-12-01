# SPDX-License-Identifier: GPL-2.0-or-later
#
# Optional ARM64 user-mode emulator for the original 32-bit ARM ZTE multiapd.
# The binary is taken from Ubuntu 24.04's qemu-user-static arm64 package,
# pinned by SHA256. Only qemu-arm-static is extracted; the other emulators
# and the host's binfmt registration are deliberately not installed.
include $(TOPDIR)/rules.mk

PKG_NAME:=zte-mesh-qemu-arm64
PKG_VERSION:=8.2.2+ds-0ubuntu1.18
PKG_RELEASE:=1
PKG_SOURCE:=qemu-user-static_$(PKG_VERSION)_arm64.deb
PKG_SOURCE_URL:=https://ports.ubuntu.com/ubuntu-ports/pool/universe/q/qemu/
PKG_HASH:=0565144632acc09b92da93e5ef9a2f44fa092797c5b0949744351b184ad948a8
PKG_LICENSE:=GPL-2.0-or-later
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)

include $(INCLUDE_DIR)/package.mk

define Package/zte-mesh-qemu-arm64
  SECTION:=net
  CATEGORY:=Network
  TITLE:=ARM64 QEMU user emulator for ZTE Mesh ARM32 runtime
  URL:=https://www.qemu.org/
  # Runtime dependency only: do not pull the full zte-mesh build graph into
  # SDK builds. The matching zte-mesh package must already be installed.
  EXTRA_DEPENDS:=zte-mesh (>= 0.1.0-30)
  PKGARCH:=aarch64_cortex-a53
endef

define Package/zte-mesh-qemu-arm64/description
  Optional statically linked qemu-arm-static for aarch64 routers whose
  kernel lacks CONFIG_COMPAT. Installs into the ZTE Mesh private root,
  where zte-mesh.init detects it automatically. This does not emulate
  kernel features or guarantee that every vendor syscall is supported.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)/extract
	dpkg-deb -x $(DL_DIR)/$(PKG_SOURCE) $(PKG_BUILD_DIR)/extract
	test -f $(PKG_BUILD_DIR)/extract/usr/bin/qemu-arm-static
	test ! -L $(PKG_BUILD_DIR)/extract/usr/bin/qemu-arm-static
	test -s $(PKG_BUILD_DIR)/extract/usr/share/doc/qemu-user-static/copyright
endef

define Build/Compile
	:
endef

define Package/zte-mesh-qemu-arm64/install
	$(INSTALL_DIR) $(1)/usr/lib/zte-mesh/root/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/extract/usr/bin/qemu-arm-static $(1)/usr/lib/zte-mesh/root/usr/bin/qemu-arm-static
	$(INSTALL_DIR) $(1)/usr/share/licenses/zte-mesh-qemu-arm64
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/extract/usr/share/doc/qemu-user-static/copyright $(1)/usr/share/licenses/zte-mesh-qemu-arm64/copyright
endef

$(eval $(call BuildPackage,zte-mesh-qemu-arm64))
