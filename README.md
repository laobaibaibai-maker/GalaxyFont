# Galaxy Font **给三星手机换字体：下载、制作、应用，一次做完。** 免 Root 也能用 · 支持 One UI 8.5 – 9.0 · Root / 系统身份双通道 **简体中文** · [English](README_EN.md)

[![Release](https://img.shields.io/github/v/release/laobaibaibai-maker/GalaxyFont?style=flat-square&color=1428A0)](https://github.com/laobaibaibai-maker/GalaxyFont/releases) [![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#下载) [![APK](https://img.shields.io/badge/APK-34.4%20MB-lightgrey?style=flat-square)](#下载) [![Root](https://img.shields.io/badge/Root%20%2F%20UID%201000-双通道-FF6B00?style=flat-square)](#三种换字方式)

![](https://raw.githubusercontent.com/laobaibaibai-maker/GalaxyFont/main/docs/screenshots/home.jpg) ![](https://raw.githubusercontent.com/laobaibaibai-maker/GalaxyFont/main/docs/screenshots/online-library.jpg) ![](https://raw.githubusercontent.com/laobaibaibai-maker/GalaxyFont/main/docs/screenshots/share-library.jpg) ![](https://raw.githubusercontent.com/laobaibaibai-maker/GalaxyFont/main/docs/screenshots/queue.jpg) ![](https://raw.githubusercontent.com/laobaibaibai-maker/GalaxyFont/main/docs/screenshots/root-tools.jpg) ![](https://raw.githubusercontent.com/laobaibaibai-maker/GalaxyFont/main/docs/screenshots/about.jpg)

---

## 这是什么

一个给三星 Galaxy 手机换字体的工具。导入 TTF / OTF，调好字重和大小，做成系统能认的字体包，然后一次性换成整机字体——桌面、设置、微信、大部分第三方 App 都跟着变。

换字有三条通道：**临时 Root**、**系统身份（UID 1000）**、**免 Root（Knox）**。免 Root 那条三星已经堵了，现在实际能用的是前两条；系统身份只需要一次临时 root 完成登记，之后重启、OTA 升级都不再需要 root。

Galaxy Font 是从 **App Freezer** 里单独拆出来的 App——大部分人要的只是做字体、换字体，不需要冻结那一套，所以单独拆一个干净的。

免登录、免注册、不收集任何数据。

## 能做什么

**做字体**

- 导入 TTF / OTF，其他格式一律不收（截图、压缩包、字体集合 `.ttc` 都不行）
- 字体编辑器：字重、字号、基线、字符间距逐项调，右侧实时预览
- 预览文案自己改：改一次，编辑器、制作预览、在线字体库全跟着变
- 批量制作：一次丢一堆字体进队列，后台排队跑，切页面不中断
- 制作完直接进安装列表，点「应用」就换

**换字体**

- **Root 模式**：临时 root（KernelSU）下直接写系统字体，重启不丢，直到你换回去
- **系统身份（UID 1000）模式**：一次临时 root 把一个小宿主包登记进系统，之后以 system 身份调用三星官方的 `misc_policy` 接口换字。重启、OTA 升级都不丢，只有恢复出厂或手动「恢复」才失效
- 三种方案各记各的当前字体和应用状态，来回切不会串
- 应用前自动检测并清理历史残留，避免带着残留换字把系统搞崩
- 换完可指定「全局生效的 App」（微信公众号、服务号这类），自动强杀让新字体生效

**在线字体库**

- 在线库 400+ 个字体、分享库 130+ 个，都能直接搜名字、按「未下载 / 已下载」筛
- 在线下载 → 预览 → 制作 → 应用，一条链路走完
- 支持分享字体包：做好的字体可以发给别人，对方导入即用

**其他**

- **残留检测**：扫 `/data/app_fonts` 里的历史残留目录，列明细、一键清，清完自动复扫验证
- **字体异常保护**：万一进了安全模式，开机自动恢复默认字体并清理残留，不用手动救
- **加粗调节**：系统级字重调整（上限 600），不用 adb、不用命令
- **桌面图标自定义**：换 App 自己的图标和名称，不用装第二个启动器
- 应用内检查更新、运行日志、日志一键上传（填一句描述直接发给作者）
- 简体中文 / 繁体中文 / English 三语，深浅色跟随系统

## 三种换字方式

| 方式 | 需要什么 | 重启后 | 适用 |
| --- | --- | --- | --- |
| **Root** | 临时 Root（KernelSU / DFRoot / GhostSam / Samsung Root 任一） | 需要重新获取 root 才能再换字 | 手上就有 root，换得最直接 |
| **系统身份（UID 1000）** | 一次性临时 Root 完成登记 | 不用 root，直接能换 | 想长期免 root 折腾 |
| **免 Root（Knox）** | 无 | — | 三星已修复，入口已关闭 |

临时 Root 工具内置在 App 里，「更多」页三套方案一键装，不用自己找安装包。首次使用前要先读并同意风险声明。

## 怎么用

1. 装好 App，进「更多」页选一套临时 Root 方案装上，按教程拿到临时 root
2. 想长期免 root 的话，在主界面切到「系统身份」，点「获取」——一次 root 完成登记，之后按提示重启
3. 字体来源三选一：自己导入 TTF / OTF、去「在线库」下载、或从别人那导入分享包
4. 点「制作」，等队列跑完，回「已安装」页点「应用」
5. 换完发现个别 App 还是旧字体，去「全局生效的 App」勾上它，App 会自动重启它

## 下载

到 [Releases](https://github.com/laobaibaibai-maker/GalaxyFont/releases) 下最新版：

| 版本 | 文件 | 大小 | 日期 |
| --- | --- | --- | --- |
| **2.7.6** | `FreezerFont-2.7.6.apk` | 34.4 MB | 2026-11-12 |

安装时需要允许「安装未知来源应用」。Android 8.0 及以上都能装，实际使用建议 One UI 8.5 以上的三星机型。

历史版本全部在 [Releases](https://github.com/laobaibaibai-maker/GalaxyFont/releases) 里，每个版本带当时的更新说明；逐版改动汇总见 [CHANGELOG.md](CHANGELOG.md)。

## 几个说明

- **换字体要动系统字体目录**：Root 模式写的是 `/system` 挂载的字体，系统身份模式走的是三星自己的字体接口，两条路都不需要改系统分区文件。
- **系统身份会改系统包登记数据**：极小概率导致无法开机，届时只能恢复出厂。点「获取」前会弹一次完整风险说明，看完再决定。
- **不是所有 App 都跟随**：用自己渲染引擎直接读系统字体配置的 App（部分 Flutter 页面）不跟随，属正常现象。
- **安全模式自动恢复**：进安全模式时宿主包会收到开机广播，把字体恢复成默认并清掉残留。这是兜底，不是万能的——恢复后仍需重启一次才彻底干净。
- **数据都在本地**：字体、配置、日志都存本机。只有你主动点「上传日志」时才发一次，内容是日志文本 + 一句你写的描述。

## 更新记录

### 2.7.6 · 2026-11-12

- 新增「残留检测」：扫描 `/data/app_fonts` 里的历史残留字体目录，列明细、一键清理，清完自动复扫验证
- 新增「应用前自动清理残留」开关（默认开启）：先清残留再应用，个别清不掉只提示不阻断
- 系统身份模式也支持残留检测与清理，无 root 时走宿主执行
- 修复部分机型重启后换字失败：开机后字体接口注册慢会自动等待（最多约 3 分钟），不再误报「接口缺失」
- 运行日志补齐等待轮询与清理结果记录

### 2.7.5 · 2026-10-29

- 修复系统身份模式换字没反应：换字前的「服务探测」在宿主身份下永远拿不到结果，真正的换字调用一次都没发出去
- 探测不再当门禁，改成直接读一次 `misc_policy` 状态，并按「服务不存在 / 被系统拦 / 被 Knox 拒绝」分开记录
- 新增接口能力检测：机型上根本没有这个接口时，点「获取」直接说明原因
- 宿主通道被系统拦下时自动改用 `su 1000` 代跑一次，并在结果里注明本次依赖 root

### 2.7.4 · 2026-10-28

- 修复系统身份方案硬重启后显示「未生效」：宿主包改用系统标准的 `/data/app/~~xxx/` 两层目录，开机不再被当成非法包清掉
- 获取成功后自动切到该方案，不用再手动点一次
- 修复系统身份模式误报「未在 KernelSU 授权超级用户」
- 重启弹窗改成三个按钮：稍后 / 软重启 / 硬重启

完整历史版本（2.2.0 起）见 [CHANGELOG.md](CHANGELOG.md)。

## 适用范围

本工具仅用于给自有设备更换系统字体、制作和导入字体包。

请勿用于任何违法、侵权、绕过授权或破坏设备安全机制的用途。换字体属于改动系统行为，有导致开不了机、进安全模式的风险，因使用本工具造成的设备故障、数据丢失由使用者自行承担。

字体版权归各字体作者所有，本工具只提供制作与安装能力，不对导入字体的来源与授权负责。

完整条款见 [DISCLAIMER.md](DISCLAIMER.md)。

## 致谢

- 在线字体库的字体来自酷安及网络公开分享，版权归原作者
- 临时 Root 方案来自 **KernelSU**、**DFRoot**、**GhostSam**（酷安 月遇從云）、**Samsung Root**（酷安 大尾巴狼＿）
- 系统身份方案基于三星 `misc_policy` 接口

作者：老白白（酷安 / 小红书同名）
