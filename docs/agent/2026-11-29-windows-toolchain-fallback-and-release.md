# 从中文路径到 GDB 编码：工具链降级、实机反馈与正式版收敛

研究时段：2026 年 11 月 29 日前后，整理于 12 月 3 日。承接[中文用户名问题的发现](2026-11-29-windows-unicode-path-discovery.md)和[上一轮正式版发行](2026-11-29-mirror-first-and-stable-release.md)。本次长对话开头部分仅能依据保留的任务摘要与实施记录复原；后续用户反馈、讨论与发行过程有直接对话依据。以下区分用户要求、助手方案、实施与验收证据，不把尚未验证的兼容性写成保证。

## 1. 从学生环境出发的稳定性优化

上一轮正式版后，用户提出一批稳定性与易用性优化并要求落实：优先解决 Windows 中文路径；统一操作提示与编译错误展示；取消比赛题目字母矩阵，按平台题序显示真实题名和评测状态；各应用增加关于信息。以修复真实使用摩擦为目的，不扩大为新功能开发或重写架构。关于模块和交互的后续研究见[关于与提交代码记录](2026-11-29-about-panel-and-submission-workflow.md)。

初次实施在 Companion #26、Observer #23、Routilet #18 的同名开发分支进行。Companion 本地编译及观察交接、Observer 采集引擎分别使用一致的临时目录逻辑；没有引入共享运行时或新的独立可安装组件。最初实现优先 ASCII 临时路径，尝试 Windows GetShortPathNameW，支持 ROUTILET_TEMP 高级覆盖，给子进程设置 TEMP/TMP。普通源码和用户工作区保持原位。这仍不足以保证旧工具链工作：短路径不一定存在，ASCII 也不是编译成功的充分条件。

用户追问“关于Windows的降级方案，你有什么建议？” 助手进一步比较：

- 正常系统临时目录只要工具链确实支持，就应继续使用，不因中文一概拒绝。Go 支持 Unicode，不能把所有错误归为操作系统路径问题。
- 8.3 短路径是一种无需移动数据的兼容尝试，不保证开启、存在或为 ASCII。
- 系统级 ProgramData 通常不含用户名，但不意味着普通用户有安全写权限；共享目录中的编译产物可能被替换，不能为了可运行而接受任意可写目录。
- 如果自动选择均失败，可由 Routilet 提供一次目录选择并保存，与其他应用共享，而不是要求每个学生分别配置 GCC、GDB、系统 TEMP 或更改用户名。ROUTILET_TEMP 仍保留为高级覆盖。
- 真正的小程序编译和运行探测比只检查路径字符、目录写权限更有价值；探测结果可缓存。GDB 是另一层，编译成功不意味着观察成功。无需因为单个工具不可用而取消其他学习功能。

用户同意继续。助手据此扩充实现，并非用户逐项指定全部算法：系统默认及短路径、环境变量候选、经过安全检查的 ProgramData 备用根；每次创建随机任务子目录，Windows 保护 DACL 仅允许当前用户和 SYSTEM 等必要主体，检查祖先所有者、危险访问权限、重解析点等，不接受无法证明可信的目录。子进程环境局部修改，正常或失败清理。用实际选定编译器编译并运行最小程序，按编译器信息、工作目录、语言和候选根缓存；手动目录也应通过验证。Routilet 设置可选择、恢复自动、检查目录；目录检查本身不等于完整编译探测。

三个仓库保留相同实现的副本，是本轮减少额外依赖的实施方式；共享设置通过 Routilet 用户配置目录中的 toolchain-temp.json，环境变量优先。尚未逐项验证所有系统 ACL、禁用 8.3、课程旧 Dev-C++ 编译器及 GDB 的独立探测，不把安全检查描述为完整安全审计。中文工作区、源码/包含文件、临时产物和调试信息各有不同约束。

## 2. CI 通过与真实用户环境的距离

用户询问 CI 都通过后能否直接更新稳定版。助手重新查到 Routilet、Companion 当时通过，Observer 最新运行仍失败且没有 job，建议先发一轮测试版，特别验收中文用户名、课程 GCC/GDB、临时目录选择及恢复、编译错误、比赛导入与提交、从旧稳定版更新及数据保留，而非长时间公测。用户同意先修复再发测试版。

