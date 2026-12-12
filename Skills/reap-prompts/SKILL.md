---
name: reap-prompts
description: REAP 主索引：为 AI 编程智能体做逆向工程而精选的 REA 提示词（原生二进制、Go/Rust 源码恢复、Web/Electron、游戏、固件、Android、内核、恶意软件、反作弊、保护壳、克隆）。当让智能体做逆向工程工作时使用。
---

# REAP — REA 调查提示词（技能索引）

这是一个为 [REA](https://rea.tools/) 精选的提示词集合——REA 是让你的人工智能编程智能体检查软件如何工作的工具集。下面每个包都是本目录中的一个同级技能文件夹；加载与目标匹配的那个，粘贴提示词并替换 <angle brackets>。

> 请负责任地使用。只分析你拥有的或明确被授权测试的软件。反作弊、DMA、DRM、内核和漏洞包用于安全研究、互操作性、CTF、漏洞赏金以及测试你自己的软件。

| 技能 | 章节 | 提示词数 |
|---|---|---|
| `reap-00-install-and-verify` | 0. 安装与验证 | 0 |
| `reap-01-getting-started` | 1. 快速入门 | 2 |
| `reap-02-feature-tracing-any-program` | 2. 功能追踪（任意程序） | 3 |
| `reap-03-native-binary-exploration` | 3. 原生二进制探索 | 5 |
| `reap-04-software-and-feature-cloning` | 4. 软件与功能克隆 | 4 |
| `reap-05-games` | 5. 游戏 | 4 |
| `reap-06-game-portability-to-wasm` | 6. 游戏向 WASM 的可移植性 | 3 |
| `reap-07-firmware-and-embedded` | 7. 固件与嵌入式 | 3 |
| `reap-08-android` | 8. Android | 4 |
| `reap-09-kernel-analysis` | 9. 内核分析 | 3 |
| `reap-10-vulnerability-research` | 10. 漏洞研究 | 5 |
| `reap-11-electron-and-javascript` | 11. Electron 与 JavaScript | 11 |
| `reap-12-anti-cheat-and-protection-research` | 12. 反作弊与保护研究 | 4 |
| `reap-13-dma-and-hardware-assisted-cheat-research-defensive` | 13. DMA 与硬件辅助作弊研究（防御性） | 4 |
| `reap-14-software-cracking-research` | 14. 软件破解研究 | 3 |
| `reap-15-version-comparison-and-crash-work` | 15. 版本比较与崩溃处理 | 1 |
| `reap-16-long-running-investigations` | 16. 长时间运行的调查 | 1 |
| `reap-17-malware-analysis` | 17. 恶意软件分析 | 8 |
| `reap-18-advanced-binary-exploration-and-deobfuscation` | 18. 高级二进制探索与去混淆 | 8 |
| `reap-19-kernel-and-driver-exploitation-research` | 19. 内核与驱动漏洞利用研究 | 7 |
| `reap-20-advanced-software-cloning-and-feature-reconstruction` | 20. 高级软件克隆与功能重建 | 5 |
| `reap-21-protector-and-obfuscator-research` | 21. 加壳与混淆研究 | 7 |
| `reap-22-go-and-rust-binary-source-recovery` | 22. Go 与 Rust 二进制源码恢复 | 7 |
| `reap-prompt-writing-tips` | 提示词编写技巧（这些为什么有效） | 0 |
| `reap-wildcard` | 通配提示词（从这里开始） | 0 |

## 通配提示词（从这里开始）

```text
使用 REA 了解 <FEATURE> 在 <PATH TO APPLICATION> 中是如何工作的。

首先检查实际有哪些工具可用。从静态分析开始，并将该功能向下追踪到负责的函数。

为每个结论呈现证据，将事实与假设区分开来，并记录其局限性。最后，生成一份行为规范，并提出验证它的测试。
```

## 提示词编写技巧（这些为什么有效）

1. **每条提示词只针对一个功能。** 宽泛的“解释整个应用”式问题只会返回浅层的地图；而窄范围的问题会返回调用链和地址。
2. **要求证据。** 这里的每条提示词都要求引用文件/函数/地址——这样可以阻止智能体编造内容。
3. **区分事实 / 推断 / 未知。** 三桶格式让假设保持诚实。
4. **静态优先。** 说出“不要执行应用程序”，直到你真正需要运行时观察为止。
5. **以交付物结尾。** SPEC.md、一个读取器脚本、一份移植计划、一次最小重建——具体的工件会迫使智能体验证自己的主张。
6. **把范围明确说出来。** “我拥有的实验机器”、“离线单人模式”、“只做记录，不做绕过”——这种框定能让结果可用于研究和报告。
