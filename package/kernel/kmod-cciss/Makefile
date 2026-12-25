# OpenWrt kernel package: HP Smart Array cciss driver (out-of-tree port)
# Base: Linux 4.13.16 drivers/block/cciss (last in-tree version, v3.6.26)
# Target: OpenWrt 25.12.x (kernel 6.12), blk-mq port; hardware tests pending
# Build profile: NO SCSI tape support, NO SCSI core dependency

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=cciss
PKG_VERSION:=3.6.26-4.13.16
PKG_RELEASE:=3
PKG_LICENSE:=GPL-2.0
PKG_MAINTAINER:=local

include $(INCLUDE_DIR)/package.mk

define KernelPackage/cciss
  SUBMENU:=Block Devices
  TITLE:=HP Smart Array cciss driver (out-of-tree, ported)
  DEPENDS:=@PCI_SUPPORT
  FILES:=$(PKG_BUILD_DIR)/cciss.ko
  AUTOLOAD:=$(call AutoLoad,40,cciss)
endef

define KernelPackage/cciss/description
  HP Smart Array (Compaq SMART CISS) block driver.
  Original upstream driver was removed from Linux in 4.14.
  This package vendors the last in-tree source (4.13.16).
  See NOTES.md for current port status and hardware-test limitations.
endef

PKG_BUILD_DIR:=$(KERNEL_BUILD_DIR)/cciss-$(PKG_VERSION)

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Build/Compile
	$(MAKE) -C "$(LINUX_DIR)" \
		$(KERNEL_MAKE_FLAGS) \
		M="$(PKG_BUILD_DIR)" \
		modules
endef

$(eval $(call KernelPackage,cciss))
