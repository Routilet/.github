# 独立 Observer 的验证、分发与 Launcher v2 整合

研究时段：2026 年 11 月 25–26 日前后，整理于 12 月 3 日。承接[诊断与 Observer 起源](2026-11-25-companion-diagnostics-and-observer-origins.md)及[早期组织迁移](2026-12-03-early-routilet-organization-and-release.md)。本文记录正式 TUI 发行前的技术选择、资源及安装边界、发行验证过程；不将后来独立 Routilet 管理器或 GUI 的做法倒写到此时。原长对话部分早期实施细节未能完整恢复，以下只保留能够从可见交流及当时报告确认的认识与状态。

## 1. 可行性验证应对准真正未知的部分

用户主动选择 Go：旧 Companion 使用 TS 是历史遗留，新建独立工具希望分发方便。要求在本地研究可行性，但随后明确质疑验证范围：“技术选型和独立构建还用验证吗？这都很成熟了。现在说的就是要验证核心调试机制。” 因而不是为了证明 Go 能构建、TUI 能显示而做实验，而是核实 GDB、LLVM 能否取得真实程序的状态和变化。用户问能否在本地安装两种工具，后来要求短交接文档交给 Codex；具体每次本地安装操作和结果未恢复，不作补写。

用户特别要求总结与通用调试器的差异：课程作业不是生产环境代码，题目约束可能很大，但实际样例数据通常很少；考试场景与日常 C 开发有不同成本约束。学生自己知道代码意图，需要快速找到执行或数据异常，而非维护复杂断点、进程或工程配置。独立观察器依然由 Companion 调用，也能直接运行 C 程序；两者是不同职责，不应因为需要联动就合成同一个产品。

用户报告 Codex 已验证 GDB 和 LLVM 对接可行，要求讨论核心功能、交互、UI，随后确定协作分工：Codex 负责底层调试器，助手负责前端，先共同约定接口。接口草案的小问题可后续修改，不阻塞前端开发。初期先做 LLDB，Windows/GDB 暂缓；后续再根据 Codex 完成度接入。这是阶段性交付顺序，不等于长期放弃 Windows。

## 2. 大数组暴露出采集范围与实际需求的差异

前后端联合调试成功后，用户指出考试中常按题目最大数据量声明数组，但样例通常只使用很小部分。曾询问能否检查哪些元素尚未初始化，如果能则只看已初始化内容。普通调试快照里的值不能一般性证明 C 对象初始化情况；零值、读取成功和实际使用并非同一概念。

用户随后提出更实际的策略：统计整个历史中曾发生变化的元素，尽量用闭区间显示，可展示多个区间。它试图用已观测事实缩小浏览范围，而非识别程序意图。未变化的只读数据和采集范围外的元素仍可能有用；这种策略只是关注范围，不是有效数组长度或初始化分析。前端后来的真实回归验证了数组变化和自动关注，但不证明覆盖任意程序。本轮具体界面演进另见[布局探索](2026-11-26-observer-tui-layout-exploration.md)。

## 3. 为什么依赖交给 npm，而不是启动器逐个管理

讨论 Observer 如何被 Companion 使用时，用户反问：“为什么我们需要启动器自己管理依赖，为什么不把这几个工具放到companion的依赖中，让npm管理？” 并进一步问这样是否连旧启动器都不用更新。这个问题将产品独立性和分发依赖区分开：独立仓库、独立可执行文件，并不要求启动器独立解析每一个版本。初步倾向由 Companion 声明 Exam Kit 兼容依赖及 Observer 可选依赖，由 npm 解析安装，Observer 原生程序通过 manifest 定位并查询能力，Companion 准备源码、输入、预期输出和会话配置后调用子进程。开发覆盖路径保留；普通测试不能因为缺少可选观察器而失效。

随后用户重新考虑，要求启动器还是更新。后来的候选方案保留稳定入口和旧安装回退，同时引入 managed v2：管理安装候选及激活，而非分别实现每个组件的依赖求解器；预览和稳定渠道分离配置及凭据，历史课程资源快照不随 npm 更新自动改变。新 scope 为 @routilet；旧 @annouimo 包仅用于兼容，资源新名为 @routilet/c-exam-kit（无 -preset）。原具体选择菜单的全部早期措辞未恢复，不将后来的实现反推为用户当时逐项批准。

