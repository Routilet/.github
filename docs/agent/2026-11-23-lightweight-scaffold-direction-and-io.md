# 从 Toolbox 回到轻量脚手架：产品边界、资源装配与统一 IO

研究时段：2026 年 11 月 22–23 日前后的轻量 IO 设计与实现。整理日期：2026-12-03。早期设计草案的完整逐字内容未保留，此处依据可恢复的用户意见及本次对话后续明确确认的决定记录，不重构一份假想的初稿。算法接口的后续讨论见[同期记录](2026-11-23-lightweight-scaffold-algorithms-and-api.md)。

## 1. 为什么重新选择轻量体系

此前原版 C Exam Kit 以交互选择、生成普通 C 模板为主，后来发展出的 Toolbox 则试图给熟悉高级语言的使用者提供 String、Vector、Matrix 等对象化接口。两条路线的起点及各自理由见 [Toolbox 产品起源](2026-11-17-toolbox-product-origins.md) 和 [工作流与 API](2026-11-17-toolbox-workflow-and-api.md)。

用户在新的讨论中重新评价：旧脚手架相对可靠，而 Toolbox 的封装方向走得过远，带来性能、代码体积、兼容性与维护负担；考试使用通常只需要静态数组，不必为了方便使用 C 而引入整套动态容器。用户并非否定此前所有成果，明确希望保留新版引用头文件、按需组装的使用方式，以及已经研究过的统一 IO，但质疑它们为何必须依赖 Vector、String、Matrix。

助手建议将便利性与数据表示分离：标量仍以直接返回值的 read/print 为主，数组由调用者声明并提供长度，字符串回到 char[] 和容量。统一的是使用习惯，不是每种操作的返回形式。后续讨论进一步表明，精简的对象是实现体系和使用负担，而不是必然减少算法能力；这一认识是在用户指出按需裁剪的价值后变得明确的。

目标仍是学生自己理解题意并完成程序，固定、可预先审阅的资源帮助处理重复操作。离线开卷环境并不自动意味着课程允许使用任意辅助程序，本次对话没有新的课程许可结论。

## 2. 输入输出接口的实际取舍

早期草案研究的目标是避免 scanf 格式串、空格与换行处理、EOF 和数组边界成为做题中的重复错误。用户一度提议开发增强版 scanf；助手建议不要另造一套格式化输入语言，改用简单读函数和 try 读取系列。用户明确撤回增强 scanf 提案，接受 try 方案。

最后采用的候选接口包括：

- read_int()、read_ll()、read_double() 等直接返回值；try_read_int(&x) 等通过 bool 区分正常 EOF 与成功读取。非法 token、越界、流错误等与正常 EOF 区分，便捷接口在不可继续时向 stderr 报错并退出。
- read_char() 跳过空白；read_char_raw() 保留当前位置字符。read_word(s) 读下一个空白分隔的单词。
- 数组读入 read_ints(a,n)、read_lls、read_doubles，由用户提供数组和有效长度；打印也明确有效长度、分隔符和结束字符串。不能从数组容量推断题目实际使用的数据个数。
- 标量输出采用 print_int(x,end)、print_double(x,digits,end) 等。复杂格式仍可使用 printf，而不是复刻 C 的格式化语言。

用户特别提出数字读完后只剩换行符时，不应让接下来的 readline 仅返回一个换行符；默认应处理这种情况，从当前位置读到行末应是可选操作。助手将这个意图进一步明确成两个有区别的接口，并举例说明：

    输入：
    3 hello
    world

    读入 3 后：
    read_line(s) -> "world"
    read_rest(s) -> " hello"

这个方案不只是忽略一个遗留换行符：如果此前已经读取当前行的一部分，read_line 会舍弃这一行的全部剩余内容，读取下一完整行；read_rest 则保留当前位置的剩余内容及前导空白。真实空行必须保留，例如输入 3 后下一行确实为空，则下一次 read_line 返回空字符串，不能跳到再下一行。用户随后明确说“read line我同意了”。应保留从用户最初提出的较窄问题到助手提出的完整行语义的区别。

由于多个输入操作共享流位置，这套约定需要统一维护行状态，不能简单把几个互不关联的 scanf/fgets 包装起来。助手选择基于 fgetc/ungetc 的流读取、保留 token 分隔符、记录是否已经部分读过一行；文档明确不要在同一 stdin 上混用库的读函数和 scanf/getchar/fgets。普通 printf 可以共用输出。

## 3. 容量自动推断与 C 语言的限制

