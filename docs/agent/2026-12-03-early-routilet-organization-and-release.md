# 从个人工具到 Routilet 组织：命名、发行身份与维护边界

整理日期：2026-12-03。研究阶段为旧 Accoding Companion 0.2.7、Exam Kit 0.6.10、Observer 0.1.0 预览版的组织迁移时期，早于独立 Routilet 安装管理器的形成。承接[早期双包分发](2026-12-03-early-companion-distribution.md)及[首次使用与发行职责](2026-11-24-companion-first-use-and-release.md)。本文保留当时的命名决定、迁移设计、实际操作与未决事项，不用后来生态中的产品名称及架构替换历史认识，也不作为当前发版或删除分支的操作清单。

## 1. 为什么组织迁移不只是修改仓库地址

此前课程辅助工具已从单个考试脚手架发展为四个独立项目。用户将个人账号下的仓库迁入 Routilet 组织，讨论组织主页、公开身份、各仓库与分发渠道的协调。助手拟定的组织描述是“面向编程学习的轻量辅助工具。我们希望减少学生在编程过程中需要完成的重复性工作，让更多精力投入程序设计本身。” 此时的 Routilet 首先是共同组织品牌，不是一个已经实现的桌面管理器。

初步区分：Companion 服务 Accoding 课程操作；Exam Kit 提供基础函数、算法、输入输出及手册资源；Observer 观察程序执行和变量变化，既可独立使用又可由 Companion 调用；Toolbox 面向较丰富的独立 C 编程工具需求。助手认为 Exam Kit 与 Toolbox 有一定内容重叠，应靠实际受众、功能复杂度及使用方式区分，而非为了名字整齐强行拆分或统一架构。这是讨论中的产品定位建议，并非已重新划定所有组件归属。

