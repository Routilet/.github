# C Toolbox 底层选型：从自行封装到成熟实现的对比实验

研究时段：2026-11-17（基准 CI 日志时间）。本篇记录技术选型的起因、候选库、实际实验与结论边界，与 [产品形成](2026-11-17-toolbox-product-origins.md)、[工作流及接口设计](2026-11-17-toolbox-workflow-and-api.md) 相衔接。实验发生在原仓库 Annouimo/c-exam-kit 的 feat/c-toolbox-prototype 分支，不代表之后的生产版本已采用第三方后端。

## 1. 问题从“还能封装什么”转向“为什么要自己实现”

用户在讨论返回值优先、模块化头文件、Vector/IO 归属后提出：字符串和容器封装是基础工作，市面难道没有类似的 C 库？是否真正需要高级容器的人往往直接使用 C++，而我们因为考试才需要固守 C？

助手调查发现，C 生态已有丰富实现。GLib 提供通用动态数组、字符串、哈希表、队列等；Klib、stb_ds、uthash 等更强调轻量级嵌入；Collections-C 提供多种容器；SDS 专注动态字符串；后续调查重点转向 STC（Smart Template Containers），其类型化容器、泛型实例化和资源生命周期设计与目标较接近。

C99 缺少 C++ 模板、重载、自动析构与 lambda。类型化库要在宏、void*、外部代码生成及显式生命周期管理之间取舍。这里的判断不是 C 无法实现高级容器，而是难以同时获得语言级泛型、自然调用形式和统一的资源管理。对于可以自由选语言的项目，C++ 已有标准容器体系；考试必须使用 C 的约束让 Toolbox 具有不同的价值。没有以市场调查证明所有 C 用户均转向 C++。

用户要求深入研究，助手提出“成熟底层实现 + Toolbox 自己的统一 API + 离线单文件提交工作流”，而非把项目发展成另一套完整 C 标准库。API 和后端可独立选择，不能因为已有成熟实现就整体重写，也不能因为已自研就拒绝复用。

## 2. 文档与现有实现的比较

