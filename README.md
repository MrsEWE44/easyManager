<h1 align="center">轻风 | Light Breeze</h1>

<p align="center">
一款轻量、专注、简洁易用的 Android 系统工具箱
</p>

<p align="center">
🇺🇸 <a href="./README_EN.md">English</a> |
🇨🇳 <a href="./README.md">简体中文</a>
</p>

<p align="center">

<a href="https://github.com/MrsEWE44/easyManager/releases">
<img alt="GitHub Release" src="https://img.shields.io/github/v/release/MrsEWE44/easyManager">
</a>

<img alt="GitHub Stars" src="https://img.shields.io/github/stars/MrsEWE44/easyManager">

<img alt="GitHub Forks" src="https://img.shields.io/github/forks/MrsEWE44/easyManager">

<img alt="GitHub Downloads" src="https://img.shields.io/github/downloads/MrsEWE44/easyManager/total">

<img alt="GitHub Watchers" src="https://img.shields.io/github/watchers/MrsEWE44/easyManager">

</p>

## 简介

轻风（Light Breeze）是一款面向 Android 高级用户的本地系统管理工具。它将原本分散在系统设置与命令行中的常用管理能力，集中到简洁直观的界面中：

- 批量管理应用、权限、后台进程与网络访问
- 创建和管理应用分身与虚拟分身
- 备份和恢复应用及其数据
- 共享文件、执行 Shell 命令、调整网络、时间与刷新率等

自 V1.2.8b 起，轻风分为两个版本独立维护：

| 版本 | 最新版本 | 运行环境 | 功能定位 |
| :--- | :---: | :--- | :--- |
| **完整版** | V1.3.7 | ROOT / ADB / Device Owner | 功能最完整，包含备份恢复、USB 镜像等 ROOT 专属工具 |
| **免 ROOT 版** | V2.0.7 | 普通模式 / Shizuku / Dhizuku | 无需 Root，通过 Shizuku 或 Dhizuku 按需授权，支持 Android 8.0+ |

所有功能均在本机执行，只处理你主动发起的操作，不上传个人数据。权限范围取决于当前运行模式与系统授权，使用高级功能前请先了解相关操作的影响。

正如它的名字：

> 轻风轻拂而来，悄然离去。  
> 不强行改变，不越权干预。  
> 只做好自己的事情，保持克制，保持纯粹。

---

## 功能总览

以下功能为两个版本共有；涉及版本差异或专属能力的地方已单独标注。

### 应用管理

- 批量启用 / 禁用应用，可按用户应用、系统应用、已禁用应用或运行状态筛选；免 ROOT 版还支持按用户筛选与按范围批量勾选。
- 联网控制：按应用允许或禁止访问网络（完整版 ROOT / ADB；免 ROOT 版需 Android 15+ 且处于 Shizuku 模式）。
- 批量卸载应用，以及恢复已卸载但仍保留在设备上的应用；免 ROOT 版内置常用卸载模板并支持导入自定义模板。
- 提取已安装应用的 APK，方便备份或分析；从本地 APK 文件静默安装（完整版 ROOT / ADB；免 ROOT 版按当前授权模式支持）。
- 应用详情：查看应用信息、UID、版本、Activity / Service / Broadcast 等组件与权限列表，并按需修改组件或权限状态（免 ROOT 版 Dhizuku 模式仅支持部分详情操作）。
- 配置导入 / 导出：支持 JSON 包名数组或逐行模板，方便批量操作列表的迁移与复用。

### 权限管理

适用于 Android 6.0 及以上（完整版 ROOT / ADB；免 ROOT 版 Shizuku）。

- 批量允许、拒绝、忽略或恢复默认权限，支持搜索、全选、按权限分组筛选与批量应用。
- 支持文件与传感器权限限制，减少“摇一摇”广告等不必要的传感器访问（具体支持范围取决于系统版本）。
- 支持配置导入 / 导出；免 ROOT 版在执行后显示成功数量、失败数量及失败原因，修改未立即生效时可重新打开目标应用。

### 后台管理

适用于完整版 ROOT / ADB 及免 ROOT 版 Shizuku 模式。

- 实时查看运行中的应用进程与内存占用。
- 对选中应用立即或定时执行强制停止、冻结、禁用及组合动作；定时任务最小间隔 3 秒，支持自定义。
- 管理受管应用列表，可随时解冻、启用或移除；免 ROOT 版点击受管应用可先解冻 / 启用再启动，并支持清理后台列表。

