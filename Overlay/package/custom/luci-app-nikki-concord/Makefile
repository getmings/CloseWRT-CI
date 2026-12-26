# luci-app-nikki-concord: 封装上游 Release 预编译 ipk, 解析 Makefile 时自动取最新版
# 固定版本: make ... NIKKI_TAG=v0.1.0-r54
include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-nikki-concord
NIKKI_REPO:=https://github.com/user-7392/nikki-concord
NIKKI_ARCH:=aarch64_cortex-a53

# 不走 api.github.com (匿名请求易限流), 直接读 releases/latest 的跳转地址
ifeq ($(strip $(NIKKI_TAG)),)
  NIKKI_TAG:=$(shell curl -fsSLI --retry 3 -o /dev/null -w '%{url_effective}' $(NIKKI_REPO)/releases/latest | sed -n 's|.*/releases/tag/||p')
endif

# v0.1.0-r54 -> PKG_VERSION=0.1.0  PKG_RELEASE=54
PKG_VERSION:=$(patsubst v%,%,$(firstword $(subst -, ,$(NIKKI_TAG))))
PKG_RELEASE:=$(patsubst r%,%,$(word 2,$(subst -, ,$(NIKKI_TAG))))

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-r$(PKG_RELEASE)_$(NIKKI_ARCH).ipk
PKG_SOURCE_URL:=$(NIKKI_REPO)/releases/download/$(NIKKI_TAG)
# 校验值取自同一 Release 的 SHA256SUMS-r<N>-all
PKG_HASH:=$(shell curl -fsSL --retry 3 $(PKG_SOURCE_URL)/SHA256SUMS-r$(PKG_RELEASE)-all | awk '$$2 == "$(PKG_SOURCE)" {print $$1}')

PKG_LICENSE:=GPL-3.0-or-later

include $(INCLUDE_DIR)/package.mk

# 预编译二进制, 不做 strip
STRIP:=:
RSTRIP:=:

define Package/$(PKG_NAME)
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=Nikki Concord
  URL:=$(NIKKI_REPO)
  DEPENDS:=@aarch64 +luci-base +rpcd-mod-ucode +ucode-mod-uci +ca-bundle +curl \
	+yq +busybox +ip-full +jsonfilter +firewall4 +nftables-json \
	+kmod-inet-diag +kmod-nft-socket +kmod-nft-tproxy +kmod-tun +kmod-dummy
  PKGARCH:=$(NIKKI_ARCH)
endef

define Package/$(PKG_NAME)/description
  Nikki Concord (Concord core + LuCI + Zashboard), repackaged from the upstream release.
endef

define Package/$(PKG_NAME)/conffiles
/etc/config/nikkic
/etc/nikkic/mixin.yaml
/etc/nikkic/profiles/default.yaml
endef

# 上游的 ipk 是 tar.gz, 不是 ar 归档
define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(TAR) -C $(PKG_BUILD_DIR) -xzf $(DL_DIR)/$(PKG_SOURCE)
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/$(PKG_NAME)/install
	$(TAR) -C $(1) -xzf $(PKG_BUILD_DIR)/data.tar.gz
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
