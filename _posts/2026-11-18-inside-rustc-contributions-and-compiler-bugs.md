---
layout: post
title: "从 rustc 贡献到编译器研究：修诊断与标准库 PR 及剖析 301 个编译器 Bug 的一线体会"
title_en: "From rustc Contributions to Compiler Research: Lessons from 86 Merged PRs and 301 Rust-Specific Compiler Bugs"
subtitle: "站在上游代码提交者与实证研究者的双重尺度上，重新理解 Rust 编译器的内部复杂度与可靠性边界"
date: 2026-11-18
topic: "Compiler Internals & Empirical Study"
topic_zh: "编译器内部机制与实证研究"
tags: ["rustc", "Compiler Bugs", "Diagnostics", "Macro Hygiene", "OOPSLA"]
description: "结合向 rust-lang/rust 提交并合入的 86 个 PR（涵盖诊断参数隔离、宏卫生性、标准库 UB 检查）与 OOPSLA 2025 对 301 个 Rust 特有编译器缺陷的实证研究，剖析 rustc 的真实工程挑战与测试盲区。"
summary: "日常开发中，人们习惯把 rustc 当作绝对正确的形式化裁判；但当你真正走进 rust-lang/rust 修改诊断框架、宏展开卫生性与标准库前置检查，并系统解剖 301 个 Rust 特有编译器缺陷后，会看到一个截然不同的工程现场。"
summary_en: "Drawing on 86 merged PRs to rust-lang/rust (diagnostic argument isolation, macro hygiene, and standard-library UB checks) and our OOPSLA 2025 study of 301 Rust-specific compiler bugs, this essay examines where rustc’s invariants come under strain and why non-crash soundness bugs challenge existing fuzzers."
---

在大多数 Rust 开发者的日常体验里，`rustc` 扮演着一个近乎全知的“形式化裁判”：代码通不过生命周期或 Trait 约束检查，说明程序写错了；一旦编译通过，似乎就可以高枕无忧。

