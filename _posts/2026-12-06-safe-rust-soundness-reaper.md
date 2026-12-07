---
layout: post
title: "Safe Rust 的健全性边界：从 Reaper 静态分析与 RustSec 漏洞看 unsafe 封装陷阱"
title_en: "The Soundness Boundary of Safe Rust: Unsafe Encapsulation Pitfalls Seen Through Reaper and RustSec Advisories"
subtitle: "当编译器把证明义务移交给库作者，安全抽象是如何在所有权、生命周期与内存布局的交界处失效的"
date: 2026-12-06
topic: "Rust Soundness & Static Analysis"
topic_zh: "Rust 健全性与静态分析"
tags: ["Unsafe Rust", "Soundness", "MIR", "Abstract Interpretation", "RustSec"]
description: "结合 Reaper 三域 MIR 静态分析与 83 个生态 crate 中的真实健全性漏洞，剖析 Safe Rust 抽象在所有权转移、生命周期解耦与内存布局假设上的常见失效机制。"
summary: "公开的 Safe API 承诺无论调用者传入何种合法类型输入、以何种顺序调用或在何处触发析构，都不会产生未定义行为。本文结合 Reaper 的流敏感 MIR 三域抽象解释与我们在生态中披露的多起 RustSec 漏洞，拆解 unsafe 封装最常失守的三类边界。"
summary_en: "A public safe API promises zero undefined behavior under arbitrary well-typed inputs, call sequences, and unwind paths. Combining Reaper’s flow-sensitive three-domain MIR static analysis with real-world RustSec advisories we disclosed, this essay dissects how unsafe abstractions fail across ownership transfer, lifetime decoupling, and memory layout."
---

在讨论 Rust 的内存安全时，一个经常被简化的叙事是“只要不写 `unsafe`，程序就不会有内存安全漏洞”。这句话成立的前提，是底层标准库与第三方依赖库中所有的**安全抽象（Safe Abstraction）**都严格履行了健全性（Soundness）契约。

一旦进入真实的系统软件生态——自定义容器、零拷贝解析器、对象池、侵入式数据结构、异步运行时或跨语言 FFI 绑定——`unsafe` 几乎不可避免。此时，`unsafe` 关键字并不是简单地“关闭编译器检查”，而是把原本由编译器机械完成的**安全性证明义务（Proof Obligation）**转移给了库作者。

在构建静态分析工具 **Reaper** 并对 Rust 生态做大规模扫描的过程中，我们在 83 个 crates 中定位了 114 个此前未知的健全性缺陷，其中多项已由 [RustSec 发布正式安全公告](/vulnerabilities/)。回看这些真实缺陷会发现：绝大多数问题并不是因为作者不知道裸指针危险，而是因为 **Safe API 暴露给外部调用者的状态空间，远比作者在单测里设想的正常路径大得多**。

---

## 一、什么是 Safe API 的健全性（Soundness）契约？

在类型系统与程序语言语义中，模块边界的健全性有一条非常锋利的判定标准：

> **健全性边界**：对于一个未标记 `unsafe` 的公开函数（或方法序列），无论外部调用者在纯 Safe Rust 中传入什么满足类型约束的实参、以什么顺序组合调用公开 API、甚至在任意回调或算术点触发 panic 展开（unwind），执行过程都**绝对不能触发未定义行为（Undefined Behavior, UB）**，也不能构造出破坏语言安全不变量的值逃逸回 Safe 世界。

这条定义有两个经常被库作者混淆的推论：

1. **文档注释不能替代类型签名**。如果一个函数在文档里写着“调用者必须保证下标 `idx < self.len()`”，但函数签名仍然是普通的 `pub fn get(&self, idx: usize) -> &T`，内部直接对裸指针做偏移解引用，那么它就是 **unsound** 的。只要未标 `unsafe fn`，Safe 代码就有权传入 `usize::MAX`。
2. **不立刻崩溃不等于没有 UB**。向 Safe 调用者返回一个未对齐的 `&u64`、两个指向同一内存的 `&mut T`、或者一个指向未初始化字节的 `&str`，哪怕当前指令没有触发段错误，也已经破坏了 `rustc` 传给 LLVM 的元数据假设（如 `noalias`、`dereferenceable`、`align`、`noundef`）。后续优化器随时可能据此删除分支或重排读写。