### 应用分身（系统分身）

完整版 ROOT / ADB（Android 5.0+）；免 ROOT 版 Shizuku（Android 8.0+）。

- 创建工作资料 / 系统分身空间，每次创建一个分身空间并安装所选应用；可管理已有分身空间、增删应用、查看分身 UID、删除空间及创建桌面快捷方式。
- Android 11+ 支持克隆空间（Clone profile）分身；完整版另支持 Hook 模式（需配合电脑端工具使用）。
- 完整版支持分身空间共享，也可为不同应用创建独立空间；免 ROOT 版支持工作空间分身与克隆空间分身，并可从分身菜单打开应用、卸载应用或创建快捷方式。

### 虚拟分身

完整版支持 Android 5.0+，免 ROOT 版支持 Android 8.0+；任意运行模式可用，无需 ROOT、ADB 或 Device Owner，免 ROOT 版同样无需 Shizuku 或 Dhizuku。

- 在轻风内部运行应用副本，无需修改系统；同一应用可创建多个互不干扰的分身。
- 支持创建、启动、停止、重命名、清除数据、删除、后台保活与桌面快捷方式。
- 支持共享主用户存储，或为分身使用独立数据空间。
- 支持备份与恢复（`.tar.gz` 归档，免 ROOT 版默认保存于 `lightbreeze/virtual_clone_backup`）；完整版支持备份迁移，免 ROOT 版支持分身权限管理与主用户应用更新同步。
- 提示：部分系统预装应用的 APK 不完整（如旧式 odex 应用），可能无法在虚拟环境中启动。

### 备份与恢复（完整版专属）

适用于完整版 ROOT 模式。

- 备份内容可选：数据 + 应用、仅数据、仅应用。
- 支持 tar.xz、tar.gz、tar.bz 格式；备份多个应用时可合并为单个归档并附带清单，便于保存和迁移。
- 可扫描本地备份目录，或选择其他备份文件 / 文件夹。
- 恢复方式包括：按原 UID 批量恢复、按备份数量恢复、自动创建分身空间并恢复、单文件恢复。
- 恢复时会启动目标用户、停止应用并修复数据所有权和权限，同时覆盖内部数据及 `Android/data`、`Android/obb` 外部数据。

### USB 镜像工具（完整版专属）

适用于完整版 ROOT 模式。

- 挂载本地镜像文件。
- 创建指定名称与大小的镜像文件，用于系统启动或安装辅助等场景。

> 请仅在了解用途和数据风险的情况下使用镜像相关功能。

### 文件共享

任意运行模式可用，无需 Shizuku / Dhizuku 或其他授权。

- 通过内置 HTTP 服务在局域网内共享文件、文件夹或已安装应用的 APK；默认端口 `25444`，支持自定义端口。
- 在电脑或同一网络的其他设备浏览器中打开页面显示的地址即可访问；支持通过网页上传文件到子目录，使用完毕后可一键停止共享。

### 实用工具

- **修复网络与时间**：兼容 Android 5.0+（完整版 ROOT / ADB；免 ROOT 版 Shizuku）。可设置时区（免 ROOT 版校正为 `Asia/Shanghai`）、自动时间、NTP 服务器与 Captive Portal 配置，并重新连接网络；Android 12+ 会主动请求系统刷新网络时间，旧版本通过重新开启自动时间触发校时；免 ROOT 版适配 Android 14 / 15 与 MIUI。
- **刷新率调节**：Android 9.0+（完整版 ROOT / ADB；免 ROOT 版 Shizuku），支持输入或选择刷新率数值（免 ROOT 版支持 48–165），实际是否生效取决于设备面板与系统支持。
- **命令行（RunCommand）**：在当前模式权限范围内执行 Shell 命令并查看输出，支持随时停止正在运行的命令。
- **设备限制（Own Device）**：Android 7.0+，在完整版 Device Owner 模式或免 ROOT 版 Dhizuku 模式下管理设备限制项（如禁止安装应用、USB 调试等）。
- **ColorOS 权限监控选项**：快捷显示 ColorOS / OxygenOS 开发者选项中的权限监控入口。
- **移除 vivo 666 分身空间**：适用于 OriginOS 4 / 5 / 6，一键移除系统预留的 XSpace 用户 666。

### 帮助与个性化

