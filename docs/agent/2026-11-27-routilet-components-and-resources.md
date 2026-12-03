# 从可选 Adapter 到独立 C Exam Kit：组件的分发边界

研究时段：2026-11-27 前后；整理于 2026-12-03。承接[Adapter 产品边界](2026-11-27-accoding-adapter-product-boundary.md)、[实施记录](2026-11-27-accoding-adapter-implementation.md)、[Routilet 发行与 Windows 验收](2026-11-27-routilet-distribution-and-windows.md)。本篇记录管理器接入与资源更新需求，不重复在线业务协议。

## 1. Adapter 不是另一个 GUI，但仍需要管理生命周期

用户报告 Windows 安装错误时指出 Adapter PR 已提交，要求审核。[Routilet #8](https://github.com/Routilet/routilet/pull/8) 提出独立组件 accoding-adapter，包 @routilet/accoding-adapter，沿用通道、安装、更新、修复、回退、禁用及卸载；安装不自动打开或退出启动器，不提供快捷方式。manifest v1 使用 adapter/protocol/platforms.path，校验平台与 SHA256，激活前离线 capabilities 握手。

新增 routilet-adapter-call/1：--adapter-call-probe、--adapter-available accoding-adapter、--adapter-stdio accoding-adapter。可用性是离线只读检测而非未来启动保证；实际调用在操作锁内重新校验并放置运行标记，释放锁后固定 --stdio 启动，原样转发 stdin/stdout，不接受任意参数、不解析业务、不自动安装。正常 EOF/退出回收标记，监督进程异常终止保守保留。继续使用轻量本地调用而非 IPC 总线、常驻服务或共享业务数据库；身份、评测、用户交互仍由 Adapter 与 Companion 各自处理。

助手认可架构，指出原 PR 将 Adapter 与独立应用平铺，与“启动器不是应用商店”有冲突。建议同页用分隔线划出可选组件，缩小图标及字号，起初提出可折叠。用户总体赞同但明确现阶段不折叠。最终固定展开，不新增一级导航、插件市场或折叠交互。不是推翻独立应用优先，而是出现真实组件需求后的调整。

助手建议有限脱敏的异常诊断；实际代码添加启动、退出和握手失败的阶段及退出错误，不持久化/展示原始 stderr，以免泄露账号、请求或响应内容。未实现通用 stderr 脱敏收集器。增加浏览器回归，验证组件安装不调用 Launch/Close、不能直接打开、无快捷方式、禁用后区域仍显示；同步 Windows 修复，避免并行 PR 覆盖改动。

## 2. 先修真实安装，再发行组件

原 PR [CI](https://github.com/Routilet/routilet/actions/runs/45980235521) 验证真实 @routilet/accoding-adapter 0.1.0-beta.1 安装、清单哈希及受保护 stdio；修改布局与同步 Windows 后 [CI 45981724424](https://github.com/Routilet/routilet/actions/runs/45981724424) 双平台通过。用户报告 v0.1.5 Windows 正常后，助手按此前安排将 #8 转出 draft、提升至 v0.1.6、合入 main（[0405ed8](https://github.com/Routilet/routilet/commit/0405ed8d8c6bf041a01e202e35ccdd500fca36d3)）。当时新任务尚未出现；后来核对 [正式发行 CI](https://github.com/Routilet/routilet/actions/runs/45983668781) 成功。

当时 Adapter 仅测试通道可安装。安装及离线握手成功不证明真实 Accoding 登录、导题、提交和评测成功，仍需联合验收。后来查阅新 Companion main 时 beta.3 候选已包含托管 Adapter 接入；不倒写为 Routilet 合并时已完成。

## 3. 用户追问：资源更新为什么还依赖程序发布？

用户问：“现在的状况，如果我们更新了c-exam-kit，软件能查到并更新吗？” 助手查明管理器 catalog 仅有 Companion、Observer、Adapter；新 Companion [beta.3 package.json](https://github.com/Routilet/companion/blob/34ab01accf17e09a2a163673abd443ad95f029b6/package.json) 固定依赖 @routilet/c-exam-kit 0.6.10。InstalledKit 从原生可执行文件所属包及嵌套/同级 node_modules 定位资源，严格匹配固定版本。仅发布 0.6.11 不会被管理器独立发现；重装同版 Companion 也无效。

固定依赖曾服务于初期可复现发行、离线使用及资源版本匹配（[原生生态记录](2026-11-27-companion-native-ecosystem.md)），不是从一开始就错误。但现在函数、算法、手册等资源需要独立维护，不应每次改动都重新编译发行 Companion。助手建议由 Routilet 独立安装、更新、回退、修复，不另建下载器，不在 Companion 运行时联网解析 npm。资源没有可执行入口，不能假装成普通应用或 Adapter。

已有工作区 .companion/resources/<version>/ 快照是兼容基础：新建文件用当前启用资源，旧源码仍按原 include/绑定快照编译、展开提交并匹配手册，更新不覆盖旧快照。没有资源时普通源码和已有快照仍可工作；新建需要 Kit 的 C 模板或无当前快照的手册需要资源。安装全局资源与改变旧代码是不同动作，延续早期反对以未 AC 判断可自动迁移的理由。助手提议将“可选组件”改为“组件”，因为 Kit 对部分功能并非纯可选。用户要求使用既有 Exam Kit 图标、为 Adapter 添加一致图标、修改并更新安装器、给 Companion 提 PR。

## 4. 图标及资源接口：不传递易失安装路径

Exam Kit 原赭色六单元收束图标直接复用。助手设计 Adapter 灰蓝底 #426780、连接色 #A8C5D5、浅色前景，128×128 画布、120×120 圆角 27 底板，两个端点汇至适配接口；统一归并母题。源文件和规范提交 [组织 main 32e9b16](https://github.com/Routilet/.github/commit/32e9b16706bc966927e54bd51b0043cf4b534ff6)，启动器保存副本。配色及形态为助手设计选择，未确认小尺寸真机效果。

[Routilet PR #10](https://github.com/Routilet/routilet/pull/10) 实现 v0.1.7：c-exam-kit 资源类型，同列于固定展开的“组件”区，独立安装/更新/回退/修复/禁用/卸载。默认窗口高度从 330 增至 380（助手实施决定）。资源不经 nativeEntry/probeAdapter，校验 npm 身份、版本、manifest schema 2（C99）、reference schema 1、组件依赖关系、许可证等，安装快照生成本地 SHA256 seal；seal 检测后续修改而非发布者签名。保留 pnpm 和 Windows 独立缓存策略。

新增 routilet-resource/1：--resource-probe、--resource-export c-exam-kit，返回 JSON（protocol、id、version、files，固定相对文件名映射至 base64 字节）。总原始数据上限 2 MiB；同一操作锁内读取和验证激活/启用状态、路径范围、文件类型、大小、schema、seal，释放锁再输出。不同于 Adapter 流式业务，Kit 是有界数据导出；不暴露因更新卸载而可能失效的安装路径，消费者不必长期占用安装快照。增加实际 npm Kit 安装/导出及合成回退、禁用、篡改拒绝、卸载测试。消费侧仍需完整业务 schema 校验，未来格式不兼容不能仅凭版本更新保证可用。

## 5. Companion 消费方式与未完成的验证

[Companion PR #13](https://github.com/Routilet/companion/pull/13) beta.4 候选移除固定 npm 依赖，启动时经 Routilet 0.1.7 获取副本，严格核对协议、ID、版本、文件白名单、大小及完整业务 schema；写入会话私有临时目录，正常退出清理。旧工作区快照不变；已开会话不因更新、禁用、卸载而改变，新会话读取新版。暂不做热更新或通用资源 SDK，无 manager 时允许显式开发预览路径，有 manager 的正式路径失败不隐式回退旧依赖。旧 InstalledKit 留作历史兼容测试，不参与新启动路径。

候选安装 CI 独立安装固定 0.6.10 测试资源，验证其不再为生产依赖；测试覆盖副本、版本不符、未知路径、缺许可证和清理。不是新管理器与 Companion 的实际联合验收。助手仅提 Companion PR，不合并、不发行；Routilet #10 合并为 [e96a904](https://github.com/Routilet/routilet/commit/e96a9047b6ee91d76d07fff9cd49a6f945d30f0e)，合并时完整 CI 仍进行，最后未确认正式发行完成。C Exam Kit 仓库未修改。

对话结束时，既有 beta.3 仍用固定依赖，只有 beta.4 审核、发行且配合新版 Routilet 才完整生效。更灵活的兼容范围、热更新、异常退出临时目录回收等没有本轮实测结论，不将后续可能的设计写成当时已决定。