早先在做 **FRIES**（ISSTA 2024）时，我们通过从生态客户端 MIR 中挖掘 API 依赖关系来合成模糊测试目标，在 20 个流行库上找出了 84 个未知缺陷。但模糊测试擅长打穿的是算术溢出、切片越界 panic 和逻辑断言失败；面对隐藏在复杂析构路径、隐式别名或跨 API 状态耦合里的 `unsafe` 健全性问题，动态执行受限于输入生成与客户端覆盖率，很难系统性地把它们翻出来。这直接促使我们转向编译器中间表示上的静态分析。

---

## 二、为什么必须在 MIR 上做“三域联合”静态分析？

分析 Rust 的 `unsafe` 封装，选对中间表示（IR）几乎决定了一半的上限：

- **源码 AST / HIR 太高**：隐式自动解引用（autoderef）、生命周期语法糖尚未完全摊开，更关键的是，**隐式 `Drop` 调用与 panic 展开路径（unwind edges）还没有显式化**。而大量健全性漏洞恰恰引爆在函数退出或异常展开的自动析构阶段。
- **LLVM IR 太低**：Rust 特有的借用区分（共享引用 `&T` 与独占可变引用 `&mut T`）、类型级布局约束以及构造/析构边界在降级后大量丢失，很难把底层指针错误还原成“是否逃逸出公开 Safe API 边界”的语义判断。

`rustc` 的 **MIR（Mid-level Intermediate Representation）** 恰好处于黄金切面：它是一个显式的控制流图（CFG），所有局部变量的存活区间由 `StorageLive` / `StorageDead` 标定，正常析构与栈展开分别体现为 `Drop` terminator 的 `target` 与 `unwind` 分支，而结构体字段、切片下标与裸指针解引用统一表示为 `Place` 与投影链（`ProjectionElem`）。

即便站在 MIR 上，单一维度的静态分析依然不够。这也是我们在 **Reaper** 中设计**流敏感三域抽象解释（Three-Domain Abstract Interpretation）**的核心原因——`unsafe` 代码里的错误往往横跨三个彼此耦合的维度：

| 抽象域 | 追踪的核心问题 | 典型失守后果 |
| :--- | :--- | :--- |
| **所有权域（Ownership）** | 哪一个绑定或容器槽位在逻辑上持有释放权？正常返回与 unwind 分支各自释放了谁？ | Double Free、借用内存被误释放、转移后残留拥有者 |
| **对象有效性域（Object Validity）** | 指针指向的分配是否仍存活？是否非空？对应字节是否已初始化？是否违反 `&mut` 独占性？ | Use-After-Free、空指针解引用、读取未初始化内存、别名违规 |
| **内存布局域（Memory Layout）** | 分配块的字节容量是多少？偏移算术是否溢出或越界？目标类型对齐与分配器是否匹配？ | 缓冲区越界读写、未对齐引用、跨分配器释放错配 |

如果只做指针别名/生命周期分析而不追踪内存布局，就看不出“把 `&[u8]` 强转为 `&[u64]`”时的对齐违规与长度截断错误；反过来，只做区间边界检查而不追踪所有权转移，就会漏掉 `ptr::read` 之后原容器在 `Drop` 时二次释放同一块堆内存的缺陷。

此外，Reaper 不只检查函数体内部的**指令级 UB**（例如在 `unsafe` 块内直接解引用越界裸指针），还会在公开 Safe API 的返回点与可变出参上做**边界契约检查**：一旦发现未受控的悬垂引用、重叠可变借用、未对齐指针或长度失配的容器越过模块边界返回给 Safe 调用者，即判定为安全抽象破损。在包含 46 个已知 RustSec 漏洞（53 个真实缺陷）的基准集上，这套设计检出了 32 个漏洞（召回率 69.6%，告警级精确率 51.6%），并在生态扫描中发现了大量真实问题。

下面结合我们在生态扫描中实际报告并公开的案例，拆解 `unsafe` 封装最常踩中的三类结构性陷阱。

---

## 三、陷阱一：所有权错位与隐式析构路径上的二次释放

在 Safe Rust 中，值要么被移动（move），要么被借用（borrow），编译器保证同一份堆资源有且仅有一个负责析构的所有者。但一旦用上 `ptr::read`、`Box::from_raw` 或 `Vec::from_raw_parts`，**比特位的复制与逻辑所有权的转移就被强行拆开了**。

最典型的一类漏洞，是作者在正常逻辑里用 `ptr::read` 把元素“拿”出来返回给调用者，却忘了原容器本身仍然认为自己持有该槽位的所有权：

