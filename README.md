# BiliDM · LSJ 童站助手

BiliDM 是一个安卓弹幕检索和视频下载工具，附带 Windows 会话助手。输入 B 站 BV 号、AV 号或视频链接，即可检索视频各分 P 的弹幕。

## 安卓端

- 支持多关键词筛选、分段自动重试和补抓。点击结果上方的状态查看进度和缺失分段。
- 点整条弹幕打开详情，从详情进入「总结」。长按复制。总结支持同文统计、同标识弹幕、已知 UID 匹配及名单导出。
- 支持输入最多 16 位的已知 UID。公开弹幕数据使用 `midHash`，同一标识可能对应多个账号。候选 UID 的反查范围为 1 至 10 亿，候选结果可能归属错误。
- 「导入授权记录」接受首行为 `cid,dmid,uid` 的 UTF-8 CSV。校验逐条进行，按分 P 的 CID、弹幕 ID 和发送者标识匹配。导入结果的可信度取决于 CSV 的来源。
- 下载入口与弹幕检索入口并列。可用画质和下载结果受 B 站接口、账号权限及视频状态影响。

## Windows 会话助手

1. 启动助手，点击「注册浏览器连接」。
2. 在 Edge 打开 `edge://extensions`，启用开发人员模式，再加载助手旁的 `extension` 目录。Chrome 对应 `chrome://extensions`。
3. 在同一个浏览器个人资料中登录 B 站，打开扩展菜单，点击「读取并发送到本机」，按提示授予站点权限。
4. 在助手里复制 SESSDATA，手动填入安卓端「设置」。

SESSDATA 是登录凭据。通过扩展读取时，数据经浏览器的 Native Messaging 发送给本机助手。复制后的内容由 Windows 剪贴板管理，填入安卓端后由 App 本地保存。分享日志、截图或测试数据时请移除该值。

## 下载源码与构建

解压 [BiliDM 1.6 源码包](BiliDM-1.6-source.zip)，保留目录结构，然后按构建说明操作。

| 目录 | 内容 |
| --- | --- |
| `android/app/` | AndroidManifest、资源 XML、图标和从原 APK 恢复的 Smali |
| `android/java/` | 后续更新的弹幕检索、总结、记录导入和导出 Java 源码 |
| `android/stubs/` | Java 构建所需的编译声明，由现有 Smali 或 Android 实现提供运行时逻辑 |
| `windows/` | WinForms 助手、Chromium 扩展和构建脚本 |

[构建与测试](BUILD.md) · [构建工具来源](DEPENDENCIES.md) · [MIT 许可证](LICENSE)
