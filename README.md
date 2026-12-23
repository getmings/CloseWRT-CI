# CloseWRT-CI

源码：

https://github.com/Yuzhii0718/immortalwrt-mt798x-6.6-padavanonly.git


## MT798x 配置选择

- MT7981 默认使用 `Config/mt7981-ax3000.config`。
- MT7986 默认使用 `Config/mt7986-ax6000.config`。
- `DAE` 开关默认关闭；开启后分别改用 `mt7981-ax3000_dae.config` 或 `mt7986-ax6000_dae.config`。
- 基础配置后追加 `Config/app-op.txt`，再按开关追加 `GFW.txt`、`USB.txt`、`DISK.txt` 等配置。
- 编译流程不再读取 `Config/GENERAL.txt`。

# U-BOOT

全新UBOOT支持开源和闭源固件：

https://github.com/VIKINGYFY/UBOOT-CI/releases

# 注意

本项目仅支持编译带有defconfig目录的MTK SDK闭源项目。

# 固件简要说明

固件每周一早上6点自动编译。

固件信息里的时间为编译开始的时间，方便核对上游源码提交时间。

# 目录简要说明

workflows——自定义CI配置

Scripts——自定义脚本

Config——自定义配置

#
[![Stargazers over time](https://starchart.cc/VIKINGYFY/CloseWRT-CI.svg?variant=adaptive)](https://starchart.cc/VIKINGYFY/CloseWRT-CI)
