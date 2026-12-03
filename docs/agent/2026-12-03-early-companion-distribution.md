# Companion 与 Exam Kit：独立资源、安装更新和首次 npm 预览发行

整理日期：2026-12-03。与[早期 Companion 产品研究](2026-12-03-early-companion-product.md) 为同一历史阶段，保留方案变化及首次发布的实际问题，而非当前安装教程。

## 1. 从自带运行时的单文件到双 npm 包

最初用户要求 TS、Bun compile，自带运行时方便学生使用。反复测试时发现每次下载较重的二进制不划算：自己的电脑已有运行时，提出另提供不带运行时的轻量测试文件，稳定后再打包。之后又问能否干脆让用户装 Bun，借助 npm 更新；或者直接用 Node。既然程序可独立更新，脚手架内容是否也应单独发布？讨论由单次打包转向完整生命周期。

用户最终明确确认：
- 首版正式支持 Node.js LTS，Bun 仅用于开发。
- 软件、脚手架各自版本化；安装器默认同时检查两者，也允许单独更新。
- 软件内不联网检查版本；TUI 只管理已经安装的资源及批量应用。
- 用户主动运行安装器时检测 JS 工具链，缺失则询问安装，再安装或更新两个包。将安装、更新合为同一入口。

助手采用 esbuild 将程序 TS、Ink、React 等依赖打包为 dist/accoding.mjs，作为 npm 的 accoding 命令。仍依赖 Node，不是自带 Node 的二进制；用户无需再安装已打入 JS 的依赖。当时报告约 6.2 MB 未压缩、1.3 MB npm 压缩包。这一选择是阶段性分发方案，不是说所有工具都该单文件 JS。

## 2. 下载资源不等于升级每道题

用户要求在 TUI 提供四种脚手架应用范围：所有未 AC 题目、所有空题目、所有题目、自选题目。程序更新、资源下载、已有题目的资源变更是三种不同操作，不能默认绑在一起。

助手具体设计为系统用户级版本化缓存，课程默认版本影响新题，每题保存使用的脚手架快照。下载新版不改既有题目；应用前预览范围并编译检查，保留旧组件供单题撤销。对状态未知或缺乏可信初始源码哈希的题目，助手选择在相应批量范围保守排除。这是实现选择，不是用户确认状态未知题永久排除。用户源码、题目笔记不应被资源升级覆盖。

当时 macOS 缓存为 ~/Library/Application Support/Accoding Companion/presets/版本号，Windows 位于 LOCALAPPDATA，Linux 使用 XDG_DATA_HOME 或 ~/.local/share。程序级配置保存最近工作区、编译器等；课程内 .accoding 保存题目、用例、快照。助手报告凭据使用 Keychain/DPAPI、Linux 会话在进程内保存，但具体安全加固及实际平台仍未验收，不应把说明等同于安全审计。

## 3. 第一次交付暴露的双包职责遗漏

助手交付主程序单文件、主程序 npm .tgz 及 Actions 附件，称 P1–P5 已有实现。用户立刻追问：“你怎么做出来单文件的？那 exam-kit 数据包呢？”

