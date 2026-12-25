# 星群 AI 指挥台

在一个项目里与 Gemini、GPT 和 DeepSeek 群聊，安排任务，审查改动，也可以直接在标签页编辑本地文件。

**[下载最新版 · Windows 10 / 11 x64](https://github.com/S1lencelll/StarGroup-Releases/releases/latest/download/StarGroup-Setup-x64.exe)**　｜　[版本记录](https://github.com/S1lencelll/StarGroup-Releases/releases)　｜　[SHA-256 校验值](https://github.com/S1lencelll/StarGroup-Releases/releases/latest/download/SHA256SUMS.txt)

## 第一次使用

1. 下载 `StarGroup-Setup-x64.exe`，双击运行中文向导。程序安装在当前 Windows 账户下，无需管理员权限。安装程序尚未签署 Windows 发布者证书。
2. 首次打开时设置昵称、选择工作区。离线编辑本地文本和代码无需模型账号。
3. 要使用 AI，请连接自己的模型 API，或使用已安装并登录的本机客户端。安装包不含第三方账号、订阅或调用额度。
4. 先在默认的「请求批准」模式下尝试任务。请确认项目和插件可信后再授予完全访问权限。

## 以后如何更新

从 1.6.0 开始，安装版会在后台检查更新并优先下载增量包。保存工作，结束当前任务后，从托盘退出星群即可完成自动安装。也可以在「设置 → 软件更新」里立即重启更新，或选择「仅提醒」「手动检查」。

如果已在使用 1.5.1 或更早版本，请先从托盘退出星群，安装一次新版。安装版和便携版在同一 Windows 账户下共用原有项目、对话和设置。从便携版切换时，请从开始菜单打开新安装的星群。

## 选哪个文件

| 文件 | 用途 |
| --- | --- |
| `StarGroup-Setup-x64.exe` | 首次安装和手动升级，请下载这一项 |
| `StarGroup-Update-x64.exe` | 供程序内部增量更新，无需手动打开 |
| `stable.json` | 带签名的稳定版清单 |
| `SHA256SUMS.txt` | 两个可执行文件的校验值 |

本仓库只用于发布客户端和说明。GitHub 生成的 Source code 压缩包不含应用项目，不能用于安装。