```rust
pub struct OneShot<T> {
    slot: *mut T,
    filled: bool,
}

impl<T> OneShot<T> {
    // 公开的 Safe API：取出内部元素
    pub fn take(&mut self) -> Option<T> {
        if !self.filled {
            return None;
        }
        // 隐患：按位读出 T 交还给调用者，但若未先更新状态或妥善隔离 Drop，
        // 一旦后续逻辑提前返回、panic，或容器自身析构条件写错，就会触发二次释放
        let val = unsafe { core::ptr::read(self.slot) };
        Some(val)
    }
}

impl<T> Drop for OneShot<T> {
    fn drop(&mut self) {
        if self.filled {
            unsafe { core::ptr::drop_in_place(self.slot) };
        }
    }
}
```

当 `T` 是 `String` 或 `Vec<u8>` 这类带有非平凡 `Drop`（drop glue）的类型时，调用者拿到返回的 `T` 会在作用域结束时释放一次堆内存，而 `OneShot::drop` 又会对同一地址执行 `drop_in_place`，构成经典的 **Double Free**。

在真实生态中，这一模式的变体频繁出现：

- **容器与迭代器的所有权竞态**：在映射库 `emap`（[RUSTSEC-2026-0128](https://rustsec.org/advisories/RUSTSEC-2026-0128.html)，[#168](https://github.com/yegor256/emap/issues/168)）中，其键迭代器在消费过程中释放了实际上仍由底层 map 持有的值；而在一次性容器 `ach`（[#1](https://github.com/rise0chen/ach/issues/1)，已在 `175753a` 修复）与位操作库 `bitchomp`（[RUSTSEC-2026-0131](https://rustsec.org/advisories/RUSTSEC-2026-0131.html)）中，提取拥有所有权的值同样会导致底层内存被释放两次。
- **借用缓冲区被误接管为拥有所有权**：在镜像格式库 `qcow2-rs`（[#9](https://github.com/ublk-org/qcow2-rs/issues/9)，已在 `57a11d4` 修复）中，一段缓冲区转换逻辑把外部借用进来的内存直接包装进了拥有释放权的容器类型，导致原本属于调用者栈或外部池的内存被提前释放。
- **跨语言绑定清理逻辑失配**：在多语言运行时绑定 `metacall`（[RUSTSEC-2026-0139](https://rustsec.org/advisories/RUSTSEC-2026-0139.html)）中，不仅存在所有权归属错误引发的二次释放，清理路径上还会解引用空指针。

**工程防御准则**：凡是容器槽位可能处于“未初始化”或“已被移走”状态的场景，底层存储类型应优先使用 `MaybeUninit<T>` 或 `ManuallyDrop<T>`，让编译器彻底放弃对该字段的自动析构推导；如果必须手写状态位，**先修改状态不变量（如将 `len` 减一或置 `filled = false`），再执行可能外泄或触发 unwind 的操作**。

---

## 四、陷阱二：生命周期凭空解耦、对象池复用与别名违规

第二类高频失守发生在库作者试图“比借用检查器更聪明”的时候——尤其是对象池（Pool）、侵入式链表以及手动擦除类型的异步任务封装。

当你把一个受限于借用期 `'a` 的引用转成 `*const T` 或 `*mut T` 存起来，稍后再通过 `&*ptr` 或 `&mut *ptr` 重新物化（reborrow / materialize）成引用返回给用户时，借用检查器只能看到你手工标注的生命周期签名，完全无法替你核对底层对象是否真的活得那么久、以及外部是否已经拿走了另一个可变引用。

我们在扫描中观察到三种非常典型的失效形态：

1. **异步任务析构顺序引发的悬垂引用**：在 `dyn-future`（[RUSTSEC-2026-0079](https://rustsec.org/advisories/RUSTSEC-2026-0079.html)）中，为了做动态分发的异步任务擦除，内部持有了指向任务上下文的指针；但在任务被提前 `drop` 的边界路径上，被引用对象的生命周期先于访问路径结束，直接在清理阶段制造出悬垂引用（dangling reference）。
2. **对象池回收与外部句柄脱钩**：在 `alloc-from-pool`（[#1](https://github.com/iliabylich/alloc-from-pool/issues/1)）中，从池中分配出的句柄生命周期没有与池本身的存活及槽位回收严格绑定，池释放或复用存储后旧指针仍能继续读写，演变为典型的 Use-After-Free；而在另一个老牌对象池库 `pool`（[#12](https://github.com/carllerche/pool/issues/12)）中，检出条目上的写操作与可变迭代器的遍历路径发生冲突，直接违反了 Rust 的借用排他性规则。
3. **可变迭代器与双向链表交出重叠的 `&mut T`**：这是很多从 C/C++ 转写数据结构的开发者最容易忽视的红线。在 C++ 里，两个指针指向同一个节点只要不同时写错通常相安无事；但在 Rust 中，**同时存在两个活跃且可互相触达的 `&mut T` 指向同一元素本身就是即时 UB**。我们在双向链表库 `doubly`（[#3](https://github.com/marchelzo/doubly/issues/3)）中就发现了公开接口能够对同一节点交出重叠可变引用的问题。

类似地，在区块链虚拟机 SDK `mx-sdk-rs`（[#2270](https://github.com/multiversx/mx-sdk-rs/issues/2270)）中，一个共享引用 API 在底层状态变更时无法维持引用的有效性承诺；维护者在评估后认为该签名在语义上无法在 Safe 边界内自洽，最终在 `0.65.0` 版本直接删除了该接口。

---

## 五、陷阱三：缺失边界校验、算术溢出与跨类型重解释的布局失配

第三类陷阱在数值计算、序列化编解码、自定义容器与底层系统接口中最为普遍。它们在代码表面往往只有短短三五行，却集中暴露了内存布局域（Memory Layout Domain）里的各类隐式假设。

### 1. 把 `get_unchecked` 直接暴露在 Safe 路径下

不少库为了追求零开销索引，在实现 `Index` trait 或自定义查找方法时，直接用 `slice.get_unchecked(idx)` 或 `ptr.add(idx)` 替代了带边界检查的下标访问：

- 在容器库 `caja`（[RUSTSEC-2026-0130](https://rustsec.org/advisories/RUSTSEC-2026-0130.html)）中，只读索引与可变索引双双漏掉了上界检查，允许 Safe 代码直接越界读写容器外内存（已在 `0.3.0` 修复）。
- 在 `auto_vec`（[RUSTSEC-2026-0133](https://rustsec.org/advisories/RUSTSEC-2026-0133.html)）中，只读与可变迭代器在推进游标时指针算术失控，计算出越过合法分配区一端（one-past-the-end）之外的非法指针（在 Rust 与 LLVM 的 `inbounds` 语义中，即便不解引用，`ptr::add` 越过分配边界本身就已是 UB）。
- 在 `scaly`（[RUSTSEC-2026-0080](https://rustsec.org/advisories/RUSTSEC-2026-0080.html)）中，数组查找、字符串长度解码、字符追加与 C 字符串转换一口气集中了 4 处越界读写与无效指针写入；而在 `accessor`（[RUSTSEC-2026-0127](https://rustsec.org/advisories/RUSTSEC-2026-0127.html)）中，计算数组映射长度时发生**整数乘法溢出**，导致实际映射出的内存区域比外层类型认为的长度更短，后续正常范围内的访问全部变成越界访问。

这里有一个非常有代表性的修复对照：当我们向空间索引库 `iTree`（[#2](https://github.com/iShape-Rust/iTree/issues/2)）报告其只读与可变索引访问器可越界查找时，维护者没有强行在热路径里加 `assert!`，而是**将该 API 显式改为 `unsafe fn`**；而在医疗影像格式库 `trk-io`（[#24](https://github.com/imeka/trk-io/issues/24)，由 PR [#25](https://github.com/imeka/trk-io/pull/25) 修复）中，维护者则选择了补齐运行时边界校验。**这两种修法在健全性意义上都是正确的**：要么由库在运行时兜底检查，要么把 `unsafe` 写进函数签名，诚实地让调用者承担证明责任。唯独不能既省略检查，又保留 Safe 签名。

### 2. 对齐（Alignment）、未初始化字节与跨分配器释放

当代码在原始字节缓冲区（`&[u8]` / `Vec<u8>`）与强类型结构之间做零拷贝转换时，还有三条极易踩线的硬约束：

```rust
// 错误示范：试图将 Vec<u8> 零拷贝重解释为 Vec<u64>
pub fn bytes_to_u64_vec(mut buf: Vec<u8>) -> Vec<u64> {
    let ptr = buf.as_mut_ptr() as *mut u64;
    let len = buf.len() / 8;
    let cap = buf.capacity() / 8;
    core::mem::forget(buf);
    // 三重隐患同时引爆：
    // 1. 对齐违规：Vec<u8> 的分配对齐只有 1，不保证满足 u64 的 8 字节对齐；
    // 2. 释放布局错配：Drop Vec<u64> 时传给全局分配器的 Layout(size = cap * 8, align = 8)
    //    与当初分配 Vec<u8> 时的 Layout(size = old_cap, align = 1) 不一致，直接触发分配器 UB！
    // 3. 容量截断：若 old_cap 不是 8 的整数倍，连释放字节数都与原分配不一致。
    unsafe { Vec::from_raw_parts(ptr, len, cap) }
}
```

这类错误在单测里极具欺骗性——因为现代操作系统的堆分配器经常碰巧返回 8 字节甚至 16 字节对齐的地址，普通测试跑上万次可能都不会崩，但在特定分配尺寸、自定义分配器或 Miri / Reaper 检查下就会原形毕露：

- **对齐与借用双重违规**：在 `arrowdb`（[#1](https://github.com/zhuchuanjing/arrowdb/issues/1)）中，字节切片与 `Vec` 之间的双向重解释同时违反了目标类型的对齐要求与借用规则；类似地，`hassium-core`、`npsd`、`pe-sign` 与 `dynamic-list` 中均检出了未校验地址对齐即直接构造强类型引用的问题。
- **读取未初始化内存**：在定长字符串库 `cfixed-string`（[#1](https://github.com/emoon/cfixed-string/issues/1)，已在 `1.1.0` 修复）中，未完全填充的缓冲区直接被当作已初始化字节读取。在 Rust 中，对未初始化内存构造 `&[u8]` 或读取其值属于即时 UB，必须通过 `MaybeUninit<u8>` 处理。
- **跨分配器释放错配**：在图像处理库 `ivy`（[#12](https://github.com/ten3roberts/ivy/issues/12)）中，图像缓冲区的底层内存由一套分配接口申请，却在析构时交给了另一个不匹配的分配器释放。

---

## 六、静态分析的局限与工程启示

做静态分析研究很容易陷入只谈召回率不谈代价的叙事，但从一线审查上百条告警的经验来看，坦诚面对工具边界同样重要：

1. **为什么告警精确率停在 50% 左右？** Reaper 在基准集上的告警级精确率是 51.6%。误报主要来自复杂容器内部的**数值关系不变量**——例如哈希表的容量永远是 2 的整数次幂、位掩码 `hash & (cap - 1)` 天然小于 `cap`，或者稀疏集合里两个并行数组之间维持着隐式下标单射。流敏感抽象解释如果不引入昂贵的路径条件与关系型数值域（Relational Numerical Domain），就很难在不牺牲全生态可扩展性的前提下完全消解这类代数约束。
2. **编译器与标准库自身也在收紧防线**。静态分析在编译期找潜在路径，而标准库也在增强运行时的契约自检。例如我在给 `rust-lang/rust` 提交 PR [#143877](https://github.com/rust-lang/rust/pull/143877)（随 Rust 1.90 发布）时，就为 `Vec::set_len`、`Vec::from_raw_parts_in` 等高频 `unsafe` 接口补齐了可选的 `ub_checks` 运行时前置条件断言。当下游开发者在开启 UB 检查或运行 Miri 时，违反 `new_len <= capacity` 这类前置条件的调用会在第一时间暴露，而不是静默腐化后续内存。

如果今天你正在项目里编写或审计一段对外暴露 Safe 接口的 `unsafe` 代码（这也是我在参与编写教育部 101 计划《Rust 程序设计语言》教材“不安全 Rust”章节、以及在生产级 Rust 低延迟系统开发中反复执行的检查清单），建议在合并前逐条回答以下四个问题：

1. **最坏输入假设**：假设调用者是一个怀有恶意的纯 Safe Rust 程序，传入 `0`、`usize::MAX`、空切片、未对齐切片、ZST（零大小类型 `()`），或者传入在其 `Clone` / `Ord` / `Drop` 实现里故意 panic 的自定义类型，你的 `unsafe` 块还能维持不变量吗？
2. **所有权唯一性**：每一次 `ptr::read`、`from_raw_parts` 或 `Box::from_raw` 发生的那一行，旧宿主（如果随后立刻发生栈展开）还有没有可能再次 `drop` 同一份内存？
3. **生命周期与排他性锚定**：所有从裸指针重新生成的 `&'a T` / `&'a mut T`，其生命周期 `'a` 是否在类型签名上真实受限于底层分配的存活借用，且绝不可能在同一时刻制造出第二个可触达同一地址的 `&mut T`？
4. **布局三要素对齐**：跨类型转换时，对齐要求（`align_of`）、有效初始化范围、以及未来 `dealloc` 时传回给分配器的 `Layout(size, align)` 与分配器实例，是否与分配时严丝合缝？

Safe Rust 的优雅，建立在每一层 `unsafe` 封装者对上述契约的敬畏之上。把隐性的心智假设变成类型签名里的生命周期、标准库里的前置断言和 MIR 上的静态检查，才是让系统软件真正走向可验证安全的路径。
