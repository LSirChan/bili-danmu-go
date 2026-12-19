# 从源码构建

下文命令从仓库根目录运行。

## 安卓端

需要 Python 3.9+ 和 JDK 17+。构建时会获取指定版本的 Apktool、D8 及编译期 API，由脚本核对 SHA-256。可用 `--tools-dir` 指定缓存目录，使用 `--offline` 只读取缓存。

~~~sh
python android/build.py
~~~

未签名 APK 输出到 `build/android/BiliDM-1.6-unsigned.apk`。构建直接使用仓库中的源码和资源。Android 最低支持 API 21，目标 API 为 34。

使用 Android SDK Build-Tools 的 `zipalign` 和 `apksigner` 对齐、签名和校验。Windows 可使用对应的 `zipalign.exe` 和 `apksigner.bat`。

~~~sh
zipalign -p -f 4 build/android/BiliDM-1.6-unsigned.apk build/android/BiliDM-1.6-aligned.apk
apksigner sign --ks /path/to/your-release.jks --out build/android/BiliDM-1.6.apk build/android/BiliDM-1.6-aligned.apk
apksigner verify --verbose build/android/BiliDM-1.6.apk
~~~

覆盖安装需要同一应用包名、兼容的版本号和相同签名。自己生成的签名适用于独立安装。原安装包的签名私钥由维护者单独保管。

## Windows 助手

需要 Windows 和 .NET Framework 4.8。从 PowerShell 运行以下命令。助手和扩展会输出到 `build/windows/`，部署时两者放在同级目录。

~~~powershell
.\windows\build.ps1
~~~

可用 Node.js 18+ 测试扩展授权、缺少 Cookie 和 Native Messaging 回执等分支。测试使用模拟值。

~~~sh
node windows/test_popup.cjs
~~~

从源码重新构建或移动助手目录后，在新位置运行 EXE 并点击「注册浏览器连接」，以更新 Edge 和 Chrome 使用的本机程序路径。
