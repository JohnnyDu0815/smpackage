include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-sweetreader

LUCI_TITLE:=LuCI support for SweetReader
LUCI_PKGARCH:=all
LUCI_DEPENDS:=+docker +dockerd +luci-lib-taskd

define Package/$(PKG_NAME)/conffiles
/etc/config/sweetreader
endef

include $(TOPDIR)/feeds/luci/luci.mk
