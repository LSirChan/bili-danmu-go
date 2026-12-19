# 构建工具来源

| 工具 | 用途 | 来源 |
| --- | --- | --- |
| Apktool 2.12.1（含 AAPT2 和 Smali 工具） | 编译资源与 Smali，组装 APK | [Apktool 发行页](https://github.com/iBotPeaches/Apktool/releases/tag/v2.12.1) |
| D8 8.3.8 | 将 Java 字节码编译成适用于 Android 的 DEX | [R8 项目](https://r8.googlesource.com/r8) · [Maven 构建产物](https://repo.maven.apache.org/maven2/net/mbonnin/r8/r8/8.3.8/) |
| Android API 声明 4.1.1.4、JSON-java 20240303 | Java 编译时的 API 类型 | [Android 声明](https://repo.maven.apache.org/maven2/com/google/android/android/4.1.1.4/) · [JSON-java](https://github.com/stleary/JSON-java) |
| .NET Framework | Windows Forms、命名管道和注册表支持 | [微软文档](https://learn.microsoft.com/dotnet/framework/) |

Android 构建脚本从发行源下载上述工具到本地缓存。各工具和库遵循其上游许可证。
