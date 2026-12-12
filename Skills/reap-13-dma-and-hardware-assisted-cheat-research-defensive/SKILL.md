---
name: reap-13-dma-and-hardware-assisted-cheat-research-defensive
description: REA 提示词包：DMA 与硬件辅助作弊研究（防御性）（4 个可直接粘贴的提示词）。当通过 AI 编程代理使用 REA（rea.tools）对 DMA 与硬件辅助作弊研究（防御性）进行逆向工程调查时使用。
---

# REAP — 13. DMA 与硬件辅助作弊研究（防御性）

REAP（REA Investigation Prompts）的一部分。替换 <angle brackets> 中的所有内容；让每个请求都聚焦于一项功能。要求提供文件/函数/地址方面的证据，并将事实与假设区分开来。

> DMA 攻击是反作弊和平台安全领域的一个真实问题。使用这些提示词来
> **研究检测机制如何运作**，并**加固你自己的产品/实验室**——
> 在你拥有的机器上、离线目标上，或经厂商授权进行。未经授权通过 PCIe 读取另一台机器的内存
> 在大多数司法管辖区都是违法的。

### DMA 内存访问在目标平台上如何工作

```text
在我的实验室中，对 <anti-cheat driver / DMA-protection firmware (e.g. Thunderbolt
security, IOMMU/VT-d config)> 使用 REA。

附上函数/地址方面的证据来解释：平台如何限制外部
PCIe 内存读取（IOMMU 映射、Thunderbolt ACL、内核 DMA 保护）、
反作弊如何枚举以发现 DMA 设备（PCIe 拓扑、BAR
区域、未知的根端口、时序异常），以及哪些检查是
关键承重的、哪些只是表面功夫。
```

### 分析 DMA 作弊工具链样本（类恶意软件风格）

```text
我有一个样本 <DMA firmware / PCILeech-style driver / user-mode reader>，
用于防御性研究。使用 REA 记录：它如何打开物理内存
（XNVIPHYSTREE 式访问、PCIe BAR 映射）、如何定位游戏进程
（PEB 遍历、页表遍历）、它读写什么，以及任何
反检测技巧（避免模式扫描、时序填充）。为每个阶段给出
带地址的函数调用链。不要对任何正在运行的
游戏使用它——仅作分析。
```

### 针对我自己产品的检测缺口分析

```text
使用 REA 评估 <my application/my anti-cheat component> 将如何应对
外部物理内存访问：存在哪些完整性检查、敏感值是否
位于可预测的内存中、服务器执行何种侧信道验证。
提出具体加固措施（值混淆、服务器端
验证、内存布局随机化），并将其映射到需要每项变更的
代码位置。
```

### FPGA/微控制器设备固件研究

```text
对我拥有的某款 PCIe/USB 设备的 <device firmware dump> 使用 REA。识别
MCU/FPGA 软核、它与主机通信的协议、它实现的内存读取
原语，以及它如何躲避主机枚举。为每一项论断展示
证据，并将任何需要运行时确认的内容标注出来。
```

---
