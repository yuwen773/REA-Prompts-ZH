---
name: reap-06-game-portability-to-wasm
description: REA 提示包：游戏向 WASM 的可移植性（3 条可直接粘贴的提示）。当通过 AI 编程代理使用 REA (rea.tools) 进行游戏向 wasm 可移植性的逆向工程调查时使用。
---

# REAP — 6. 游戏向 WASM 的可移植性

REAP（REA Investigation Prompts）的一部分。请替换 <angle brackets> 中的全部内容；让每个请求聚焦于一个功能。要求提供文件/函数/地址方面的证据，并将事实与假设区分开来。

### 将原生游戏移植到浏览器

```text
使用 REA 分析 <game executable/source>，将其作为 WASM 的可移植性目标。

绘制以下内容的地图：主循环和帧节奏、渲染后端（OpenGL/DirectX/SDL/Vulkan 调用）、文件系统和存档路径、线程模型、音频输出、输入处理，以及任何平台特定 API 或内联汇编。

对于每一项，分类为：原样即可移植 / 需要兼容层 / 必须重写。引用证明每项分类的函数和调用点。
```

### 制定移植计划

```text
基于 REA 对 <game> 的发现，制定一份 WASM 移植计划：
- 工具链选择（Emscripten 或手动重新编译）以及所需的兼容层（GL→WebGL、SDL→SDL2-compat、pthreads→SharedArrayBuffer/threads）；
- 需要编译的最小源码模块集合；
- 存档如何迁移到 IndexedDB，以及资产如何转为 fetch/流式加载；
- 在原生代码中发现的性能风险（每帧分配、忙循环、64 位假设），并附上函数证据；
- 一份以可玩的 index.html 为终点的里程碑列表。
```

### 先移植逻辑核心（无头模式）

```text
使用 REA 将 <game> 的纯模拟逻辑（物理、AI、规则）从渲染和操作系统调用中分离出来。通过证据提取确切的规则，然后用编译为 WASM 的 C/Rust 实现该逻辑核心，并配有一个测试框架，用于重放录制的输入并将状态哈希与原版行为进行比较。
```

---