Observer 原先无 job 的失败原因未确定，重跑请求被拒绝；新提交后工作流正常开始执行，不能因此推断之前的唯一根因。新增独立 Windows 专项工作流后，真实日志表明 CI 默认 D 盘临时根所有者不符合安全约束，测试夹具被拒绝；实际 GCC/GDB 观察测试反而通过。修复采用与生产相同的安全目录选择策略创建测试根，不放宽 ACL；共享目录拒绝和探测失败清理分别断言原因。同步到三个应用，随后 Observer Windows 专项测试通过（[运行 46221111115](https://github.com/Routilet/c-observer/actions/runs/46221111115)）。这不是新的用户侧路径故障，而是测试环境假设错误。

合并 [Companion #26](https://github.com/Routilet/companion/pull/26)、[Observer #23](https://github.com/Routilet/c-observer/pull/23)、[Routilet #18](https://github.com/Routilet/routilet/pull/18)，触发 Companion/Routilet 0.2.1-beta.1 和 Observer 0.3.1-beta.1。仅 next，不替换 latest；Exam Kit、Adapter 本轮不需独立发行。助手明确当时仅触发发布，未确认三个包都公开可安装。用户通过 Routilet 设置切换测试版通道更新，不需要另装启动器。

## 3. 新实机故障：编译成功不等于能读取调试信息

用户随后反馈调试器出现“没有观察记录 · 采集失败”，提供真实日志：

> -interpreter-exec: Python Exception <class 'UnicodeDecodeError'>: 'gbk' codec can't decode byte 0xa7 in position 29: illegal multibyte sequence Error occurred in Python: 'gbk' codec can't decode byte 0xa7 in position 29: illegal multibyte sequence 7^error,msg="Error occurred in Python: 'gbk' codec can't decode byte 0xa7 in position 29: illegal multibyte sequence"

助手先检查 GDB MI、采集初始化脚本及引擎，判断故障位于 GDB 内嵌 Python 读取调试元数据，推测 GCC 写入 UTF-8 而 GDB host-charset 为 GBK。用户最初说源码路径和 Windows 用户名都含中文，马上纠正：源码路径不含中文，只有 Windows 用户名含中文。此纠正很重要：不应将问题直接归为中文源码文件名，更不能仅要求移动项目到英文目录。临时路径、编译目录、DWARF 及符号元数据仍可能含非 ASCII；当时没有取得用户原始堆栈或 DWARF 字节，具体字段属于推测。

区别四层：临时目录读写和 ACL、编译与启动、MI 命令路径传递、GDB 内嵌 Python 对符号和文件名解码。先前目录策略只覆盖前三层的部分，不保证最后一层。助手不建议修改 Windows 区域设置，也不通过忽略解码错误丢弃源码身份。

[Observer #24](https://github.com/Routilet/c-observer/pull/24) 的实现：
- 对只读 GDB 元数据接口（如符号枚举、symtab.fullname）捕获 UnicodeDecodeError；Windows 下临时使用 ISO-8859-1 作为一字节桥恢复原始字节，再尝试 UTF-8 和本地编码，恢复原 host-charset。
- 以完整规范化路径与已知源码及 source map 匹配，不凭同名文件猜测；保留可见函数断点、原始生成位置与源码身份。不得重试有执行副作用的调试命令，也不改变目标程序字符集。
- 增加 Python 异常堆栈以便后续定位。
- 增加混合 UTF-8/GBK 模拟测试与真实 Windows GDB 测试：ASCII 物理输入、包含中文的 DWARF 逻辑文件名、强制 host-charset GBK，验证 main/helper 断点、采集位置及编码恢复。前三个模拟测试通过后，真实 GDB 回归亦通过；英文 CI 通过不能替代实际中文 Windows 反馈。

用户提出发布一版供实测。助手合并并触发 0.3.1-beta.2（[发行 46222718974](https://github.com/Routilet/c-observer/actions/runs/46222718974)），仅 Observer 更新，不要求另外两个应用随之更新。建议保持刚才报错程序、源码路径、目录配置与系统编码不变，以减少实测变量。此时仍未确认用户机器上的问题解决。

## 4. 测试版边界与实测优先

与此同时用户要求重新设计关于模块及 Companion 复制代码文案。助手原拟让界面优化独立开发，等待编码修复验收后再纳入；用户认为“这个改动和编码修复边界还是比较清晰的”，直接授权再发一套 beta。说明测试隔离不是绝对要求，可按影响面判断；并非允许跳过验证。

UI 0.4.0 及三应用 PR 的代码 CI 通过后合并，发布 Routilet 0.2.1-beta.2（[46224457767](https://github.com/Routilet/routilet/actions/runs/46224457767)）、Companion 0.2.1-beta.2（[46224453096](https://github.com/Routilet/companion/actions/runs/46224453096)）、Observer 0.3.1-beta.3（[46224462303](https://github.com/Routilet/c-observer/actions/runs/46224462303)）。Observer 继承编码修复，不再改采集逻辑。仍保留旧正式版及回退；当时只是发布触发。

用户随后提供 macOS Observer 关于弹窗截图，暴露公共样式覆盖问题，详见[界面记录](2026-11-29-about-panel-and-submission-workflow.md)。之后明确反馈：“刚刚Windows验证成功了，现在完全没问题。你发布正式版吧，顺便把刚刚的这个小修改也合入正式版。” 这是本轮用户实机验收的直接证据，但没有逐项测试日志或其他学生环境覆盖报告，不扩大为所有机器全部验证通过。

## 5. 正式发行前的两个工程问题

助手核查时发现 Companion 上一 beta 全部前端、双平台构建、Adapter 真实交互、打包和安装验证通过，但 publish job 最终失败。日志明确 npm 已接受上传，随后约三分钟公开 registry 查询仍返回版本 404。不能由此断言包从未发布，也不应盲目重发旧 beta。正式版发行保留版本授权、已有版本检查和重复发布保护，将可见性轮询窗口延长到 60 次（每次间隔 10 秒）；不修改 OIDC 授权机制。

Observer 新增布局测试首轮失败，Playwright 1.56.1 不支持 ubuntu-latest 当时对应的 Ubuntu 26.04，连浏览器依赖安装都未完成；固定 Ubuntu 24.04。下一次实际渲染测试证实标题颜色、字号、内边距恢复，320px 窄窗口实际弹窗 288px，浏览器自身最大宽度产生 16px 而非预设 12px 的外边距，修正测试允许这一有限差异，桌面 380px 尺寸仍严格检查。将布局工作流设为 Observer 正式发布的必要 job，不仅在独立 PR 检查中运行。

本次正式发布合并时最后一轮 CI 仍在执行，靠 main 发布工作流门槛控制上传，不倒写为所有最终测试已通过。用户授权正式版后实际操作：

| 产品 | 正式版本 | 合并与发行 |
| --- | --- | --- |
| Routilet | 0.2.1 | [#20](https://github.com/Routilet/routilet/pull/20)，[46273288300](https://github.com/Routilet/routilet/actions/runs/46273288300) |
| Companion | 0.2.1 | [#28](https://github.com/Routilet/companion/pull/28)，[46273281835](https://github.com/Routilet/companion/actions/runs/46273281835) |
| Observer | 0.3.1 | [#26](https://github.com/Routilet/c-observer/pull/26)，[46273372841](https://github.com/Routilet/c-observer/actions/runs/46273372841) |

正式版重新构建嵌入版本，目标为 npm latest，UI 0.4.0 随应用分发，Exam Kit 与 Adapter 不变。Observer 额外布局检查 [46273372805](https://github.com/Routilet/c-observer/actions/runs/46273372805)。本次对话结束时三个发行运行已触发、尚未确认全部成功或公开 registry 可安装；后来的状态不属于本次研究过程。用户真实反馈已成为进入正式版的依据，助手建议此阶段停止增加功能，转入根据实际使用反馈维护。
