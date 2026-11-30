# ImmortalWrt 24.10（360T7）IPK 构建说明

本目录中的项目原先已有 APK 构建，以及面向 OpenWrt 19.07 的旧版 IPK 构建。它们不能直接作为 360T7 当前固件的安装包。

## 目标环境

- 路由器：360T7，MediaTek Filogic（aarch64_cortex-a53）
- 系统：ImmortalWrt 24.10-SNAPSHOT，opkg
- 内核：6.6.133
- 构建目标：`mediatek/filogic`
- 软件包：`zte-mesh`、`luci-app-zte-mesh`、`luci-i18n-zte-mesh-zh-cn`

## 构建

进入 GitHub Actions，手动运行「构建 ImmortalWrt 24.10 IPK」。工作流使用 ImmortalWrt 24.10-SNAPSHOT 的 mediatek/filogic SDK，下载后校验 SHA256，再构建三个 IPK。

工作流只上传构建产物，不自动创建 Release。必须先检查构建日志、IPK 控制信息、文件清单、依赖和 SHA256，不能把“编译完成”当作设备运行通过。

## 设备限制与安装前注意事项

1. 360T7 当前内核配置没有显示 `CONFIG_COMPAT=y`。原厂控制器是 ARM32 程序，若内核不能原生执行 ARM32，需要额外提供与路由器架构匹配的静态 `qemu-arm-static`。
2. 当前 `/overlay` 仅约 18.2 MiB 可用；运行包、三个 IPK 和模拟器会占用空间。必须先核对 IPK 实际安装大小并保留空间，不能直接在路由器上试装。
3. 工作流把 `ip-full`、`kmod-veth`、`kmod-sched-core` 保留为 IPK 运行依赖，但不在 SDK 构建图中重新编译它们。安装前仍须确认目标设备已有兼容版本。
4. 该项目的中兴原厂设备实测对象主要是 ZXHN Z506；ZTE E2628 尚无实机兼容性结论。生成 IPK 不代表 E2628 已经能入网。
5. 首次部署应采用 `mesh_role=master`、`apply_local=0`，只让 360T7 做控制器，不改本机无线配置。先验证服务启动和发现，再考虑其他设置。

## 验证状态

此文档说明构建目标和风险，不代表 IPK 已构建、已安装或 E2628 已完成 Mesh 联调。以对应 GitHub Actions 运行记录和设备实测结果为准。