| 候选 | 特点 | 当时判断 |
| --- | --- | --- |
| [STC](https://github.com/stclib/STC) | 类型化 C 泛型容器，迭代、组合和元素生命周期策略；部分非泛型功能需显式实现/链接 | 最值得学习整体接口设计；版本需固定，不能假设原样嵌入提交 |
| [Klib](https://github.com/attractivechaos/klib) | kvec、khash 等轻量宏容器 | 适合选择性复用；宏使用、调试和所有权需考虑 |
| [stb_ds](https://github.com/nothings/stb/blob/master/stb_ds.h) | 单头文件数组与哈希表，arrput 等宏简短 | 适合测试底层；扩容时调用方的指针可能改变 |
| [SDS](https://github.com/antirez/sds) | 动态字符串，字符数据之前保存长度/容量等元数据 | 借鉴字符串内存布局与扩容策略 |
| [uthash](https://github.com/troydhanson/uthash) | 以结构体和宏实现哈希表 | 特定类型 Map 的参考 |
| [GLib](https://docs.gtk.org/glib/data-structures.html)、[Collections-C](https://github.com/srdja/Collections-C) | 工程型数据结构库 | 学习 API、错误和资源管理；不作为整体嵌入首选 |

这些是文档/源码层面的判断，不是性能排名。当时 STC 主分支呈现 6.0 候选版本及接口调整，若采用需固定版本；泛型头文件可直接实例化，但 cstr 等部分需启用实现或单独链接。

助手直接查看 Toolbox v0.5.0 的 catalog、生成器、String、Vector、Map 源码，发现现有实现规模并不大，未出现必须推倒重来的依据：

- String 是拥有 char* data、len、cap 的结构体，零初始化有效。与 SDS 隐藏元数据及 STC 短字符串优化不同。已有 StringList、IO、Map 适配，整体更换会影响数据表示、初始化、复制和释放。
- Vector 按类型模板生成连续动态数组，当前元素浅复制，无自动元素析构。包含 String name 的 Student 结构体放入 Vector 时，删除元素是否释放 name、复制是否深拷贝是待决定的所有权问题，不能仅换 realloc 实现就解决。STC 的复制/移动/销毁策略值得参考，但不必强制所有用户配置复杂生命周期钩子。
- Map 是字符串键到 long long 的开放寻址哈希表，自有键副本，包含删除墓碑、扩容及哈希探测。Set/Counter 复用 Map。整数键、结构体值、String 到 Vector 等需求引出泛型键值和资源管理问题；成熟实现可能减少这部分维护负担。
- Deque/Heap 已有类型化模板，暂不整体更换；IO 的严格 token、空白与 raw 语义是针对习题场景的核心差异，继续自行实现。BigInt 尚未迁入，应独立选型，不要求依赖同一容器库。

## 3. 分发许可不是附带问题

原项目的工程及脚本采用 MIT，C 模板/生成代码/示例采用 MIT-0，说明正文 CC BY 4.0。直接引入 STC、Klib 等 MIT 源码，SDS 等 BSD 许可源码时，不得一律重新标记为 MIT-0。stb_ds 提供公有领域/MIT 双许可选择；GLib 的 LGPL 义务与当前单文件源码分发相比复杂度较高。具体采用哪个版本仍须核查其实际许可文件。

旧 prepare.py 有去除注释的行为，而第三方版权和许可声明通常以注释存在。若嵌入第三方源码，构建与提交展开须保留适用的声明，并区分自研和外部源码。保留第三方来源、锁定版本、记录修改也是后续维护所需。许可适配和单文件源码展开未在这一轮完成；不能认为普通编译成功就满足分发义务。

## 4. 实验的形成与修正

用户要求实际做对比而非停留在文档判断。助手选择 GitHub Actions Linux 环境运行，避免本地无法直接联网下载第三方源码的问题。将脚本与工作流提交到当时的 Toolbox 实验分支，没有修改产品代码。第一轮测试脚本自身有 list/tuple 拼接错误，之后还发现重复插入 C prelude、STC 字符串键 traits 不正确，以及生成 Python 源码时换行转义错误。逐次修正后，所有比较程序成功编译、运行并输出对应校验值。这些失败是适配/测试程序问题，不是第三方库本身不支持 C99 的证据。

第一次完整 Vector/Map 对比使用 GCC 13.3，120 万个整数及 12 万个字符串键，7 次运行取中位数。Vector 四种实现均约 4.0 ms；Map 自研 31.1 ms、stb_ds 20.7 ms、STC 20.0 ms、Klib 20.3 ms。之后加入 String 连续 append，GCC 下自研 5.4 ms、STC 2.8 ms、SDS 4.8 ms。进一步固定第三方提交、加入 GNU time 的峰值 RSS 记录，并在 GCC 和 Clang 下各跑一轮。

最终记录的环境为 Ubuntu 24.04 x86-64 共享 runner，GCC 13.3、Clang 18.1，-std=c99 -O2 -DNDEBUG -Wno-unused-function，独立进程运行 7 次取中位数。工作负载：
- Vector：1,200,000 个确定性伪随机 int，追加、顺序求和、弹出。
- Map：120,000 个可能重复的字符串键，插入或更新至最后出现的索引，再查询所有键。
- String：600,000 次追加字面量 abc，检查长度和末字节。

三组校验值分别为 600048308592、8262206113、23400099，同组实现一致。这只验证该工作负载的有限结果，不能代替对全部边界、内存安全及所有 API 的测试。

固定第三方提交：
- STC: 7928d53440aa2df51d434d5fed8d314df1fb371f
- stb: 9600522de53973336fa033a289858a4354cbb04c
- klib: 97a0fcb790b43b9e5da8994f4671021fec036f19
- SDS: 5347739b1581fcba74fd5cab1fc21d2aef317d71

## 5. 最终实测数据及其解释

以下是最终带 RSS 记录的一轮，时间单位 ms（包含进程启动与测量开销），GCC RSS 为进程峰值常驻内存 MiB 约值。两种编译器的 runner 独立，不应把跨 runner 差异完全归因于编译器。

| 任务 | 实现 | GCC 时间 | Clang 时间 | GCC RSS |
| --- | --- | ---: | ---: | ---: |
| Vector | Toolbox | 6.1 | 6.4 | 6.10 |
| Vector | stb_ds | 6.3 | 6.4 | 6.04 |
| Vector | STC | 6.2 | 6.1 | 6.10 |
| Vector | Klib | 6.1 | 6.4 | 6.10 |
| Map | Toolbox | 32.3 | 37.2 | 15.32 |
| Map | stb_ds | 23.3 | 22.6 | 10.64 |
| Map | STC | 24.2 | 22.2 | 10.89 |
| Map | Klib | 23.1 | 26.5 | 6.35 |
| String | Toolbox | 7.5 | 2.5 | 3.22 |
| String | STC | 5.2 | 3.4 | 3.23 |
| String | SDS | 8.9 | 5.7 | 3.17 |

Vector 在该简单连续整数场景下没有明显差距，不应依据亚毫秒差别排名。实验还记录了编译耗时和二进制大小；Toolbox Vector 编译耗时在不同轮次差异较大，而且自研生成物包括更多统计、函数式操作等辅助代码，第三方测试源码仅 include 外部头文件，字节数不包含头文件依赖。因此不能用短测试文件的体积比较实际提交长度，也不能把编译耗时差异直接归因于底层数组算法。

Map 的两个编译器结果均显示值得优化的时间与 RSS 差距，但所有权条件不一致：Toolbox 为每个键复制并分配，stb_ds 使用 sh_new_strdup，STC 使用有短字符串优化的 cstr，Klib 测试借用预先分配的字符串键数组。Klib 的低内存数字尤其不能当作相同所有权语义下的比较。STC、Klib 的测试查询表达式还可能重复查询，未独立测量同一哈希算法的每次调用代价。

String 在 GCC 下 STC 较快，Clang 下 Toolbox 反而最快；共享 runner、内联和优化差异均可能影响排序。不能宣称某个后端全面胜出。源码检查发现自研 string_append 经由 string_insert，为防止参数与内部数据别名，即使普通追加也创建临时副本并释放。可研究普通非别名追加的安全快路径，但保留自追加等边界语义，比立即更换数据表示更有针对性。

## 6. 当时形成的判断与未决事项

助手最终建议保留 Toolbox 公开接口及模块化交付方式；Vector 暂不替换，重点完善自定义类型和资源所有权；String 保留并优化追加；Map 优先进行等价所有权的成熟后端对比或优化，Set/Counter 随之改造；IO 保持自研，BigInt 独立选择实现。

这里的“Map 优先”是研究优先级，不是已经决定引入 STC/stb_ds 或已经完成改造。要形成生产选型，还需比较相同拥有键的实现、整数/结构体键值、删除/重复插入/rehash、碰撞、不同字符串长度、分配失败、第三方适配的 sanitizer 检查、真实旧 MinGW/GCC 9 兼容性及 OJ 式展开源码大小。原先承诺的完整内存正确性和单文件体积比较并未完成；RSS 不是内存正确性测试。当前实验的 GitHub Actions 成功仅表示所有该轮基准程序运行成功。

本阶段的产品启示是：成熟实现的价值要通过具体约束及实测确认，不以第三方库规模、Star 数量或高级抽象程度选型。Toolbox 的独特任务仍是让用户在 C 考试条件下用简短明确的 API 表达题意，且能可靠离线装配、验证和提交。没有将底层工程的复杂度直接转嫁给用户的必要。

## 7. 可复查材料

- [实验脚本（固定版本）](https://github.com/Annouimo/c-exam-kit/blob/feat/c-toolbox-prototype/toolbox/bench/benchmark.py)
- [实验报告](https://github.com/Annouimo/c-exam-kit/blob/feat/c-toolbox-prototype/toolbox/bench/RESULTS.md)，报告提交 f9e2008eade877dc1e43a7f8689961a2febd98ab。
- [GCC/Clang 两组 CI 原始日志及生成源码](https://github.com/Annouimo/c-exam-kit/actions/runs/44018788807)。
- [首个完整 Vector/Map 工作负载](https://github.com/Annouimo/c-exam-kit/actions/runs/44018490497)；[加入 String 的一轮](https://github.com/Annouimo/c-exam-kit/actions/runs/44018621910)。

这些链接记录当时研究所在的仓库和分支。未来迁移到其他仓库时，不应因此抹去实验来源和历史限制。
