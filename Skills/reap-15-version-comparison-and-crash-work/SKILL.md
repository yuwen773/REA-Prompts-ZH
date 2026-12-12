---
name: reap-15-version-comparison-and-crash-work
description: REA 提示词包：版本对比与崩溃处理（1 个可直接粘贴的提示词）。当通过 AI 编程代理使用 REA（rea.tools）对版本对比与崩溃处理进行逆向工程调查时使用。
---

# REAP — 15. 版本对比与崩溃处理

REAP（REA Investigation Prompts）的一部分。替换 <angle brackets> 中的所有内容；让每个请求都聚焦于一项功能。要求提供文件/函数/地址方面的证据，并将事实与假设区分开来。

### 比较两个版本

```text
如果可用，使用 compare_application_versions 工作流来比较
<application> 的 <OLD VERSION> 和 <NEW VERSION>。

识别功能变化、API 变化、依赖和权限变化，
以及可能的安全修复。

将每一项变化映射到对应的函数或文件，并解释
其影响。区分构建变化与行为变化。
```

---
