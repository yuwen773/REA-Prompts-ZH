---
name: reap-08-android
description: REA 提示词包：Android（4 个可直接粘贴的提示词）。当通过 AI 编程代理使用 REA（rea.tools）对 Android 进行逆向工程调查时使用。
---

# REAP — 8. Android

REAP（REA Investigation Prompts）的一部分。替换 <angle brackets> 中的所有内容；让每个请求都聚焦于一个功能。要求提供文件/函数/地址方面的证据，并将事实与假设区分开来。

### 审计 APK

```text
使用 REA 分析 <PATH TO APK>。

列出声明的权限、导出的组件、分析/跟踪 SDK、
发现的域名以及本地存储机制。

对于每项发现，显示对应的类、方法或文件。

区分代码中存在的引用与实际观察到的行为。
不要仅因为某个域名出现在字符串中，就断言该域名被访问了。
```

### 通过 Java/Kotlin 和原生代码追踪某项功能

```text
在 <APK> 上使用 REA，从头到尾追踪 <FEATURE>：UI 入口点（Activity/
Fragment/Composable）、Java/Kotlin 调用链、任何 JNI 边界
（RegisterNatives / 原生库加载）、涉及的 .so 函数，以及
最终效果（网络调用、文件写入、数据库行）。在每一次跳转处
都显示类、方法和偏移量方面的证据。
```

### 存储、加密与机密审查

```text
在 <APK> 上使用 REA。确定应用如何存储 <data>：SharedPreferences、
SQLite、文件、keystore。恢复任何内嵌的加密（硬编码的密钥/IV、
混淆例程），并指出使用它们的类/方法。说明数据在静态存储时和传输过程中
是否加密，并附上证据，同时列出具体风险。
```

### 混淆/加壳应用的初步分诊

```text
对 <APK> 使用 REA，该应用看起来经过了混淆或加壳处理。识别加壳工具或
保护工具（字符串/类指纹、原生库中的加载器存根），梳理
静态可见的内容与运行时才出现的内容之间的界限，并提出到达真实 dex/原生代码进行分析的
最小安全步骤。
```

---
