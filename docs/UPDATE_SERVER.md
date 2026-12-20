# 更新源配置说明

PerfCore 控制面板通过 `update.json` 读取更新信息，根据 `channelCode` 选择渠道：

| channelCode | 渠道 | 说明 |
| --- | --- | --- |
| `1` | 正式版 | 稳定版本，对应 `update.json` 中的渠道 1 |
| `2` | 测试版 | 先行测试版本，对应 `update_beta.json` |
| `3` | 快照开发版 | 预留渠道，可留空对象 |

模块通过 `module.prop` 中的 `updateJson` 指向模块更新 JSON（如 `module_update.json`），字段说明见 `module_update.example.json`。

控制面板更新 JSON 中每个渠道包含 `apk` 与 `module` 两个对象，字段如下：

- `versionCode`：整数版本号，用于版本比较。
- `versionName`：显示版本名，如 `3.0(321)`。
- `url`：安装包下载地址。
- `sha256`：安装包 SHA-256 校验值（十六进制小写）。
- `size`：安装包字节数。
- `changelog`：更新说明文本，可包含换行。

自建更新源时，将上述 JSON 与 APK / 模块 ZIP 放置在可访问的 HTTPS 地址下，并确保 `url` 指向真实文件地址即可。
