---
name: reap-09-kernel-analysis
description: REA 提示词包：内核分析（3 个可直接粘贴的提示词）。当通过 AI 编程代理使用 REA（rea.tools）对内核分析进行逆向工程调查时使用。
---

# REAP — 9. 内核分析

REAP（REA Investigation Prompts）的一部分。替换 <angle brackets> 中的所有内容；让每个请求都聚焦于一项功能。要求提供文件/函数/地址方面的证据，并将事实与假设区分开来。

### 驱动检查（Windows / Linux）

```text
在 <driver binary: .sys / .ko> 上使用 REA。

识别其格式和目标 OS 版本、入口/初始化例程、设备
对象与驱动分发表、每一个 IOCTL 代码及其输入/输出
缓冲区验证、它注册的回调/通知，以及它在自身分配范围之外
读取或写入的内存。

将每项发现都对应到函数/地址证据。仅做静态分析——不要
加载该驱动。
```

### IOCTL 攻击面枚举

```text
在 <driver> 上使用 REA。枚举所有被处理的控制代码，并对每一个：
处理函数、它如何验证输入/输出缓冲区（探测方法、
大小检查、IRQL 假设），以及任何带攻击者控制长度的
copy_to_user/copy_from_user 或 memcpy。按风险对处理函数排序，并
为该排序提供证据。
```

### 内核子系统 / 系统调用行为

```text
在 <kernel binary or module> 上使用 REA，解释 <subsystem/syscall>
如何处理 <input>。从系统调用/分发入口追踪到解析
函数，展示边界检查（或其缺失情况）、填充的数据结构
以及错误路径。为每一步引用地址。
```

---
