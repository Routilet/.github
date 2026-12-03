# Routilet 独立安装内核：先迁移旧 Launcher，再验证产品边界

研究阶段：2026-11-27 第一阶段；整理于 2026-12-03。此前真实使用推动原生启动器形成的过程见[原生启动器与资源包 v2](2026-11-24-native-launcher-and-preset-v2.md)，早期开发者与使用者的验收分工见[首次验收记录](2026-12-03-early-companion-validation.md)。本篇只记录独立 Routilet 的阶段 01 执行和验收决定，不把后来的多应用、原生 GUI 或应用协作机制提前写成已实现能力。

## 1. 为什么第一步只是建立独立基线

用户要求按组织生态文档、Routilet 架构、路线图与阶段 01 计划执行：从 Accoding Companion 中迁出已有 Go Launcher v2，独立构建、测试、提交 PR，提供 Windows amd64、Apple Silicon Mac 原生产物和报告。此轮最初不授权正式发行或直接合入 main。它不是新启动器的重新设计任务。

当时[目标架构](https://github.com/Routilet/routilet/blob/30a7bda4025a01ee0b67dc70a0dbaec475031eef/docs/architecture.md) 将初始 Bootstrap、Manager、应用、资源和运行时分开；管理器负责安装事务而非应用业务，未来 GUI 用 Go + Wails v3，Observer 仍独立进程，Exam Kit 随应用依赖解析。现有 v2 已有候选安装、校验、原子激活、回退、运行租约及清理，适合先保留并验证，而不是在仓库拆分时连同模型重写。

[阶段计划](https://github.com/Routilet/routilet/blob/30a7bda4025a01ee0b67dc70a0dbaec475031eef/docs/phase-01.md) 明确沿用固定 Companion 根依赖、既有安装协议和 TUI，暂不做用户自选应用集合、管理器自更新、GUI、协作协议、其他仓库或 npm 包更名、正式签名及发行。旧 Launcher 继续支持现有发行。目标架构不是当前实现承诺，路线图各阶段也不是发布时间承诺。安装模型、界面和应用接入分别留到之后的阶段，不在迁移时混入其他产品功能变化。

## 2. 迁移的真实边界：复制代码不等于独立工程

实际源 main 为 [95541ea](https://github.com/Routilet/accoding-companion/commit/95541ea4231d1ea53c514bf89ce52ebccd53d2ac)，Launcher 0.3.0 / Companion 0.2.8。计划把这一 commit SHA 误称为 tree SHA，执行时查明真实 tree 为 f244f2bcaad9f29204646c7184f6a6acdcbd7d3b，按 API 记录纠正来源，不改写原计划历史。

计划优先保留源 Git 历史，但执行容器不能解析 GitHub 网络，也无法在本地完成依赖和工具链下载。助手采用 GitHub Git API 独立导入而不是过滤历史或重写目标 main；在迁移分支中核对 28 个导入文件 blob 与原始版本一致。保留 MIT 许可、作者信息、原指南与图片、Go 依赖锁、全部 Go 测试和 managed 安装内核；原始作者历史通过源 commit 追溯，而非宣称新仓库继承了完整源历史。

独立化实际涉及 module 路径、默认启用 v2、指南和打包依赖。旧 v1 与迁移/恢复路径保留，原安装目录、固定根包、渠道及保护机制不改。原打包读取 Companion package.json，迁移后固定指南参考版本，不引入 Companion TS 源码或 npm 发行脚本。经核对，原 launcher-smoke.mjs 只测试更早的 launch.cmd/launch.command，并非 Go v2；没有把旧脚本一起搬来以凑测试覆盖。迁入 npm dependency probe，保留 Go 测试并加强本地 registry 场景：不兼容候选失败后仍能保留当前安装，关闭 registry 后仍能启动和回退。

测试使用临时目录和隔离数据，不向公开 registry 发布测试包。安装本身仍沿用旧的 accoding-launcher 数据位置与兼容协议，所以新仓库独立不等于用户端新旧安装已经完全隔离。真机验收建议使用专用 OS 测试账户，不拿正式课程、凭据和安装直接做卸载试验；资源快照和课程数据不属于软件卸载对象。这延续了此前对真实学生数据保护的要求，并非本轮新发明的数据模型。

迁移报告与测试报告随 [PR #1](https://github.com/Routilet/routilet/pull/1) 提交。细节见[迁移报告](https://github.com/Routilet/routilet/blob/369e9bf0df9519f90dcfe336067ce6ed3c4b3f15/docs/phase-01-migration.md)，本篇不重复逐文件清单。

## 3. 原生验证发现的是两种工程问题，而非安装内核失败

CI 分别使用 Windows amd64 与 macOS arm64 原生 runner，显式检查宿主架构。运行 Go 全部测试（含固定 Node 实际下载、校验及中文路径下真实 npm 本地 registry 集成）、go vet、npm 依赖 probe，再独立打包并上传测试产物与日志。Windows 为 EXE，Mac 为 command 入口与支持文件的 tar.gz，ad-hoc 签名不是正式签名或公证。只提供测试 artifact，不发行正式版本。

首次 [CI 45944334693](https://github.com/Routilet/routilet/actions/runs/45944334693) 的 macos-14 runner 未分配即取消。助手查到镜像退役，改用 macos-15，仍检查 arm64；没有因为旧 runner 不可用而放宽原生架构要求。这是基础设施问题。

第二次 [CI 45944392044](https://github.com/Routilet/routilet/actions/runs/45944392044) Mac 成功、Windows 失败。用户报告这一结果，并询问什么样才算真机验收成功。助手检查 Windows 日志后区分：Go 单元及集成测试、Node 下载及校验、中文路径、go vet 与 npm probe 已通过，失败发生在最终打包的 HTML 指南生成阶段，尚未完成最终 Windows go build。生成脚本精确替换带换行的多行 HTML，Windows 检出 CRLF 很可能导致 LF 模板匹配失败。助手没有因此改写 Go 安装内核，而是在读取模板时归一化 CRLF，新增 LF/CRLF 输出完全一致的回归测试。修复提交 [8495d44](https://github.com/Routilet/routilet/commit/8495d44c0162d540e6870920a54b184bbdeba368)。

修复后 [CI 45944766397](https://github.com/Routilet/routilet/actions/runs/45944766397) 双平台全部检查、原生打包、上传均通过。用户当时已确认 Mac 真机成功，要求修复 Windows；助手给出实际上传的 [Windows 验收包](https://github.com/Routilet/routilet/actions/runs/45944766397/artifacts/15174536249)，而不是将修复提交等同于可下载安装。Windows 的 CI 成功证明了该环境下代码及分发构建，不证明学生电脑上的双击、权限、终端及真实课程操作成功。

## 4. 什么算验收成功：从功能矩阵到真实操作

面对用户的验收问题，助手提出三层标准：新仓库独立构建；双平台自动回归及打包；真实用户电脑上原有工作流无退化。第一阶段不追求 TUI 改进，旧版已有的非阻断体验问题可以先记录。

助手给出的实际操作清单：首次双击启动并打开指南；安装准备 Node/npm、展示并确认候选版本；启动 Companion 并正常退出返回；断网重开仍能启动；联网检查更新；取消候选不破坏当前版本；有两个安装快照时回退；中文和空格路径；卸载不删除课程与账号配置。安装、启动、离线启动、更新检查、卸载是最主要的实际使用路径。运行租约、故障注入、校验和清理已有自动化覆盖，但不能据此填写真机表格。

某些真机用例依赖实际可用的第二版本，助手明确建议没有候选时记为未测试，不为凑验收而发假包或额外发布版本。原计划列为必测的更新、失败恢复、回退、租约、中文路径等，仍应分别记录具体实测证据；自动化测试和总体成功反馈不能代替逐项结果。

用户随后说“Mac这边验收成功了”。助手据此记录 Mac 总体验收成功，但用户没有提供确切系统版本、产物编号或逐项操作清单。因此没有把报告每一行 Mac 真机状态都改为通过，也没有宣称实际故障注入、回退或登录提交均已发生。具体证据及限制见[测试报告](https://github.com/Routilet/routilet/blob/369e9bf0df9519f90dcfe336067ce6ed3c4b3f15/docs/phase-01-test-report.md)。报告更新提交 c3d3751 后，[最终 PR CI 45944971778](https://github.com/Routilet/routilet/actions/runs/45944971778) 再次成功。

## 5. 用户调整合并条件，不等于补齐验收证据

原阶段计划要求 Windows 11 与 Apple Silicon Mac 双平台实机验收后方进入下一阶段，最初也不准直接合并。最后用户明确表示：“我现在手头没有Windows设备，先这样吧，你直接合并吧。” 这是维护者对本次合并的授权变化，原因是实际设备条件，而不是 Windows 真机已测试或原计划没有价值。

助手确认 PR 无冲突、最新提交 CI 成功，记录[维护者批准与延期事项](https://github.com/Routilet/routilet/pull/1#issuecomment-7210606260)，用普通 merge 保留迁移、修复和报告历史，合入 main（[369e9bf](https://github.com/Routilet/routilet/commit/369e9bf0df9519f90dcfe336067ce6ed3c4b3f15)）。代码基线建立，双平台 CI 完成，Mac 总体验收成功；Windows 真机验收延期。没有发布正式版、改动其他项目或执行阶段 02，也未声称所有原始完成条件已经满足。合并前的测试报告仍保留当时“等待审核”的历史表述，最终授权由 PR 评论和 merge commit 记录。

这次对话的结束状态仅是阶段 01 代码收尾。后来 Routilet 的通用安装模型、GUI 与 Companion/Observer 原生接入应在各自记录中理解，不从此处的独立构建推断这些能力当时已经具备。