- 教程式帮助中心与常见问题（完整版含 8 条 FAQ），覆盖各功能入口、激活方式、配置说明与故障排查；免 ROOT 版可在各功能页右上角查看帮助说明。
- 主题模式：跟随系统 / 浅色 / 深色。
- 界面语言：简体中文、繁體中文（香港）、English。
- 清理应用缓存文件、原作者店铺入口，以及微信 / 支付宝捐赠支持。

---

## 运行模式

### 完整版

- **ROOT 模式**：拥有完整功能，包括应用管理、权限管理、后台管理、备份恢复、系统分身、虚拟分身、网络与时间修复、文件共享、Shell、USB 镜像等。
- **ADB 模式**：无需 ROOT，通过 ADB Shell 权限运行。支持应用管理、权限管理（Android 6.0+）、后台管理、系统分身、文件共享、修复网络与时间、刷新率调节（设备支持）、Shell 等；备份恢复与 USB 镜像等 ROOT 专属功能不可用。
- **Device Owner 模式**：无需 ROOT，通过 Device Owner / 设备管理员能力运行。支持部分应用管理（启用 / 禁用、卸载、提取 APK）、应用详情权限管理、Shell、设备限制等，部分功能受系统策略限制。

### 免 ROOT 版

- **普通模式**：无需任何授权，可直接使用虚拟分身与文件共享，也可跳过授权步骤。
- **Shizuku 模式**：通过无线调试或 ADB 启动 Shizuku，将 ADB 级权限授权给轻风。推荐大多数设备使用，支持功能最完整：应用管理、权限管理、后台管理、应用分身、修复国内网络与时间、修改刷新率、文件共享、运行命令、ColorOS 权限监控及移除 vivo 666 分身空间。
- **Dhizuku 模式**：将 Dhizuku 设为设备所有者后，将设备所有者权限授权给轻风。适合不想连接电脑、只需要设备策略与应用管理能力的用户，支持应用启用 / 禁用、卸载、提取 APK、部分应用详情权限操作、设备策略限制管理与运行命令（权限受设备所有者模式限制）。

> 权限管理、应用分身、后台管理、联网配置、修复国内网络与时间、ColorOS 权限监控和移除 vivo 666 分身空间在免 ROOT 版的 Dhizuku 模式下不可用，需要切换到 Shizuku 模式。虚拟分身与文件共享无需授权，在普通模式、Shizuku 模式或 Dhizuku 模式下均可使用。

---

## 环境与兼容性

### 完整版

- 基础支持：Android 4.0 及以上（应用 `minSdk 14`）。
- 功能系统要求：
  - 权限管理：Android 6.0+
  - 虚拟分身：Android 5.0+
  - 系统分身：Android 5.0+；克隆空间 / Hook 模式需要 Android 11+
  - 修复网络与时间：Android 5.0+
  - 设备限制：Android 7.0+（Device Owner 模式）
  - 刷新率调节：Android 9.0+，且依赖设备与面板支持
  - 备份恢复 / USB 镜像：仅 ROOT 模式

### 免 ROOT 版

- 系统要求：Android 8.0 及以上（`minSdk 26`，`compileSdk 37`，`targetSdk 37`）。
- 技术栈：Java 21、Shizuku / Dhizuku API、Binder / AIDL / Hidden API Bypass、Virtual Clone Engine、Apache Commons Compress / XZ、Material Design 3。
- 功能系统要求：
  - 应用联网配置：Android 15+（Shizuku 模式）
  - 应用分身：Android 8.0+（Shizuku 模式）；克隆空间分身需要 Android 11+
  - 后台管理：Shizuku 模式
  - 权限管理：Android 6.0+（Shizuku 模式）
  - 虚拟分身 / 文件共享：任意模式可用
  - 设备管理：Dhizuku 模式
  - 已适配 Android 13 / 14 / 15 / 16 / 17 及 MIUI 差异

> 不同 Android 版本、OEM 定制策略、Root 环境与系统安全限制下，实际可用性可能存在差异。

---

## 软件截图

### 完整版（V1.3.7）