用户要求自动容量接口不要使用大写宏名，希望使用者像普通函数一样调用。又明确指出 ACCoding 通常用静态数组就够了，应提醒用户不要用动态数组。助手接受小写函数式宏：

    read_word(s)
    read_line(s)
    read_ints(a,n)

这些接口用 sizeof 推断真实数组的容量，再调用 read_word_into(s,capacity)、read_ints_into(a,n,capacity) 等显式容量函数。便捷接口只适用于当前作用域内的实际数组；指针、动态分配的缓冲区、已经退化为指针的数组形参不能使用这种自动推断。这不是 C99 可以普遍静态检查的性质，因此仍需要文档约定。

此处的选择不是提供一套隐藏内存管理的通用容器。对考试常用的固定数组提供最短路径，确有特殊情况时保留显式容量入口。查询与修改函数是否都需要宏的问题，在后续算法设计中进一步收敛为只在有必要的容量检查时使用宏。

## 4. 新框架与两个仓库的职责

用户在接受行读取语义后，给出自己重构的 [Better Accoding 独立 CLI scaffold](https://github.com/Annouimo/better-accoding-for-buaaers/tree/feat/standalone-cli-foundation/scaffold)，要求依据此框架在 Exam Kit 开新分支重写 IO，其他模板先不加，讨论清楚之后再加入。

助手核对了新框架的 manifest v1 协议：预设以 manifest.json 声明组件、公开符号和 requires 依赖；实现放在各自 .h 文件；CLI 负责初始化时产生可供用户编写程序的完整 exam.h，以及提交时按用户源码所引用的符号和组件依赖装配 submit.c。相比旧版每道题都运行交互式生成器选择组件，编写程序时可以直接查阅并调用函数，不必提前决定哪些算法会用到。

这与早期 Toolbox 讨论中否定 Clang AST 通用自动裁剪、选择手动按模块 include 并不矛盾：现在使用的方案是有限场景下的显式符号/组件依赖协议，而非通用 C 语义分析或编译优化后逆向恢复源码。裁剪的粒度是声明的组件，不能承诺每个未调用的函数都单独消失。

职责界限在本轮更具体：

- Exam Kit 独立维护 C99 代码资源、接口、组件依赖、使用说明和资源自身测试。
- Better Accoding 独立 CLI 消费资源协议，负责初始化、保存每题预设快照、识别引用、装配及后续工作流；不用等待算法库全部完成即可验证。
- 编辑器仍用于写题，学生不必学习另一套 IDE 或动态对象体系；OJ 提交仍是普通 C 源码。

初始预设目录为 scaffold/presets/exam-io-c99，头文件名 exam.h。CLI 可通过 scaffold init ./A --preset .../manifest.json 初始化，再用 scaffold prepare ./A/main.c 生成独立的 .accoding/submit.c。初始化快照避免之后修改资源就无意改变旧题。该阶段没有新增安装器、资源更新服务或发行策略；早期相关探索另见[独立 Companion 产品](2026-12-03-early-companion-product.md)及[分发记录](2026-12-03-early-companion-distribution.md)，不将后期方案归于此时。

## 5. 实施顺序与验收边界

助手在 Annouimo/c-exam-kit 建立 feat/lightweight-io-standalone-preset，只添加 IO 组件、manifest、README、C99 测试和 CI，不迁入其他算法，也不覆盖原脚手架。初版包括数值、字符、单词、完整行、剩余行、数组输入输出等。数值以完整 token 解析，避免 12abc 被当作合法整数 12；文本容量错误不静默截断。后续还增加嵌入 NUL 的错误检查，并避免用半舍入浮点样例造成平台测试差异。

当时报告较早版本三平台测试通过；最新修订 Linux/macOS 已通过，Windows 尚在执行。IO 阶段只验证完整头文件与选定组件组合的编译运行，未完成新 CLI 的端到端联调。不能把此时的单元验证写成实际工作流或 OJ 验收。

用户随后要求基于原脚手架与 Toolbox 的完整功能盘点讨论迁移，并进一步批准统一命名与接口规范。此阶段先保留独立分支；后续算法分支继承了它，最终通过 PR #3 一并进入 main，合并与集成测试详情见同期算法记录。

历史入口：[IO 分支](https://github.com/Annouimo/c-exam-kit/tree/feat/lightweight-io-standalone-preset)、[新预设协议](https://github.com/Annouimo/better-accoding-for-buaaers/tree/feat/standalone-cli-foundation/scaffold)、[IO 阶段测试记录](https://github.com/Annouimo/c-exam-kit/actions/runs/45088128051)。这些链接是当时研究的位置，不代表后来的发行结构。
