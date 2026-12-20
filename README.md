# 弹幕随查｜B 站安卓弹幕查询 App

**在安卓手机上直接查 B 站弹幕。** 粘贴视频链接，或输入 BV 号、AV 号，就能按关键词搜索各分 P 的弹幕。点开一条结果即可查看详情和同文统计。

弹幕查询全程可在手机上完成。App 也支持视频下载，另附可选的 Windows 会话助手。

本版启用了新的 Android 应用标识，系统会把它作为独立 App 安装。原有设置需在新 App 中重新填写。

## 安卓端

- 支持多关键词筛选、分段自动重试和补抓。点击结果上方的状态查看进度和缺失分段。
- 点整条弹幕打开详情，从详情进入「总结」。长按复制。总结支持同文统计、同标识弹幕、已知 UID 匹配及名单导出。
- 支持输入最多 16 位的已知 UID。公开弹幕数据使用 `midHash`，同一标识可能对应多个账号。候选 UID 的反查范围为 1 至 10 亿，候选结果可能归属错误。
- 「导入授权记录」接受首行为 `cid,dmid,uid` 的 UTF-8 CSV。校验逐条进行，按分 P 的 CID、弹幕 ID 和发送者标识匹配。导入结果的可信度取决于 CSV 的来源。
- 下载入口与弹幕检索入口并列。可用画质和下载结果受 B 站接口、账号权限及视频状态影响。

## 手动获取 SESSDATA（Edge / Chrome）

需要使用 B 站登录态时，可以从自己的浏览器复制 SESSDATA，直接填入安卓 App。

1. 在电脑的 Edge 或 Chrome 打开 [B 站首页](https://www.bilibili.com/) 并登录自己的账号。
2. 按 **F12** 或 **Ctrl + Shift + I** 打开开发者工具。切到 **应用程序（Application）**。如果看不到该标签，在顶部点 **»** 展开更多标签。
3. 在左侧 **存储（Storage） → Cookie（Cookies）** 下，选择 `https://www.bilibili.com`。在右侧表格中找到名称（Name）为 **SESSDATA** 的一行。
4. 复制该行 **值（Value）** 列的完整内容，保持原样。只复制值，不加 `SESSDATA=` 前缀或引号。
5. 在手机打开 **弹幕随查 → 设置**，粘贴到 **SESSDATA** 输入框并保存。

![Edge 开发者工具中依次选择应用程序和 Cookie，在 B 站条目中找到 SESSDATA](sessdata-edge-guide.png)

*Edge 操作示意。截图中的 Cookie 值已遮盖。*

如果列表中找不到 SESSDATA，先确认当前浏览器已登录，再刷新 B 站页面。SESSDATA 是登录凭据，请仅用于自己的账号，避免发到聊天、截图、网盘或 GitHub。

## Windows 会话助手

Windows 会话助手是**自动读取浏览器 SESSDATA 的可选方案**。点击 Edge 或 Chrome 扩展后，它会读取当前浏览器的 B 站 SESSDATA 并发送给本机助手，方便复制到安卓 App。**会手动复制 SESSDATA 的话，可以跳过助手和扩展。**

1. 启动助手，点击「注册浏览器连接」。
2. 在 Edge 打开 `edge://extensions`，启用开发人员模式，再加载助手旁的 `extension` 目录。Chrome 对应 `chrome://extensions`。
3. 在同一个浏览器个人资料中登录 B 站，打开扩展菜单，点击「读取并发送到本机」，按提示授予站点权限。
4. 在助手里复制 SESSDATA，手动填入安卓端「设置」。

SESSDATA 是登录凭据。通过扩展读取时，数据经浏览器的 Native Messaging 发送给本机助手。复制后的内容由 Windows 剪贴板管理，填入安卓端后由 App 本地保存。分享日志、截图或测试数据时请移除该值。

## 下载源码与构建

解压 [弹幕随查 v1.6 源码包](BiliDanmuGo-1.6-source.zip)，保留目录结构，然后按构建说明操作。

| 目录 | 内容 |
| --- | --- |
| `android/app/` | AndroidManifest、资源 XML、图标和从原 APK 恢复的 Smali |
| `android/java/` | 后续更新的弹幕检索、总结、记录导入和导出 Java 源码 |
| `android/stubs/` | Java 构建所需的编译声明，由现有 Smali 或 Android 实现提供运行时逻辑 |
| `windows/` | WinForms 助手、Chromium 扩展和构建脚本 |

[构建与测试](BUILD.md) · [构建工具来源](DEPENDENCIES.md) · [MIT 许可证](LICENSE)
