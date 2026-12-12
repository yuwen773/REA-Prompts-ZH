---
name: reap-07-firmware-and-embedded
description: REA 提示包：固件与嵌入式（3 条可直接粘贴的提示）。当通过 AI 编程代理使用 REA (rea.tools) 进行固件与嵌入式的逆向工程调查时使用。
---

# REAP — 7. 固件与嵌入式

REAP（REA Investigation Prompts）的一部分。请替换 <angle brackets> 中的全部内容；让每个请求聚焦于一个功能。要求提供文件/函数/地址方面的证据，并将事实与假设区分开来。

### 固件镜像分诊

```text
使用 REA 分析 <firmware image / bin / img>。

确定容器格式，提取分区/文件系统（JFFS2、SquashFS、UBI、cramfs……），将每个区域映射到架构和加载地址，定位内核和 rootfs，并列出启动项、初始化脚本和服务。

展示偏移量、熵观察结果以及每个论断的证据。从静态分析开始；不要刷写或运行任何东西。
```

### MCU / IoT 二进制分析

```text
对面向 <ARM Cortex-M / MIPS / AVR / ESP32> 目标的 <firmware blob> 使用 REA。

找到向量表和复位处理程序，从字面量池和外设基址重建内存映射，根据符号/字符串指纹识别 RTOS（FreeRTOS、Zephyr……），并映射带函数地址的主任务循环和外设驱动（UART、SPI、I2C、无线协议栈）。
```

### 嵌入式协议与更新机制

```text
对 <firmware> 使用 REA，以恢复：网络栈的使用情况（硬编码 IP、DNS、MQTT/HTTP 端点、端口）、OTA 更新路径（下载 URL、签名校验、闪存写入）以及凭据材料（密钥、默认密码、调试令牌）。对于每项发现，给出函数/地址，并说明该行为是已通过静态分析确认，还是仍属假设。
```

---