核对发现：主程序 JS 并没有包含完整 Exam Kit，只遗留 GCD/LCM 两组件示例；独立 c-exam-kit 分支已有 manifest 与 components/*.h 数据包，却没有作为同等重要的交付物提供。该包当时仅包含约 12 个轻量 IO 组件，不是完整旧考试库；安装与版本管理逻辑已有雏形，真实双包组合安装并未完成。

问题不是主程序单文件打包本身，而是示例和正式资源没有明确区分、实际交付缺了一半。助手承认进度描述过满，提出示例只留测试用，C99 找不到正式数据包应明确提示而不是静默回退。完整内容仍待独立维护，自定义配置也仍为原需求。

关联：[Companion PR #1](https://github.com/Annouimo/accoding-companion/pull/1)、[Exam Kit PR #4](https://github.com/Annouimo/c-exam-kit/pull/4)。

## 4. 用户推动真正使用 npm 的预览通道

助手最初保留 private:true 直到正式验收。用户反问 npm 能否发预览版，既然已经设计安装更新，为什么不直接用 npm？助手接受：稳定版验收门槛不等于禁止公开测试。next 标签可以验证真实安装、更新，不必反复手工下载 CI 附件。

当时 npm Trusted Publishing 配置需要先有包。用户要求先给基础包；助手提供两个 0.0.0-bootstrap.0 的最小 .tgz（package.json、README、LICENSE，无程序或组件），用户自行登录 npm 并以 bootstrap 标签发布，随后发回两个包页面。GitHub 仓库已存在，不需再建；npm scope 与 GitHub 身份独立。用户随后配置两个 Trusted Publisher，没有向助手提供长期 npm Token。

两个仓库均准备 publish-npm.yml：手动 DRY_RUN 构建检查、PUBLISH_NEXT 通过 OIDC 发布 next；源码 private 标记只在 runner 临时副本移除。默认分支提供工作流手动入口，真正运行需要选择指定开发分支。不将普通 push 与发布绑定。具体 npm 授权界面和有效期限是当时环境要求，不能作为未来恒定规则。

## 5. 发布失败：操作失误与程序缺陷的区别

第一次两个 DRY_RUN 都失败。日志显示在 GitHub 默认 main 运行，违反工作流严格要求 feat/npm-accoding-preset 或 feat/companion-foundation；尚未构建，也未调用 npm 授权。

助手未经讨论把 main 上 DRY_RUN 改为自动检出开发分支，发布仍限制原分支，四处工作流均被修改。用户明确否定：“别这样乱改了，是我的错，我应该选正确的分支。你这个不是好办法。” 助手承认正常安全限制不应因一次误操作改变，按用户要求原样回退四份工作流并核对 blob SHA，其他文件不动。选正确分支后 dry-run 成功。

真正发布 Exam Kit 时又失败，但这次构建、打包、下载 .tgz 都成功；npm publish 将 release/xxx.tgz 相对路径误解析为 Git 规格，尝试 SSH 访问 GitHub，报 Permission denied (publickey)。这是有日志依据的脚本缺陷。助手只将发布参数改为 realpath 得到的绝对路径，并同步修复两个仓库相同命令，未改变分支、授权、标签或发布策略。用户随后报告两包发布成功，助手核对日志及 provenance。

首次公开预览：
- [@annouimo/c-exam-kit-preset](https://www.npmjs.com/package/@annouimo/c-exam-kit-preset) 0.6.4-next.0。
- [@annouimo/accoding-companion](https://www.npmjs.com/package/@annouimo/accoding-companion) 0.2.0-next.0。

两者均为 next，不是 latest。参见 [Exam Kit 发布](https://github.com/Annouimo/c-exam-kit/actions/runs/45114027360) 与 [Companion 发布](https://github.com/Annouimo/accoding-companion/actions/runs/45114100357)。

两次失败的不同处理是研究的重要部分：对于已确定的合理约束，先说明如何正确操作，不擅自引入机制；对于明确的实现错误，依据日志做范围有限的修复。

## 6. npm 发行成功与用户安装成功之间仍有距离

用户在 Mac 运行 install.sh --next，反馈只检查 Node，没有完成安装。没有完整错误日志，不能推断是镜像、权限、标签或具体脚本行造成。用户要求先绕过安装器手动 npm 安装，稍后再处理脚本。

主程序 npm install -g；Exam Kit 数据包用 npm --prefix 安装到程序扫描的版本化缓存目录，不是简单全局 npm 安装。用户随后报告能启动；助手后续以实际发行的数据包完成本地发现及模拟做题流程。安装器本身仍未通过实机验收。这说明真实双包下载可用、资源被程序发现、普通用户顺利安装是不同的验收层次。

本轮已经确定程序与资源独立发行、更新入口与日常做题分离的原则；后续 Go 启动器、离线资源包及 Routilet 统一管理器不属于这里已经完成的方案。
