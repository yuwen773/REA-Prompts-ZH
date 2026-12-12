---
name: reap-11-electron-and-javascript
description: REA 提示词包：Electron 与 JavaScript（11 个可直接粘贴的提示词）。当通过 AI 编程代理使用 REA（rea.tools）对 Electron 与 JavaScript 进行逆向工程调查时使用。
---

# REAP — 11. Electron 与 JavaScript

REAP（REA Investigation Prompts）的一部分。替换 <angle brackets> 中的所有内容；让每个请求都聚焦于一项功能。要求提供文件/函数/地址方面的证据，并将事实与假设区分开来。

### Electron 应用解剖

```text
使用 REA 分析 <PATH TO ELECTRON APP>。

定位 JavaScript 文件和任何 app.asar 归档。梳理主进程和
渲染进程、预加载脚本以及 IPC 通道。

然后从 UI 出发追踪 <FEATURE> 到其实现，包括网络
调用和文件系统操作。展示证据。
```

### IPC 与 contextIsolation 安全审查

```text
在 <Electron app> 上使用 REA。枚举每一个 ipcMain 处理程序以及通过
contextBridge/preload 暴露的通道。对于每个通道：它接受哪些参数，
是否到达 shell.openExternal、child_process、fs 或 webview
导航，以及存在什么验证。标记任何处理程序——其中渲染进程
控制的输入在没有检查的情况下到达特权汇点——并附上文件和
函数证据。
```

### 压缩/打包 JS 的功能追踪

```text
在 <app.asar / bundle.js> 上使用 REA，通过压缩代码追踪 <FEATURE>。
识别模块边界，用可读的名称恢复相关函数，追踪从 UI 事件到网络/文件系统
效果的数据流，并生成调用图。为每一次跳转引用打包文件中的偏移量。
```

### Web 功能映射

```text
使用 REA 在我使用 <feature> 时观察 <site>。列出涉及的请求、脚本
和状态变化，然后总结该功能的工作方式，以及哪些
部分运行在客户端、哪些运行在服务器端。
```

### 网站克隆（结构与行为）

```text
使用 REA 检查 https://<site>/。恢复页面结构、客户端
路由、每个视图发起的 API 调用以及状态管理模式。
用我自己的资产和样式重建一个功能等价物，与
观察到的行为相匹配。按视图列出请求和脚本作为证据。
```

### Web 应用 API 面映射

```text
在 <web app URL> 上使用 REA（对我拥有或被允许评估的应用进行授权测试）。枚举客户端完整的 API 面：打包的 JavaScript 调用的每一个端点，
HTTP 方法、请求/响应结构、身份验证头或
令牌来源，以及在打包文件中的何处（文件 + 偏移量）发出了每个调用。
按功能对端点分组，并标记任何由客户端调用但
仅在客户端验证的端点。将代码中证实的端点与仅在
流量中见到的端点区分开来。
```

### Source map 与打包文件恢复

```text
在 <web app> 上使用 REA。检查是否有暴露的 source map（打包文件中的 .map 引用，
或对已知路径进行先 404 后 200 的探测）。如果存在 source map，重建
原始模块树，为组件/函数命名，并将恢复的
源文件映射到已发布的打包文件。如果不存在，就
手动对 <FEATURE> 的热门模块进行反压缩：重命名局部变量，将打包文件拆分为逻辑模块，并
生成一个可读的等价物。明确说明哪些名称是从
source map 中恢复的，哪些是推断的。
```

### 身份验证与令牌流分析（Web）

```text
在 <web app> 上使用 REA，从头到尾记录其身份验证流程：登录表单
提交到哪里、令牌如何存储（cookie 标志 HttpOnly/Secure/
SameSite、localStorage、IndexedDB）、客户端代码中的刷新/续期逻辑，
以及哪些请求附加了令牌以及如何附加。给出证明
每一步的打包文件偏移量。将仅在客户端执行的授权检查（没有
服务器验证的 UI 门控）标记为待通过受控请求确认的假设。
```

### Web 应用内的 WASM 模块

```text
在 <web app / .wasm module> 上使用 REA。识别生成该
WASM 的工具链（Emscripten、Rust/wasm-bindgen、Go/WASM），梳理导出的函数及其
JS 调用者，恢复线性内存布局以及任何内嵌字符串或
数据表。对于 <FEATURE>，追踪 JS→WASM 边界：跨越的参数、
返回值和副作用。引用导出索引和 JS 调用点偏移量。
```

### 浏览器扩展（MV3）审计

```text
在 <extension folder / .crx> 上使用 REA，该扩展为我拥有或已获授权审查。
枚举清单权限、service worker 和内容脚本入口点、
扩展能到达的每一个主机、内容脚本 / worker / 页面之间的消息传递通道，以及任何远程代码加载（eval、动态
脚本注入、更新端点）。将每一项能力映射到实现它的文件和
函数。区分声明的权限与观察到的
行为。
```

### PWA / service worker 离线逻辑

```text
在 <web app> 上使用 REA，恢复 service worker 的行为：按资源类别的缓存策略
（cache-first、network-first、stale-while-revalidate）、离线时持久保存哪些
数据（IndexedDB 存储及其从代码中得到的模式），以及
在连接恢复时排队的动作如何同步。展示 worker 文件和
证明每条规则的函数。
```

---