用户确认 npm 组织和首次包迁移已经完成，GDB 后端也完成初步开发，要求纵观整体并制订实施计划。助手将 Observer 的 GDB 后端快进到 feat/tui；将 Companion 原有 Observer、迁移和 Launcher v2 三条线整合到 integration/next-release（[PR #23](https://github.com/Routilet/accoding-companion/pull/23)）。保留原开发分支及主分支，不直接替换稳定发行。Observer 仍在[PR #1](https://github.com/Routilet/c-observer/pull/1)。这一时期的“npm 统一依赖”是当时 TS Companion/Go Launcher 生态的选择，与之后资源独立维护的决定并不矛盾，也不应提前写成后来的 pnpm 管理器。

## 4. 编译环境从自动管理退回明确的外部前置条件

早期启动器曾尝试自动下载、配置 GCC；见[原生启动器与资源包 v2](2026-11-24-native-launcher-and-preset-v2.md)。这次用户提出更简单的做法：自己下载 WinLibs GCC 16.2.0，写小脚本移动文件、配置环境变量，打成一个离线 ZIP。有问题的学生直接使用该包。软件只找 PATH 的 gcc/gdb，缺失就提示。包体积较大，用户不保证网盘链接可靠，可能直接在微信群分发，因此明确不在程序中附固定下载链接。

这不是改变 GCC 技术选型，而是把工具链分发与课程软件生命周期分开，减少软件自身处理 IDE 差异、安装路径、下载失败、环境修改的成本。实施时保留显式路径及 Mac xcrun，拒绝 IDE 扫描、自动下载、自动修改 PATH；缺 GDB 不影响普通本地评测。Windows GDB 还要求实际有 Python 支持，不能仅从 gcc 存在推定观察可用。

后续清理旧 HTML 中的 WinGet、MSYS2 下载和镜像方案，改为课程另发 ZIP、配置后重开启动器的提示。助手进一步选择不在编译失败时自动打开浏览器；旧 PTY 测试因此失败，修订测试使其验证仅提示（还发生过等待文本顺序错误），而不是恢复与新产品方向冲突的浏览器行为。用户此时提出的是自己制作 ZIP 的方案，不据此宣称离线包已经制作或全班已安装。

## 5. npm 11 的真实失败改变了候选安装顺序

最初 managed v2 先用 npm install/update --package-lock-only 生成锁，展示版本差异、用户确认后 npm ci 安装。实际缺失可选依赖时 npm 11 报 EUSAGE，锁文件校验失败。助手没有建议学生降级 npm 或绕开依赖校验，而是调整为：

- 在私有暂存目录实际执行 npm install/update（禁用 lifecycle scripts）。
- 校验 CLI --installation-info、组件实际状态、锁文件及版本差异，再展示候选供确认。
- 确认后不重新解析依赖，复验已审核的候选状态后切换；取消删除候选，原有可用安装不受影响。

此举将真正可安装的组件组合而非理论锁文件作为用户审核对象。网络失败、可选组件缺失和版本变动分别处理；不是全局安装后再试着恢复。以实际 registry 行为构造 npm 测试，原 npm ci 方案的失败不再用作正式安装步骤。Companion 候选还修复旧资源优先级、迁移测试残留等回归，保留课程历史兼容。整合提交 32844f5 的 CI [45755468175](https://github.com/Routilet/accoding-companion/actions/runs/45755468175) 已通过；后续更改仍须重新验证。

## 6. 原生分发成功不等于真实观察成功

Observer 的 CLI 根据平台自动选择后端（Windows GDB、Mac LLDB、Linux 按配置/可用工具），Session v1 可选 backend 字段。后续将样例 comparison 作为可协商能力：仅支持该 feature 的新观察器接收规则，旧严格解析器不接收未知字段。保留原始字节对照，并单独显示按样例规则得到的一致性；Windows CRLF 不等于样例错误，也不能把本地比较认作 OJ 判定。

新增 Windows x64 原生 ZIP、npm manifest、四平台实际安装与能力校验。Windows 实际依赖 go-localereader v0.0.1 上游没有独立 LICENSE；助手据固定版本 README 的 MIT 声明及作者署名补充标准 MIT 条款，限定版本处理，不伪造原始许可证年份，不跳过其他缺失许可。该处理仍建议人工审核。首次构建成功不代表许可证问题经过独立法律审查。

真实联调暴露的问题具有不同层次：

- LLDB 对相对 #line 逻辑路径报告绝对路径时没有采集到映射快照。按工作目录精确匹配相对路径，避免 basename 猜测，真实 LLDB 装配程序后来回放 15 快照通过。
- 英文 Windows CI 的 ANSI 代码页无法表示中文 fixture，GDB Python 解码失败；与先前中文 Windows ACP 936 成功并不矛盾。增加不可表示路径的明确提示，保留兼容代码页上的中文测试，英文 CI 用 ASCII 含空格路径验证一般功能。
- ASCII 路径仍出现程序正常退出但零快照，并非编码问题已经解决就能发布。助手记录复现日志、待查的断点及路径规范化方向交给 Codex，未降低真实测试断言。
- 中途助手拼接 GDB CI YAML 出错，真实前端测试一度没有执行；修复后重新跑，并固定 Companion 装配源码测试的实际提交。不能把未运行的 job 当成功。

用户报告后端修复完成后，助手将 fix/windows-gdb-ci 快进合入 feat/tui（[2b9e6a3](https://github.com/Routilet/c-observer/commit/2b9e6a30d03bb72a2eab9d853bddbfabe6c64309)）。[真实调试器 CI 45758778049](https://github.com/Routilet/c-observer/actions/runs/45758778049) 后续成功：Windows 装配程序回放 16 快照、Linux GDB 17 快照，并验证可靠身份、数组变化和自动关注；Linux LLDB 回归通过。四平台原生包安装亦再次通过（[45758778175](https://github.com/Routilet/c-observer/actions/runs/45758778175)）。这些只说明指定 CI 环境和用例，不能据此承诺全部 Windows Unicode 路径或所有学生电脑。

## 7. 发行候选的状态与人工验收边界

助手新增只读发行演练：查询真实 npm 标签、构建私有 Observer 与 Companion tarball、在临时目录安装并校验实际组件；不为验证而发布包。CI 当时查到 Exam Kit latest 0.6.10、Observer latest/next 0.1.0-beta.2、Companion latest 0.2.7 且无 next。私有候选安装三个组件均 ready。[Companion CI 45759021159](https://github.com/Routilet/accoding-companion/actions/runs/45759021159) 及[发行候选 45759021145](https://github.com/Routilet/accoding-companion/actions/runs/45759021145) 通过，后者生成 Windows x64/ARM64、Mac ARM64/Intel 四种新版 Launcher ZIP（不表示 Observer 支持 Windows ARM64）。Launcher 使用独立 VERSION 0.3.0-beta.1、显式 --managed-v2 打包；稳定脚本默认行为暂不变。离线说明沿用旧分页设计，增加渠道、回退和观察器，真实截图待审核。

拟议发行顺序 Observer 0.1.0-beta.3 → Companion 0.2.8-beta.1（精确绑定实际发布的 Observer next）→ Launcher 0.3.0-beta.1 → 实机审核。版本号仍须检查未占用。新增 prepare-npm-preview.mjs 仅在已发布指定 Observer next 后生成真正的 Companion 公共候选 tarball，安装验证及 SHA256 后供维护者审核；不直接 npm publish。GitHub 连接缺手动 dispatch 接口，OIDC 私有配置不能独立核实，此时尚未正式发布、合入 main 或变更标签。上述是当时实施与报告，不把候选包当正式包，也不把后来稳定版状态提前记入。

随后用户实际体验，认为基本功能已无大问题，但界面过于复杂、源码行与数据变化不对应，要求再做一次重要前端优化后才考虑正式版。由此研究重点从发行链路转回学生使用体验。