过去两年里，我有幸从两个互补的维度切入这座庞大的系统：一方面，作为上游贡献者与 Rust Triage Team 成员，我向 [`rust-lang/rust` 提交了 109 个 PR（86 个已合入）](/open-source/)，改动横跨词法语法解析、宏卫生性（Macro Hygiene）、诊断框架、查询系统文档以及标准库 `std`；另一方面，在我们的 [OOPSLA 2025 论文](https://arxiv.org/abs/2503.23985)中，我们系统拆解了 2022 至 2024 年间报告的 **301 个 Rust 特有编译器缺陷**。

当你既在微观尺度上为一处边界条件跑 `rustc-perf`、修 UI 测试，又在宏观尺度上审视几百个击穿编译器防线的真实 Bug 时，`rustc` 就不再是一个神秘的黑盒，而是一个**在极致语言表达力、零成本抽象承诺与工程可维护性之间持续走钢丝的超大型软件工程样本**。

---

## 一、微观切片一：`Diag` 诊断框架里的共享状态污染（#142724）

外界谈起 Rust 编译器，最常称赞的是它详尽友好的报错信息。但在 `rustc` 内部，一条复杂报错并不是靠 `format!` 拼接出来的，而是由一套支持结构化派生与 Fluent 模板插值的诊断基础设施（`rustc_errors::Diag` 与 `Subdiagnostic`）驱动的。

一条主诊断（Main Diagnostic，如类型不匹配主错误）在最终发射（`emit`）之前，往往会在不同阶段陆续挂载若干子诊断（`note`、`help`、`label`、`suggestion`）。为了方便消息模板引用上下文，早期设计让主诊断与挂载到它身上的子诊断**共用同一张参数映射表（argument map）**。

这里潜伏着一个非常典型的可变共享状态缺陷：

```text
主诊断构造：set_arg("ty", "Vec<u32>")   // 主消息模板期待打印 `ty` = Vec<u32>
   │
   ├─ 挂载子诊断 Note：子结构体同样含字段 `ty`，绑定为 "&[u8]"
   │    └─ set_arg("ty", "&[u8]")      // 静默覆盖了主诊断参数表里的同名键！
   │
   └─ 最终 emit 渲染主消息：主模板读取 `ty`，打印出了错误的 "&[u8]"
```

更棘手的是，这类 Bug 不会触发编译器崩溃（ICE）。它只会让某条报错在特定分支组合下把类型名或标识符印错——如果恰好发生在国际化翻译模板或罕见的辅助 `note` 分支上，常规代码审查极难肉眼发现。

在 PR [#142724](https://github.com/rust-lang/rust/pull/142724) 与随后的精细化调整 [#143060](https://github.com/rust-lang/rust/pull/143060)（随 Rust 1.90 发布）中，我们没有采取“人工排查并重命名所有冲突字段”这种治标不治本的做法，而是从机制上重构了主子诊断的参数生命周期：

1. **快照、急切求值与作用域恢复**：在子诊断挂载与派生展开代码（`#[derive(Subdiagnostic)]`）中，先对主诊断已有的参数状态做快照保存，在子诊断自身的作用域内完成消息格式化/翻译，随后恢复被触碰的主诊断同名参数，同时保留主消息明确依赖的新增上下文。
2. **植入运行时不变量断言**：在 `Diag::set_arg` 路径上增加同名异值覆盖检查——一旦未来有人手写诊断代码绕过派生宏、试图用不同值静默覆盖已存在的同名参数，编译器测试阶段就会直接捕获违规。
3. **沉淀为上游开发规范**：机制合入后，我在 `rustc-dev-guide` 的 [#2480](https://github.com/rust-lang/rustc-dev-guide/pull/2480) 中专门补充了 *Arguments Sharing and Isolation* 一节，把主子诊断之间的参数隔离边界写成明确的贡献者契约。

这个切片非常直观地体现了大型编译器的工程现实：**当代码库膨胀到数百万行、由数百名贡献者并行演化时，任何依赖“调用者自觉不重名”的隐式约定都会被打破，唯一可靠的防线是把不变量编码进基础设施的类型与断言里**。

---

## 二、微观切片二：在“病态中间态”与宏卫生性边界上做逆向推理

写编译器诊断与写普通业务代码有一个根本差异：普通代码处理的是满足前置约束的合法输入，而**诊断逻辑被唤醒的前提，恰恰是用户的源程序已经坏掉了**——括号可能没闭合、路径里混进了非法命名参数、某个泛型参数还是未收敛的类型推导变量（inference variable），或者错误发生在一层层嵌套的过程宏展开深处。

在这样的“残缺状态”上猜测用户意图并给出机器可自动应用的修复建议（Machine-Applicable Suggestion，`cargo fix` 会直接改写用户源码），稍有不慎就会产出破坏代码的“馊主意”。回顾我合入 `rustc` 的几十个前端与诊断 PR，最容易翻车的重灾区集中在两条边界上：

### 1. 宏展开（Macro Expansion）与源码归属边界

Rust 的每个语法片段都携带一个 `Span`，记录它来自哪段源码以及经历了怎样的宏展开链（`SyntaxContext` / `ExpnData`）。一段在普通手写代码里完全正确的修复建议，一旦落进宏展开内部就会失真：

- **修复位置错指进宏定义体**：例如当借用检查或类型检查发现可以通过调用 `.clone()` 解决问题时，如果直接对报错表达式的当前 `Span` 生成建议，编译器可能会指着第三方库宏内部的一行展开代码让用户去加 `.clone()`。在 [#142569](https://github.com/rust-lang/rust/pull/142569) 中，我们将建议锚点回溯到了用户真正手写的调用侧代码；类似地，在外部宏展开中必须抑制“交换 `==` 左右操作数”（[#144266](https://github.com/rust-lang/rust/pull/144266)）、“删除多余分号”（[#142631](https://github.com/rust-lang/rust/pull/142631)）以及“替换相容枚举变体”（[#142611](https://github.com/rust-lang/rust/pull/142611)）等改写建议。
- **把 `Span` 回溯语义抽象成干净的原语**：在排查这类问题时，我发现编译器各处原本散落着对 `find_oldest_ancestor_in_same_ctxt` 等旧方法的调用，但调用者真正想问的其实是“这段代码是不是来自宏？”或“是不是来自外部 crate 的宏？”。为此，我们在 [#144268](https://github.com/rust-lang/rust/pull/144268) 中提炼了语义明确的 `find_ancestor_not_from_macro` 与 `find_ancestor_not_from_extern_macro`；进一步在宏卫生性子系统中，通过 [#144439](https://github.com/rust-lang/rust/pull/144439) 引入 `ModernIdent` 统一了声明宏 2.0（Macro 2.0）的标识符相等性与哈希卫生性处理，并在 [#144385](https://github.com/rust-lang/rust/pull/144385) 中对卫生性热路径做了内联优化。

### 2. 类型推导未完成与控制流归因偏差

另一类高频误判源于**在过早或过局部的视角下做推断**：

- **把“尚未解析”当成“类型不匹配”**：在 [#145361](https://github.com/rust-lang/rust/pull/145361) 中，当期望类型与实际类型其实是同一个代数数据类型（ADT），仅仅因为其中一个枚举变体写错而处于未解析状态时，旧逻辑会误以为需要做外层类型包装并给出荒谬的包裹建议。
- **查询系统（Query System）的上下文误用**：在 [#145642](https://github.com/rust-lang/rust/pull/145642) 中，编译器在证明局部 trait 的 `where` 子句约束时，不恰当地触发了针对 ADT 类型的 `effective_visibilities` 查询，导致可见性计算与 trait 证明耦合出错。
- **借用错误解释中的控制流错位**：在 [#164424](https://github.com/rust-lang/rust/pull/164424) 中，面对嵌套循环引发的借用冲突，借用错误解释器在向用户指出“哪一层循环导致了上一轮迭代的借用延续到下一轮”时，可能抓错外层或内层无关循环。只有精确核对借用区域（region）横跨的循环回边，才能指向真正的根因循环。

---

## 三、微观切片三：给标准库 `Vec` 的热路径加上安全护栏（#143877）

除了编译器本身，向 Rust 标准库（`core` / `alloc` / `std`）贡献代码则是另一种截然不同的工程体验：每一行改动都会被全球所有 Rust 程序继承，因此对**语义精确性**与**零性能退化**的要求近乎苛刻。

在 PR [#143877](https://github.com/rust-lang/rust/pull/143877)（同样随 Rust 1.90 发布）中，我为 `std::vec::Vec` 的多个核心 `unsafe` 接口——包括 `Vec::set_len`、`Vec::from_raw_parts_in` 等——补齐了基于 `ub_checks` 的可选运行时未定义行为前置条件检查。

以最常被误用的 `Vec::set_len(new_len)` 为例，它的安全契约要求 `new_len <= capacity()`（以及新扩展区间的元素已完成初始化）。虽然静态类型检查无法拦住传入过大 `new_len` 的 `unsafe` 调用者，但在标准库开启 UB 检查的构建模式（如调试校验构建或特定验证套件）下，内嵌的前置断言可以在越界发生的当场直接终止并报错。

让这样一个改动顺利合入上游，需要跨过三道关卡：

1. **前置条件不能比语言规范更严**：例如在处理零大小类型（ZST）或容量为 0 的空 `Vec` 裸指针（如 `NonNull::dangling()`）时，断言条件必须与 `RawVec` 的分配器语义完全对齐，绝不能误杀合法的底层惯用法。
2. **覆盖跨类型委托链路**：标准库中的 `String` 底层复用了 `Vec<u8>`。编写 `run-fail` 测试用例时，不仅要验证直接对 `Vec` 的违规调用能被精确捕获，还要覆盖经由 `String` 暴露的 `unsafe` 构造方法委托到底层 `Vec` 的路径。
3. **通过 `rustc-perf` 性能门禁**：`Vec::set_len` 处于无数底层代码和编译器自身构建流程的最热路径上。PR 在合并前必须触发完整的 `rustc-perf` 基准测试，验证在默认发布配置下不会引入额外的分支膨胀或编译耗时回退。

---

## 四、拉远镜头：301 个 Rust 特有编译器缺陷揭示了什么？

如果说修单个 PR 像是拿着放大镜做外科手术，那么我们在 OOPSLA 2025 发表的实证研究（[*An Empirical Study of Rust-Specific Bugs in the rustc Compiler*](https://arxiv.org/abs/2503.23985)）则是给 `rustc` 拍了一张历时三年的全身 CT。

我们系统收集并分析了 2022 至 2024 年间修复与确认的 **301 个与 Rust 特有语言机制直接相关的 `rustc` 缺陷**（剔除了与前端语言无关的纯 LLVM 后端通用错误）。把研究结论与一线开发体感对照起来看，有三个非常值得深思的发现：

### 1. 缺陷密度最高的地方，恰恰是“特性正交组合”的接缝处

与 C/C++ 编译器大量缺陷集中在指令选择、别名分析或循环向量化等中后端优化阶段不同，Rust 特有编译器 Bug 高度聚集在四个语义密集区：

- **高级类型系统与 Trait 求解器**：关联类型投影与归一化（Projection & Normalization）、泛型关联类型（GATs）、高阶生命周期约束（HRTB `for<'a>`）以及孤儿规则/特化（Specialization）边界。单一特性往往经过了充分设计，但当“GAT + 生命周期省略 + 跨 crate 关联类型归一化”同时出现在一段不到 30 行的代码里时，旧求解器的缓存或递归深度假设就极易被击穿。
- **生命周期与借用模型（Region & Borrow Checking）**：特别是在隐式静态提升（Constant/Static Promotion）、闭包精确捕获（Precise Capturing）与异步状态机跨 `await` 点借用分析的交互处。
- **HIR 到 MIR 的降级与转换（Lowering & MIR Passes）**：把高级语法糖（模式匹配穷尽性、解构赋值、临时变量生命周期延长规则）翻译成显式 `StorageLive` / `Drop` 控制流图的过程中，一旦临时变量的析构作用域算错半步，就会埋下代码生成错误或借用漏检。
- **Unstable 特性与稳定核心机制的碰撞**：大量 ICE 与健全性边界问题由尚未稳定的 nightly 特性（如 `generic_const_exprs`、早期 `impl_trait_in_assoc_type` 等）与核心检查阶段耦合触发——这也解释了为什么 Rust 语言团队对推进新特性稳定化始终保持极度克制，并持续推进新一代 Trait 求解器（`-Znext-solver`）的重构。

### 2. 比 ICE 更危险的，是静默放行的非崩溃错误

提到编译器 Bug，很多人第一反应是 **ICE（Internal Compiler Error）**——编译器内部 `delay_span_bug` 或断言失败直接 panic。ICE 固然影响开发体验，但它在安全意义上其实是“温和”的：编译器发现自己的内部不变量对不上了，选择拒绝继续生成二进制文件。

在这 301 个缺陷中，真正令人警觉的是**非崩溃型缺陷（Non-Crash Bugs）**：

- **健全性漏洞（Soundness Holes）**：一段完全没有写 `unsafe` 的纯 Safe Rust 代码，利用生命周期协变/逆变推导漏洞或 Trait 关联类型证明漏洞，凭空把短生命周期引用延长成了 `'static`，实现了纯 Safe 代码里的 Use-After-Free 或类型混淆（`transmute`）。
- **错误编译（Miscompilation）**：MIR 优化 pass 或单态化（Monomorphization）阶段错误擦除了必要的写入或改变了析构顺序，导致运行结果与语言语义不符。
- **误拒合法程序与误导性诊断**：编译器错误拒绝了本应合法的泛型约束组合，或在错误位置报出前后矛盾的生命周期提示。

### 3. 现有编译器模糊测试工具面临的双重瓶颈

研究同时揭示了当前编译器测试工具在面对 `rustc` 时的明显短板：

1. **高语义门槛阻断随机生成**：传统面向 C 语言的随机程序生成器（如 Csmith 路线）很容易生成语法合法的算术与指针代码直达优化器；但在 Rust 中，随机拼装出的 AST 十有八九在名称解析、Trait 约束求解或借用检查第一关就被合法拦截了，根本摸不到 MIR 优化或深层生命周期交互的深水区。真实触发 Bug 的测试用例往往极其短小精悍，却包含精巧的高阶 Trait 或生命周期自洽结构。
2. **非崩溃错误缺乏自动预言机（Test Oracle）**：跑模糊测试抓 ICE 很容易，因为崩溃本身就是信号；但要想自动判断“一段违背借用规则的复杂泛型代码是不是被 `rustc` 错误放行了”，或者“某条诊断建议应用后是不是改变了原意”，现有工具仍然缺乏低成本、高精度的判定预言机。

---

## 五、工程与研究的双向正反馈

回看这段同时浸泡在开源社区与学术研究里的经历，我最大的体会是：**一流的程序分析研究与一线的编译器工程，本质上是在同一条河流的上下游解决同一个问题**。

如果没有亲手改过 `rustc` 的解析器、宏卫生性、查询系统与 MIR 相关模块，在设计静态分析工具（如 [FRIES](/publications/) 和 [Reaper](/publications/)）时，很容易停留在纸面上的理想化语法子集，低估隐式 `Drop` 展开、单态化膨胀、Cargo 条件编译特性（feature gates）以及跨 crate 内联对分析精度的真实冲击；反过来，作为 Triage Team 成员参与日常仓库协作——哪怕只是在 [`triagebot`](https://github.com/rust-lang/triagebot) 中实现自动定位 PR 落后上游的分叉基点提交（[#2009](https://github.com/rust-lang/triagebot/pull/2009)）并消除重复提醒（[#2148](https://github.com/rust-lang/triagebot/pull/2148)）——也能让你直观看到成百上千个真实 issue 是如何进入社区、被最小化复现（MCVE）、定位根因并最终转化为回归测试的。

而学术训练带来的收益同样直接：当你习惯了从“状态空间与不变量边界”而不是“打补丁让眼前用例通过”的角度思考问题时，面对 `#142724` 这样的诊断参数污染或 `#143877` 这样的标准库契约问题，你自然会去寻找能一劳永逸封死同类错误的机制化解法。

编译器从来不是神坛上的静态法典。理解它如何在复杂的类型与生命周期迷宫中维持不变量、又会在哪些边界上失手，无论是对写好底层系统代码，还是构建下一代软件可靠性工具，都是最扎实的起点。
