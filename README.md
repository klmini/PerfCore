# PerfCore · 苏＆控制面板 v3.0(321) 正式版源码

> 版本：`v3.0(321)`（`versionCode 321`） · 发布：2026-12-20 · 通道：正式版（channelCode 1）

PerfCore 是面向小米 / Redmi / POCO 等 Android 设备的性能调度与系统控制项目，由 **控制面板 APK** 与 **综合调度辅助模块** 两部分组成。控制面板采用 WebUI + 原生壳实现，模块通过 KernelSU / Magisk / APatch 运行。

## 本次正式版特性

- 全新应用图标，适配 Android 8+ 自适应图标规范。
- 延续旧版启动过渡动画，优化横屏居中显示效果。
- 公共主题视觉核心与子页面执行框架升级，统一动效曲线、模糊透明度与回调处理。
- 适配 Xiaomi HyperOS 3 设计语言，内置 MIUIX、Material 3、柔光玻璃、Fluent 四套主题。
- 统一串行命令队列，优化状态轮询与功耗表现，修复软件更新页结果区闪烁。
- 性能八档调度、CPU/GPU 调频、温控、充电策略、后台增强、显示控制、电池解容及元模块适配。

完整更新内容见 [CHANGELOG.md](CHANGELOG.md) 与 [MODULE_CHANGELOG.md](MODULE_CHANGELOG.md)。

## 源码压缩包

仓库根目录提供完整源码压缩包 `PerfCore_v3.0(321)_Source.zip`，包含：

- `apk/`：控制面板 APK 源码（apktool 工程：smali、资源、WebUI）
- `module/`：综合调度辅助模块源码（Shell、配置、预编译二进制）
- `scripts/`：APK 构建签名脚本与模块打包脚本
- `docs/`：更新源格式说明与更新日志
- `CHANGELOG.md`、`MODULE_CHANGELOG.md`、`VERSION`、`LICENSE`

下载压缩包并解压后，目录结构如下：

```text
PerfCore-v3.0(321)-Source/
├── apk/                      # 控制面板 APK 源码（apktool 工程）
│   ├── AndroidManifest.xml
│   ├── apktool.yml
│   ├── assets/webroot/       # 前端页面、样式、脚本
│   ├── res/                  # 图标、布局、资源
│   ├── smali/                # 主 dex smali
│   ├── smali_classes2/       # 次 dex smali
│   └── original/             # apktool 原始清单与签名信息
├── module/                   # 综合调度辅助模块源码（Shell / 配置 / 二进制）
├── scripts/
│   ├── build_apk.sh          # 构建并签名 APK
│   └── build_module.sh       # 打包模块 ZIP
├── docs/                     # 更新源格式说明与更新日志
├── CHANGELOG.md
├── MODULE_CHANGELOG.md
├── VERSION
└── LICENSE
```

## 使用要求

- Android 8.0 及以上（`minSdkVersion 26`，`targetSdkVersion 33`）。
- 已安装并授权 KernelSU、Magisk 或 APatch 等 Root 环境。
- 建议在刷入前完整备份当前系统与模块配置。

## 构建说明

### 1. 构建控制面板 APK

需要：JDK 17+、apktool 2.10.0、Android SDK Build-Tools（`zipalign`、`apksigner`）。

```bash
export KEYSTORE=/path/to/your-release.jks
export KS_ALIAS=your_alias
export KS_PASS='your-store-password'
export KEY_PASS='your-key-password'
# 可选：指定 apktool 路径
# export APKTOOL_JAR=/path/to/apktool.jar

bash scripts/build_apk.sh
```

也可以直接使用 apktool 手动构建：

```bash
apktool b apk -o build/raw.apk
zipalign -f -p 4 build/raw.apk build/aligned.apk
apksigner sign --ks "$KEYSTORE" --ks-key-alias "$KS_ALIAS" \
  --ks-pass env:KS_PASS --key-pass env:KEY_PASS \
  --out dist/Su_ControlPanel_Generic_321_Core.apk build/aligned.apk
```

> 官方签名密钥不随源码提供，请使用自己的签名密钥。若需覆盖安装官方版本，必须使用官方签名密钥签名。

### 2. 打包辅助模块

```bash
bash scripts/build_module.sh
```

产物输出到 `dist/Su_Kernel_Module_Generic_321_Core.zip`。模块目录内附带运行所需二进制文件，直接打包即可使用。

## 安装方法

1. 将模块 ZIP 刷入 KernelSU / Magisk / APatch。
2. 重启设备，使模块服务与挂载生效。
3. 安装控制面板 APK 并按页面提示授予 Root 权限。

## 更新源格式

更新源 JSON 与模块更新 JSON 示例位于 `docs/`：

- `docs/update.example.json`：控制面板更新源（包含正式版、测试版、快照三个渠道）。
- `docs/module_update.example.json`：模块更新源。
- `docs/UPDATE_SERVER.md`：字段说明与自建更新源说明。

## 开源许可

本项目源码采用 [MIT License](LICENSE) 开源。你可以自由使用、修改与分发，但请保留原作者版权声明。

模块目录中的预编译二进制文件随项目一并分发；如用于商业分发，请自行确认相关组件的授权与合规要求。

## 作者

- 作者：原心执念
- 项目：PerfCore / 苏＆控制面板
