# 留白 · Android

[下载最新版留白 APK](https://github.com/2023liushuya-lab/sela-android-releases/releases/latest/download/sela.apk) · [查看各版说明](https://github.com/2023liushuya-lab/sela-android-releases/releases)

安卓 9 及以上的文字对话应用。手机可以独立使用。应用不含共享密钥，联网对话需自行配置，服务商可能按用量收费。

## 怎样更新

- **升级到 1.3.0**　1.2 系列从「检查更新」下载，按系统提示允许安装，再点「更新」。无需另找安装包。
- **首次安装或还在用 1.1 及更早版本**　点上面的下载链接，打开安装包。已有留白请选「更新」，保留原应用和数据。不要卸载或清除应用数据。
- **已安装 1.2.1 或更新版本**　旧界面点底部「边界 → 检查更新」，新界面点右上角「⋯ → 检查更新」。一般的页面和对话更新会在校验后自动生效。下载时离开设置页或有操作未完成，会等下次打开再试用。
- **仍在用 1.2.0**　点「边界 → 检查更新」后按系统提示确认一次安装，补上备用下载功能。若旧版反复超时，也可以通过上方链接覆盖升级。
- **需要升级安卓原生功能时**　留白会下载并校验安装包，按 Android 提示确认。系统可能先要求允许留白安装应用。取消后仍可继续使用原版。
- **连不上 GitHub 时**　保留当前版本，换到能访问 GitHub 及其下载服务的网络后重试。应用内以「检查更新」旁的版本为准，系统设置只显示上次安装的 APK 版本。

## 聊天

打开应用直接聊天。进入右上角「⋯ → AI 服务」，选择 DeepSeek、OpenAI、Gemini 或 Claude，确认模型名称，粘贴自己的 API Key 并保存。要接入其他服务，选「自定义」，填写你信任的 HTTPS 基础地址和模型名称。服务须支持 Bearer 鉴权的 OpenAI Chat Completions 接口，模型须能按提示返回 JSON。

密钥加密保存在本机。联网时，手机会把密钥和对话内容直接发送给所选服务商，可能产生费用。换服务后默认不发送之前的对话。点服务名可以关闭联网，未配置密钥时使用本机规则回复。已设置的 DeepSeek 密钥和手动关闭联网的选择会保留。

## 发布文件

正式版本发布在 [Releases](https://github.com/2023liushuya-lab/sela-android-releases/releases/latest)，同一份最新文件也放在 [stable 分支](https://github.com/2023liushuya-lab/sela-android-releases/tree/stable)。手动安装只需下载 `sela.apk`。其余两个文件由应用读取。

| 文件 | 用途 |
|---|---|
| `sela.apk` | 已签名安装包 |
| `update.json` | 签名版本信息 |
| `sela-ui.bin` | 压缩的应用页面及运行逻辑 |

安装包和更新资源中的运行逻辑可以被查看。检查更新时，应用向 GitHub 请求版本信息和所需文件，不附带聊天、手账或 API Key。下载时 GitHub 及其分发服务会收到正常网络请求信息。
