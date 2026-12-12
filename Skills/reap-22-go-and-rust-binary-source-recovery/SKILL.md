---
name: reap-22-go-and-rust-binary-source-recovery
description: REA 提示词包：Go 与 Rust 二进制源码恢复（7 个可直接粘贴的提示词）。当通过 AI 编程智能体使用 REA (rea.tools) 对 Go 与 Rust 二进制源码恢复开展逆向工程调查时使用。
---

# REAP — 22. Go & Rust 二进制源码恢复

本内容是 REAP（REA 调查提示词）的一部分。请替换 <angle brackets> 中的所有内容；让每个请求都聚焦于一个功能。要求提供文件/函数/地址方面的证据，并将事实与假设区分开来。

> Go 和 Rust 会在其二进制中携带丰富的元数据（Go：pclntab、moduledata、完整的类型/goroutine 运行时；Rust：panic 字符串、`core::` 符号、crate 名称、单态化后的函数名）。这里的“恢复”指的是重建*结构和逻辑*——可读的伪代码、包/模块布局、类型定义——而不是字面上的原始 `.go`/`.rs` 文件。要在报告中如实说明这一点。范围：你拥有或被授权分析的二进制。

### Go 二进制：符号与包映射

```text
对 <Go binary (.exe or Linux ELF) built with Golang> 使用 REA。

从 pclntab / moduledata 中恢复包布局：每个函数符号及其完整包路径（main.*、vendor/*、依赖模块）、Go 版本和构建 ID，以及二进制中内嵌的依赖列表。将 main.main 和 main.init 映射到它们的调用图。交付一棵包树，附每个包的函数数量以及证明每个符号的地址。
```

### Go 二进制：函数级逻辑恢复

```text
对 <Go binary> 使用 REA。对于 <package or main> 包中实现 <FEATURE> 的函数，生成可读的伪代码：恢复 Go 调用约定（基于栈的参数、ABIInternal 寄存器）、映射 defer/panic 处理、goroutine/channel 操作（runtime.chanrecv/chansend 调用点）以及接口分派（itab/iface 调用）。根据参数加载和返回存储重建每个函数的签名。为每组恢复出的语句引用地址范围；将已确认的逻辑与推断区分开来。
```

### Go 二进制：类型与结构体重建

```text
对 <Go binary> 使用 REA。遍历从 <FEATURE> 的代码路径可达的 Go 类型元数据（runtime.types / itab 表），并重建结构体定义：根据每个字段被访问的方式得出字段偏移、宽度和可能的类型，以及从 itab 得出的接口方法集。输出 Go 风格的类型声明，并为每个字段附一条引用证明它的元数据地址的注释。注明 GC 位图或填充使某个字段不确定的地方。
```

### Rust 二进制：crate 与符号映射

```text
对 <Rust binary (.exe or Linux ELF)> 使用 REA。从内嵌的元数据和 panic 字符串中识别 Rust 版本和构建配置（debug 还是 release：是否存在 panic-location 字符串、`core::fmt` 垫片）。从符号路径和 panic 位置（`#[track_caller]` 字符串中泄漏的文件路径）枚举 crate 名称，把单态化的泛型映射回它们的泛型父级，并生成一棵 crate/模块树，附证明每个条目的地址。
```

### Rust 二进制：考虑 trait 分派的逻辑恢复

```text
对 <Rust binary> 使用 REA。对于实现 <FEATURE> 的函数，生成可读的伪代码，并考虑到 Rust 的惯用写法：Result/Option 传播（基于判别式的分支模式）、drop glue 与所有权转移、基于 vtable 的 trait 对象分派（在其数据地址恢复 vtable 并为每个槽位命名）、迭代器适配器（内联的循环状态机），以及作为字符串锚点的 panic/fmt 调用点。在符号尚存的地方，从 Itanium/mangling 重建签名；在已被剥离的地方，根据寄存器用法推断。为每项主张引用地址，并将推断出的名称标记为假设。
```

### 已剥离的 Go/Rust 二进制：元数据优先的分诊

```text
对 <stripped Go or Rust binary> 使用 REA。在接触代码之前，先提取在剥离后仍然保留的内容：即使经过 `strip`/`-ldflags -s -w`，Go pclntab 仍然能提供完整的函数名和行表（通过运行时指针定位该表并重建符号表）；Rust 的 panic 字符串和文件路径仍然能指明 crate 和源文件。根据存在的任一元数据重建函数名 → 地址映射，然后从恢复出的名称开始进行 <FEATURE> 追踪。准确报告你找到了哪些元数据，以及哪些内容已不可恢复地丢失了。
```

### 二进制到源码的保真度报告

```text
基于针对 <Go/Rust binary> 的 REA 发现，编写一份 RECOVERY_REPORT.md：对于每个恢复出的模块，说明其重建是 (a) 符号精确（名称来自元数据）、(b) 结构精确（类型/字段由访问偏移证明），还是 (c) 仅行为（带有推断名称的伪代码）。包含重建出的源码树布局、每个文件的置信度，以及每项分类背后的证据地址。不要把推断出的代码呈现为原始源码。
```

---
