# WOM

## How to dev

use [pnpm tauri dev (注意 node 和 pnpm 版本)](./scripts/run_dev.ps1)

## How to build&bundle

use [pnpm tauri build (注意 node 和 pnpm 版本)](./scripts/run_build.ps1)

如果因为网络原因打包失败（下载部分工具失败），可以手动下载

### v1.x

源码位置，注意分支换到对应依赖的版本

- [wix_path](https://github.com/tauri-apps/tauri/blob/tauri-build-v1.5.0/tooling/bundler/src/bundle/windows/msi.rs#L30)
  - [WIX_URL](https://github.com/tauri-apps/tauri/blob/tauri-build-v1.5.0/tooling/bundler/src/bundle/windows/msi/wix.rs#L35)
- [nsis_toolset_path](https://github.com/tauri-apps/tauri/blob/tauri-build-v1.5.0/tooling/bundler/src/bundle/windows/nsis.rs#L67)
  - [NSIS_URL](https://github.com/tauri-apps/tauri/blob/tauri-build-v1.5.0/tooling/bundler/src/bundle/windows/nsis.rs#L33)
- [NSIS_REQUIRED_FILES.ApplicationID](https://github.com/tauri-apps/tauri/blob/tauri-build-v1.5.0/tooling/bundler/src/bundle/windows/nsis.rs#L59)
  - [NSIS_APPLICATIONID_URL](https://github.com/tauri-apps/tauri/blob/tauri-build-v1.5.0/tooling/bundler/src/bundle/windows/nsis.rs#L38)
- [NSIS_REQUIRED_FILES.nsis_tauri_utils](https://github.com/tauri-apps/tauri/blob/tauri-build-v1.5.0/tooling/bundler/src/bundle/windows/nsis.rs#L60)
  - [NSIS_TAURI_UTILS_URL](https://github.com/tauri-apps/tauri/blob/tauri-build-v1.5.0/tooling/bundler/src/bundle/windows/nsis.rs#L36)

P.S.部分版本可能没有 `NSIS_APPLICATIONID_URL` ，具体看对应版本的源码，如果没有则跳过

手动解压

1. 下载 `WIX_URL` `NSIS_URL` `NSIS_APPLICATIONID_URL` `NSIS_TAURI_UTILS_URL`
1. 资源管理器进入 `%LocalAppData%`
1. 创建目录 `mkdir .\tauri\WixTools .\tauri\NSIS`
1. `%LocalAppData%\tauri\WixTools` <- 解压 `wix311-binaries.zip`
1. `%LocalAppData%\tauri\NSIS` <- 解压 `nsis-3.zip`
1. `%LocalAppData%\tauri\NSIS\Plugins\x86-unicode` <- 复制 `NSIS-ApplicationID.zip/ReleaseUnicode/ApplicationID.dll`
1. `%LocalAppData%\tauri\NSIS\Plugins\x86-unicode` <- 复制 `nsis_tauri_utils.dll`

### v2.x

源码位置，注意分支换到对应依赖的版本

- [wix_path](https://github.com/tauri-apps/tauri/blob/tauri-v2.10.3/crates/tauri-bundler/src/bundle/windows/msi/mod.rs#L64)
  - [WIX_URL](https://github.com/tauri-apps/tauri/blob/tauri-v2.10.3/crates/tauri-bundler/src/bundle/windows/msi/mod.rs#L39)
- [nsis_toolset_path](https://github.com/tauri-apps/tauri/blob/tauri-v2.10.3/crates/tauri-bundler/src/bundle/windows/nsis/mod.rs#L87)
  - [NSIS_URL](https://github.com/tauri-apps/tauri/blob/tauri-v2.10.3/crates/tauri-bundler/src/bundle/windows/nsis/mod.rs#L38)
- [NSIS_REQUIRED_FILES.nsis_tauri_utils](https://github.com/tauri-apps/tauri/blob/tauri-v2.10.3/crates/tauri-bundler/src/bundle/windows/nsis/mod.rs#L70)
  - [NSIS_TAURI_UTILS_URL](https://github.com/tauri-apps/tauri/blob/tauri-v2.10.3/crates/tauri-bundler/src/bundle/windows/nsis/mod.rs#L42)

记录 v2.10.3 对应的下载连接和哈希

- [WIX_URL](https://github.com/wixtoolset/wix3/releases/download/wix3141rtm/wix314-binaries.zip)
  - WIX_SHA256 `6ac824e1642d6f7277d0ed7ea09411a508f6116ba6fae0aa5f2c7daa2ff43d31`
- [NSIS_URL](https://github.com/tauri-apps/binary-releases/releases/download/nsis-3.11/nsis-3.11.zip)
  - NSIS_SHA1 `EF7FF767E5CBD9EDD22ADD3A32C9B8F4500BB10D`
- [NSIS_TAURI_UTILS_URL](https://github.com/tauri-apps/nsis-tauri-utils/releases/download/nsis_tauri_utils-v0.5.3/nsis_tauri_utils.dll)
  - NSIS_TAURI_UTILS_SHA1 `75197FEE3C6A814FE035788D1C34EAD39349B860`

手动解压

1. 下载 `WIX_URL` `NSIS_URL` `NSIS_TAURI_UTILS_URL`
1. 资源管理器进入 `%LocalAppData%`
1. 创建目录 `mkdir .\tauri\WixTools314 .\tauri\NSIS`
1. `%LocalAppData%\tauri\WixTools314` <- 解压 `wix314-binaries.zip`
1. `%LocalAppData%\tauri\NSIS` <- 解压 `nsis-3.11.zip`
1. `%LocalAppData%\tauri\NSIS\Plugins\x86-unicode\additional` <- 复制 `nsis_tauri_utils.dll`

## 使用自绘框架重构选型

GPUI Kit 、Iced 、Slint 、egui 选型对比。

保留模式有：GPUI Kit 、Iced 、Slint ，立即模式的唯一选择是 egui 。

其中认可度高的明星项目： GPUI Kit 是长桥证券（大型项目验证但生态单一），Iced 是 COSMIC 桌面环境，egui 项目Rerun 和 bevy_egui ，Slint 并没有Star高的明星项目。

对于字体的支持度：GPUI Kit 具有显著优势，Iced 和 Slint 次之，egui支持度不够。

IME 支持： GPUI Kit 最佳，其次 Iced 和 egui 并列，最后 Slint 。
 
代码风格上：GPUI Kit 倾向于显式通知，Iced维护了严格的数据单向流动，Slint基于 slint DSL 文件构建UI。

AI 友好度：egui 因为简单直接所以最佳，其次是 Iced 的架构确定性，再然后是 GPUI Kit 类 React ，最后是 Slint 需要学习独立 DSL 且训练语义较少。

开源协议自由度方面：egui 、Iced 、GPUI Kit 都使用 MIT / Apache-2.0 ， Slint 使用 GPLv3 （闭源不友好） / 闭源桌面移动web免费 / 闭源嵌入式收费。

半透明背景效果的支持：Iced & GPUI Kit 框架官方提供 API ， egui 可以使用 tauri 维护的 window-vibrancy 间接实现， Slint 需要自己编码实现。

全局快捷键和系统托盘图标：仅 Slint 内置系统托盘，其他均无支持，需要使用 tauri 维护的 global-hotkey / tray-icon 间接实现。

性能：
隐藏窗口时：Slint 明确零消耗，GPUI Kit 需要手动管理主动通知，Iced & egui 仍然占用 CPU 。
隐藏窗口唤出瞬间：egui 立即模式性能最佳，GPUI Kit 对非活动窗口有帧率限制、会导致渐入动画不顺畅，Slint 在 Wayland 无法隐藏窗口、需要降级为窗口重建，Iced 存在闪白屏的问题。
持续交互：GPUI Kit 性能最佳，Iced 响应式渲染性能次之，egui 性能与 UI 和代码复杂度高度相关，Slint 非性能导向。
降级链路：egui 可从 wgpu 降级到 glow 、兼容性最好、立即模式性能可预测性最佳，Iced 从 wgpu 降级到 tiny-skia CPU 渲染，GPUI Kit 不存在降级选项。