| 功能总览 | 应用管理 | 权限管理 |
| :---: | :---: | :---: |
| <img src="images/full/home.png" width="230" alt="功能总览"> | <img src="images/full/app-manager.png" width="230" alt="应用管理"> | <img src="images/full/permission-manager.png" width="230" alt="权限管理"> |
| 应用管理、备份恢复、实用工具入口一目了然 | 批量启用/禁用、联网控制、提取、安装与卸载 | 批量允许/拒绝/忽略权限，支持分类筛选 |
| **后台管理** | **应用分身** | **虚拟分身** |
| <img src="images/full/background-manager.png" width="230" alt="后台管理"> | <img src="images/full/app-cloning.png" width="230" alt="应用分身"> | <img src="images/full/virtual-clone.png" width="230" alt="虚拟分身"> |
| 查看进程和内存，按需或定时强制停止/冻结/禁用 | 创建工作空间分身，批量安装应用 | 免 ROOT 运行应用副本，支持保活、备份和恢复 |
| **应用备份** | **文件共享** | **帮助与主题** |
| <img src="images/full/backup.png" width="230" alt="应用备份"> | <img src="images/full/file-share.png" width="230" alt="文件共享"> | <img src="images/full/help.png" width="230" alt="帮助与主题"> |
| 数据 + 应用备份、多格式压缩与合并备份 | 局域网 HTTP 共享文件和应用安装包 | 教程式 FAQ、主题切换、店铺与捐赠入口 |

> 完整版截图取自 Android 16 模拟器（中文界面），实际界面可能因系统版本、机型和主题设置略有不同。

### 免 ROOT 版（V2.0.7）

| 功能首页 | 授权中心 | 应用管理 | 权限管理 |
| :---: | :---: | :---: | :---: |
| <img src="images/noroot/home.png" width="190" alt="功能首页"> | <img src="images/noroot/modes.png" width="190" alt="授权中心"> | <img src="images/noroot/app-manager.png" width="190" alt="应用管理"> | <img src="images/noroot/permission-manager.png" width="190" alt="权限管理"> |
| 功能入口清晰集中 | Shizuku / Dhizuku 双授权模式 | 批量启用/禁用、卸载、提取与安装 | 批量调整权限与传感器限制 |

| 后台管理 | 应用分身 | 虚拟分身 | 文件共享 |
| :---: | :---: | :---: | :---: |
| <img src="images/noroot/background-manager.png" width="190" alt="后台管理"> | <img src="images/noroot/app-clone.png" width="190" alt="应用分身"> | <img src="images/noroot/virtual-clone.png" width="190" alt="虚拟分身"> | <img src="images/noroot/file-share.png" width="190" alt="文件共享"> |
| 实时查看运行应用与内存占用 | 创建和管理工作空间 / 克隆空间分身 | 无需授权即可运行应用副本 | 局域网 HTTP 共享与网页上传 |

> 免 ROOT 版截图展示新版 Material Design 3 界面，实际界面可能因系统版本、机型、主题与语言设置略有不同。

---

## 使用提示

1. 首次使用请按需选择版本：完整版需激活 ROOT、ADB 或 Device Owner 模式；免 ROOT 版请在“授权中心”选择 Shizuku 或 Dhizuku 并按提示完成授权，仅使用虚拟分身或文件共享时可跳过授权。
2. 涉及应用数据、分身或系统设置的操作前，建议先做好备份。
3. 某些功能需要重启应用、重启设备或重新连接网络后才会生效。
4. 图标或按钮变灰通常表示当前授权模式或 Android 版本不支持该功能。
5. 请仅在自己的设备上使用，遵守当地法律法规，并在了解操作影响与风险的前提下使用高级功能。

---

## 更新日志

> 自 V1.2.8b 起，轻风分为完整版与免 ROOT 版两个版本独立维护。以下按版本分别列出更新内容。

### 完整版

#### V1.3.7