最初的组织迁移保持 npm 旧名及发行版本，先修正 repository/homepage/bugs、README、工作流中的 GitHub 所属组织和 Go module。保留作者与许可、用户数据路径、Keychain 标识。分别建立 Companion [#21](https://github.com/Routilet/accoding-companion/pull/21)、Exam Kit [#14](https://github.com/Routilet/c-exam-kit/pull/14)、Toolbox [#10](https://github.com/Routilet/c-toolbox/pull/10)、Observer [#4](https://github.com/Routilet/c-observer/pull/4)，当时先做独立迁移 PR，不立即合并或发版。

Observer 的实际发行配置在 feat/tui 而非 main。用户纠正助手两次，促使检查完整开发分支，不以主分支不存在 npm 文件推断整个项目没有发行能力。Observer npm 打包与发布元数据另建 [#5](https://github.com/Routilet/c-observer/pull/5) 指向 feat/tui，避免为组织迁移顺便把尚在开发的观察器功能带进 main。空的 .github 仓库最初不能从不存在的 main 创建审核分支，组织首页草稿未写入；About、Topics 等设置亦未代为修改。

## 2. GitHub 与 npm 身份独立：是否值得同时迁移

用户问是否有必要连 npm 发行也改成新的。助手比较了保持 @annouimo（旧启动器无需适配，但组织与发行身份不一致）与创建 @routilet（发行体系统一，但名称变化意味着新包、旧用户不能自然跟随）。建议趁使用规模尚小调整一次，不永久维护两套同样的正式发行。没有掌握实际旧包用户数，不应把“用户很少”当成已验证数据。

用户决定创建新 npm 组织，并反馈创建完成。沿用个人维护账号、免费公开包组织，不增加不必要的团队权限或长期 token。此时先计划 @routilet/accoding-companion、@routilet/c-exam-kit-preset、@routilet/c-observer，Toolbox 继续使用 GitHub Release，不为了品牌统一额外做 npm 包。

用户在首次发行前主动叫停，询问是否还有包名、仓库名值得调整。助手认为当前窗口改名成本低，但不应大规模重命名：Accoding Companion 指明平台与辅助工具角色、不限制为 C；C Observer 强调观察而不是复杂调试器；C Toolbox 保留。Exam Kit 已从单独的考试脚手架发展为课程代码资源与手册，c-course-kit 能扩大语义、c-preset 能准确描述当前技术形式，但未必值得改产品名称。最后提出去掉新 npm 名的 -preset：当前分发形式不必变成产品永久身份；只有确实存在多个发行物时才使用 -core、-cli、-preset 等区分后缀。用户要求执行这一简单调整及合并迁移 PR。

此阶段定稿为原四个 GitHub 仓库名不变、新 npm 包为 @routilet/c-exam-kit、@routilet/accoding-companion、@routilet/c-observer；命令仍为 accoding、c-observer。不要把这里的命名决定与后来去掉 Accoding、C 前缀或独立管理器的设计混为一谈。

## 3. 改名真正影响的是既有安装和资源，而非工作区内容

旧版 Go Launcher 的两个 npm 包名直接写在代码里，安装目录由 current 指针选择 packages/release-* 下完整的 CLI 与资源包。直接替换常量会使新版启动器把旧安装认作未安装，断网时学生甚至不能进入本来可用的课程。助手因此在 #21 中保留两种完整安装的识别，优先新 scope，按实际安装选择 CLI 和传给 Companion 的 ACCODING_PRESET_PACKAGE。

新 launcher 检查新发行渠道；只有两个新包均有稳定版本、且不低于原安装版本时才提供迁移选项。即使新旧包版本号相同也能迁移。经用户确认后下载到候选 release 目录，验证元数据、入口和 CLI 版本再切换 current；失败不删除旧安装或课程。旧安装离线仍可启动。新包名从 c-exam-kit-preset 简化为 c-exam-kit 时，旧包映射必须保持原来的 @annouimo/c-exam-kit-preset，不能仅做字符串替换 scope。脚本入口保留离线启动旧 CLI 的回退；全局 npm 的同名 accoding 命令可能冲突，提示手动移除旧 CLI 再安装，不强制覆盖或删除原资源。原生启动器独立安装目录不受全局命令冲突影响。

Companion 的资源发现兼容新旧包元数据、全局安装、启动器指定路径及历史 per-version 缓存；同版本优先新包，仍可查找旧版本。增加旧安装识别、相同版本迁移、拒绝降级、旧资源保留及工作区源码不变等回归测试。课程快照、登录状态和编译器配置不随 npm 身份改变；安装新版资源与更新现有题目仍是不同操作。这里的兼容性是实现与测试目标，不能从它推断所有真实用户都已完成升级。

已经发行的旧启动器不认识新 scope，无法靠自身现有更新逻辑发现新软件，必须重新下载一次新版 ZIP。此前提出的“迁移一次而非长期双套发行”仍有用户端成本。旧 npm 包历史版本保留，不撤回，也不在新分发真正可用之前删除旧程序或添加弃用提示。

## 4. 开发分支也有依赖关系，迁移不应阻断它们

检查 Companion feat/observer-integration 发现该分支已有 Exam Kit 普通 npm 依赖（原 ^0.6.9）、运行时包解析及 Observer 独立原生进程调用。主分支的 launcher 双包逻辑与这条开发分支的依赖解析并不完全相同。助手单独建立 [#22](https://github.com/Routilet/accoding-companion/pull/22)，将 Exam Kit 依赖改为 @routilet/c-exam-kit ^0.6.10，Observer 优先新包、兼容旧包；保留已有能力查询、会话协议、开发路径覆盖及资源发现方式。不提前加入未验收的 Observer 可选依赖。

新资源包尚未发布时合并 #22 会使 npm install 无法解析依赖。因此虽然用户随后授权合并迁移 PR，助手仍暂缓这一项，说明前置条件。后续集成还需要协调 package.json 和 preset-manager.ts 的共同修改，不能简单覆盖其中一套功能。

Exam Kit #14 已在改名时合并，另以 [#15](https://github.com/Routilet/c-exam-kit/pull/15) 完成新包名。Companion #21、Toolbox #10、Observer #4 合入各自 main，Observer #5 合入 feat/tui。为避免 Go module 和内部 import 在未来合并时冲突，助手又以 [#6](https://github.com/Routilet/c-observer/pull/6) 同步 main 的迁移历史到 feat/tui，保留其功能和发行逻辑。没有把 Observer 功能 PR #1 直接合入 main。此阶段仅观察到迁移已合并和构建通过，不代表 Observer 功能已定稿。

## 5. 发行渠道的设计：首次手动与后续 OIDC

本次不使用无实际功能的占位包作为首发建议，而是使用经过 CI 验收的真实 tarball 创建新 npm 包，再由维护者配置新包的 Trusted Publishing。与早期为建立可信发行而创建 bootstrap 占位包的实践不同，这次稳定软件已经存在，可以直接准备有实际用途的发行物。保留版本线，不因 scope 更换重置为 0.0.0，也不为验证授权重复发布已占用版本。

用户问“next，还是 stable”。助手说明稳定默认标签是 latest，stable 是没有特殊默认地位的自定义标签；变更发行身份不等于把成熟产品重新变成预览版。因此建议 Exam Kit 0.6.10 和 Companion 0.2.7 发布 latest（旧 native launcher 的更新检查依赖 latest），Observer 0.1.0-beta.2 继续 next。Observer 原有 DRY_RUN 为 private tarball，真正手动首发需要 BOOTSTRAP_PACK 或原有指定 PR 的可发布预览产物，不能用 private 预检包代替。

用户要求合并 PR 并将 Actions 跑好，准备自己首次发布。GitHub 连接没有手动 dispatch 接口；助手在两个稳定包的工作流加入 main 包元数据/工作流变化触发的自动构建，正式 npm 发布和 launcher Release 仍要求 main 上显式 workflow_dispatch 及指定 PUBLISH 模式。这是此次为准备首发产物所采取的实现选择，不是用户已决定所有项目今后每次 push 都要打包或自动发行。仍保留源码 private 标记，仅 runner 临时副本可发布。

实际验收后来确认全部成功：
- [Exam Kit 发行构建](https://github.com/Routilet/c-exam-kit/actions/runs/45748111393)：C99 组件测试、资源与 tarball 校验；正式 npm 发布跳过。
- [Companion 发行构建](https://github.com/Routilet/accoding-companion/actions/runs/45748132401)：CLI 构建及测试、三平台启动器测试、四架构 ZIP；npm 和 GitHub Release 正式步骤跳过。
- [Observer 预览构建](https://github.com/Routilet/c-observer/actions/runs/45748356235)：三平台实际安装及预览包验证；OIDC 发布跳过。[Go module 验证](https://github.com/Routilet/c-observer/actions/runs/45748356273) Windows、macOS、Linux 三平台测试成功。
- [Toolbox 构建](https://github.com/Routilet/c-toolbox/actions/runs/45748118883)：五组测试及打包成功；既有最新 Release 仍为 0.11.0。

用户询问并取得首发命令、可信发布者字段的可复制表单，随后报告三包配置完成。三个包的 GitHub owner 为 Routilet，repository 分别 c-exam-kit、accoding-companion、c-observer，workflow 为 publish-npm.yml，不使用 environment，不保存长期 NPM_TOKEN。工作流均有 id-token: write、公开 Registry、包名和 repository 校验。此时 Observer 工作流仍只在 feat/tui，正式 PUBLISH_NEXT 需要 main。

助手能读 GitHub 工作流及构建记录，但没有用户 npm 私有设置的读权限，也未成功独立核实公开 Registry 元数据。用户反馈、工作流匹配、真实 OIDC 发行成功是三个不同层次的证据。曾建议用 npm view 与 npm trust list 核对；当时提到新授权有效期，不能视为永久有效的 npm 规则。未为验证授权另发无意义版本。最后核查时 Companion 最新公开启动器仍为 v0.2.6，v0.2.7 ZIP 已构建但未正式发行；#22 尚未合并，Observer 正式发布工作流尚待功能合并，真实旧用户升级也未验证。组织主页、公共维护规范、旧包弃用及旧授权清理留到后续。不能把这轮用户报告与 CI 成功概括成全部迁移已闭环。

## 6. 从迁移收尾发现分支生命周期管理问题

用户后来提出：许多 PR 已合并，但过去忘记开启自动删除分支，现在希望检查整个组织并清理。此时审计所见仍是旧生态的四个项目和空 .github，而非后来更多仓库形成后的状态。

助手从 GitHub 安装可访问仓库列表确认 5 个仓库，读取默认分支、保护标记、HEAD SHA、全部 PR、自动删除设置和必要的 commit compare。四个代码仓库均已开启 delete_branch_on_merge，空 .github 尚未开启。自动删除设置不等于过去遗留分支已被删除。

当时共有 82 条分支，第一轮建议删除 48 条：Companion 20/37、Exam Kit 14/24、Toolbox 10/11、Observer 4/10，空 .github 为 0。44 条具有已合并 PR 且当前 HEAD 与当时 PR 的 HEAD 完全一致；另 4 条没有匹配已合并 PR，但提交已全部进入 main。排除默认分支、受保护分支、未关闭 PR 的 head 和 base。尤其不能仅因曾经合并过同名 PR 就删除：Exam Kit fix/windows-tmpfile-permission 的当前 HEAD 又有 2 个 main 未包含的提交；feat/c-toolbox-prototype 尚有 18 个。Companion integration/next-release 及 launcher-v2、observer-integration 是未关闭的开发工作。Exam Kit feat/lightweight-io-standalone-preset 即使自身未作为开放 PR 的 head，也是 #4 的 base。Observer 的 GDB、identity 等分支已被 feat/tui 包含，仍可能是并行开发入口，第一轮保留。旧 publish/* 分支不少只包含临时发布 workflow，但也有独有提交，暂不与已合并分支混在一起删除。

工具只能读取、创建和更新 Git ref，没有删除分支接口。助手提供 routilet-branch-cleanup.py（对话附件），固定上述 48 条分支与 SHA/PR 号，默认只读；gh API 分页复查默认分支、保护标记、HEAD、开放 PR、合并提交可达性，--apply 后需输入 DELETE，真正删除前再复查并通过 Git 显式 force-with-lease 防止 HEAD 在检查后改变。脚本使用临时空 Git 仓库及 gh 认证，不需要克隆各项目，也不删除 tag、Release 或其他候选分支。通过语法检查不等于已在用户凭据环境实际删除，未观察到用户执行结果，因此这 48 条是当时的候选而不是已清理数量。候选名单不应在后来变化的仓库中不经复查直接复用。