1. 新增帮助中心，将主页、各功能页和常见问题改为简单易懂的步骤教程，并支持简体中文、繁體中文（香港）和 English 三种语言。
2. 新增应用权限管理功能，可批量允许、拒绝、忽略或恢复应用的默认权限，支持按权限分类筛选和配置导入导出。
3. 新增后台管理功能，可查看正在运行的应用和内存占用，并按需或定时强制停止、冻结、禁用应用。
4. 新增虚拟分身功能，无需 ROOT 即可在应用内运行应用副本，支持启动、停止、重命名、后台保活、存储路径、备份恢复和桌面快捷方式。
5. 新增应用备份与恢复功能，支持多种压缩格式、多应用合并备份、本地备份扫描，以及按原 UID、按备份数量、自动创建分身或单文件恢复。
6. 新增文件分享功能，可在局域网内通过浏览器共享文件、文件夹和应用安装包，并支持自定义端口。
7. 新增修复网络与时间、刷新率调节、ColorOS 权限监控选项、移除 vivo 666 分身空间等实用工具。
8. 优化应用管理功能，支持批量启用/禁用、网络访问控制、APK 提取、卸载与恢复卸载、本地 APK 安装、应用详情查看和配置导入导出。
9. 完善应用分身和虚拟分身功能，优化分身创建、应用管理、存储路径、备份恢复、清除数据和快捷方式等操作体验。
10. 优化主题模式和界面显示，支持跟随系统、浅色、深色主题，修复 Android 4.0 导航栏遮挡问题。
11. 优化安装包体积和运行性能，压缩图片和原生库资源，并清理重复代码、无用资源和无用文件。
12. 修复已知问题，包括原作者店铺没有浏览器时闪退、Android 5.x 卸载应用崩溃、部分设备后台控制异常，以及虚拟分身备份恢复异常等。
13. 修改版本号为 1.3.7。

#### V1.3.6

1. 添加设备权限管理功能，可以更加方便地管理设备权限，例如禁用软件安装、禁止 USB 连接等。
2. 完善程序，优化逻辑。
3. 修改版本号为 1.3.6。

### 免 ROOT 版

#### V2.0.7

- **全新界面与交互**：重做首页、授权中心、帮助页面及浅色 / 深色主题，功能入口更清晰，并完善中英文与繁体中文文案。
- **双授权模式**：完善 Shizuku 与 Dhizuku 授权中心，支持在线状态显示、随时切换和授权引导；清理旧 Root / 设备管理员相关代码。
- **应用管理升级**：支持启用 / 禁用、卸载、提取 APK、安装本地 APK、恢复已卸载应用、应用详情与组件 / 权限查看；新增卸载模板、批量操作与配置导入导出。
- **全新权限管理**：支持按权限分组批量设置允许 / 拒绝 / 忽略 / 默认及传感器限制，提供 Android 版本与 ROM 差异适配、失败结果汇总和配置导入导出。
- **全新后台管理**：支持立即或定时执行强行停止、冻结、禁用，支持管理受管应用列表，并显示运行进程与内存占用。
- **应用分身与虚拟分身**：应用分身支持创建 / 管理分身空间、增删应用和快捷方式；新增无需授权的虚拟分身，支持多开、独立 / 共享存储、后台保活、权限管理、同步主用户更新及 `.tar.gz` 备份恢复。
- **文件共享**：新增内置 HTTP 局域网文件共享，可分享文件、文件夹或已安装应用，支持网页上传子目录和自定义端口。
- **实用工具增强**：完善修复国内网络与时间（校正时区、国内 NTP 与网络检测地址，适配 Android 14 / 15 与 MIUI）、刷新率修改、ColorOS 权限监控、移除 vivo 666 分身空间、运行命令停止功能及设备策略限制。
- **兼容性与稳定性**：适配 Android 13 / 14 / 15 / 16 / 17（SDK 37），修复 Android 15+ 权限授权异常、联网配置版本限制、后台列表清理与命令停止等问题，并清理无用资源与旧代码。

---

## 开源致谢

轻风的开发参考并借鉴了以下优秀开源项目，在此表示诚挚的感谢：

- [Shizuku](https://github.com/rikkaapps/shizuku)
- [Dhizuku](https://github.com/iamr0s/Dhizuku)
- [AndroidHiddenApiBypass](https://github.com/LSPosed/AndroidHiddenApiBypass)
- [AppOpsX](https://github.com/8enet/AppOpsX)
- [Hail](https://github.com/aistra0528/Hail)
- [InstallerX](https://github.com/wxxsfxyzm/InstallerX-Revived)

感谢这些项目为 Android 高级权限管理领域提供的探索与实践。

---

## 注意事项

轻风属于高级系统工具，实际功能可能受到以下因素影响：

- Android 系统版本
- OEM 定制策略
- Root 环境与系统安全限制

不同设备的支持情况可能存在差异。使用高级功能前，请确认了解相关操作的影响，并自行承担操作风险。

---

## 支持作者

如果轻风帮助到了你，欢迎支持项目开发：

<p align="center">

<img src="app/src/main/assets/wechatqr.jpg" width="200" alt="微信赞赏">

<img src="app/src/main/assets/aliqr.jpg" width="200" alt="支付宝赞赏">

</p>
