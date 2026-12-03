# 从先完善后端到先交付 GUI：发行门槛、故障与旧生态兼容

研究时段：2026 年 11 月 27 日前后，整理于 12 月 3 日。承接[真实题与布局分层](2026-11-27-observer-gui-real-data-layout.md)。本文截至维护者授权 0.2.0 并触发正式发行；不把之后其他 Routilet 项目迁移结果追认为此次对话中的决定。

## 1. 调整开发顺序，而不是取消所有测试

主体 GUI 获用户认可，助手最初建议下一步先真实题基准、引擎采集公平性和精简、双平台验收、工程清理、Companion 联调，最后发布 0.2.0。用户问能否先发新版再迭代。助手同意先交付，把全面性能基准、采集预算、身份/AST 精简、旧 TUI 删除、非必要 UI 优化延后，先集中做发行工程与必要验证。最初提出 0.2.0-beta.1 → 实际使用及 Companion 联调 → 0.2.0 → 后续优化；正式版仍由维护者另行决定。

此时旧 npm latest 为 0.1.2，原发行脚本从 cmd/c-observer 跨编译四平台 TUI；不能只改 VERSION 就当作 GUI 发布。新版是系统 WebView 原生构建，支持范围缩为 Apple Silicon Mac 和 Windows 11 x64。旧 TUI 源码暂留，不作为新版发行入口；旧 0.1.x 包继续可安装。独立 ZIP 与 npm 使用同一批原生产物；npm 仍是分发而非运行时，用户无需 Node 或额外安装器。不改课程工具链和资源包，不提前修改 Companion。Mac APP ad-hoc 签名未公证，Windows GUI EXE 无额外控制台。

## 2. 从开发预览变为真实包

[c115c7b](https://github.com/Routilet/c-observer/commit/c115c7ba2f438a057ebcc6f83670af044cbe82b0) 重构 publish-npm.yml、打包和许可收集：一次共享前端构建、Go 依赖检查；原生 runner 执行真实引擎和应用测试、构建；保留 Mac APP 签名文件，npm manifest v1 按平台提供真正相对入口、版本和 SHA256；实际安装 tarball 再执行 --version / --capabilities，Mac 验签；保留 session v1。无 npm 生命周期安装脚本。前端实际打包依赖及原生 Go 依赖收集上游许可，缺失不随意补写；ZIP 与 tarball 保留许可及校验文件。更新正式名称、安装说明，移除被新发行流程替代的旧 TUI CI。GUI 入口仍在 gui/，旧 cmd 暂留，并未完成工程清理。

PREVIEW_VERSION 声明 beta.1，VERSION 保持 0.1.2。预检 [45944740084](https://github.com/Routilet/c-observer/actions/runs/45944740084) 共享测试通过，Windows 真引擎和构建成功，Mac 普通应用、取消、异常、全局和指针/字符串测试通过，唯大型数组 TestRealObservation 失败：LLDB variables 请求超时。不是已证明的权限或应用崩溃。锁文件最初仅在 CI 生成；从真实预检日志的 base64 数据提取 go.mod、go.sum 与 package-lock.json（90 个 package entries），不伪造校验值。随后提交固定依赖，发布要求 npm ci / go mod tidy 无差异、Go 只读构建。

用户明确“你直接公开发布吧，现在发布的是beta版，对正式版影响不大。到时候我测试一下beta版。” 因此 Windows 完整 GUI 真机验收后置，自动原生测试和安装门槛仍在。助手针对 Mac 唯一的大数组变量请求超时设计一次限定重试，其他失败或重试失败不放行。不以预检成功替代实机验收；前一次失败及潜在采集性能问题保留到说明。GitHub 连接不提供工作流手动 dispatch，助手选择使 main PREVIEW_VERSION 的变更触发 next，固定 version 并禁止覆盖已发行包。这是为完成本次授权选择的实施方式，不是用户主动要求所有以后提交自动发布。

[PR #18](https://github.com/Routilet/c-observer/pull/18) 合入 main（765f1da），旧 stable VERSION 不变。连续两次 workflow 语法失败均未进入构建，原因是助手在生成 shell 替换文本时错误处理带 $ 的替换串，第一次修补又留下重复 job；最终从原工作流重建并检查唯一 job 名、完整重试命令，[5eec9bd](https://github.com/Routilet/c-observer/commit/5eec9bdc218957e78717ea15a5e57d3135d7a68a) 成功触发 [45945293507](https://github.com/Routilet/c-observer/actions/runs/45945293507)。此次两个平台真实测试、原生构建、npm 安装、签名及 SHA256 全部通过。由此获得可用发行产物，不声称已完成学生机器的 GUI 测试。

## 3. 两次“发布失败”是不同故障

用户看到第一次最终发布失败，怀疑权限。助手查日志发现 npm error 128，git ls-remote 访问 ssh://git@github.com/release/routilet-c-observer-0.2.0-beta.1.tgz.git，Permission denied (publickey)。实际是助手写 npm publish release/*.tgz 时缺少 ./，npm 将相对路径解释为 GitHub 简写，误走 SSH，不是 npm Trusted Publishing 权限被拒绝。应显式本地路径，确认只匹配一个包再发布。

用户此前强调 Actions 成本，修复 [3cbea7d](https://github.com/Routilet/c-observer/commit/3cbea7df4c2076c1b69f013daa4a7973025a6327) 没有再运行两套原生构建，而限定本次恢复：检查旧运行是指定 main SHA、其余七个 job 全成功、仅 publish 失败，再下载同一 observer-release-0.2.0-beta.1 artifact（15175020400），重校 SHA256，GitHub tag 指向原始产物对应源 commit，不重复发布已存在版本。新的 [45947130246](https://github.com/Routilet/c-observer/actions/runs/45947130246) 计划与恢复通过，跳过重复构建。

第二次用户怀疑访问文件问题。日志确证压缩包、两个 ZIP 的 SHA256 成功，npm 识别本地 tarball、用 next/public 发布并生成 provenance，输出 + @routilet/c-observer@0.2.0-beta.1。包约 7.8 MB，解压 19.3 MB，含完整 APP 和 Windows EXE；不是小型 WebView 实验大小。随后 gh release create 得到 HTTP 403 Resource not accessible by integration，因而整个 job 仍显示失败。npm 已接受发布请求，公开 registry 最终可安装状态在当时未独立核验。

权限日志有 Contents: write；助手推测创建指向修改过工作流的提交的标签/Release 可能受额外 Workflows 权限限制，与 GitHub 官方说明相符，但没有证据确定仓库或组织具体策略。不应把这个 403 写成已确认的唯一根因，也无需为第一种路径错误配置 SSH key。助手建议不引入长期 PAT，必要时维护者用已验证 artifact 手动创建 GitHub Pre-release；当时未创建 Release，也未再次 npm publish。此次经验是发布结果必须分渠道判断，GitHub Release 缺失不能推出 npm 包不存在，反之亦然。自动化日志、实际 registry 和真实安装分别提供不同证据。

## 4. 用户提前批准正式版，兼容性取决于依赖关系

用户接着说“你发布一个正式版吧，我觉得可以了。不过，这次是不是不兼容旧版启动器的？” 这再次调整发行条件：不等待完整 Companion GUI 联调或 Windows 人工业务验收，先正式发行独立 Observer；不是补齐了先前计划所有证据。

助手实际检查旧 Routilet/accoding-companion main [95541ea](https://github.com/Routilet/accoding-companion/commit/95541ea4231d1ea53c514bf89ce52ebccd53d2ac)：Companion 0.2.8 的 optionalDependencies 为 @routilet/c-observer ^0.1.0；Launcher VERSION 0.3.0。^0.1.0 仅接受 >=0.1.0 且 <0.2.0 的稳定兼容版本，新 Observer 0.2.0 即使成为 latest，也不会使旧 Companion 自动解析成新 GUI。旧 Launcher v1 安装 Companion、Exam Kit 指定稳定版本，Observer 随依赖解析；v2 候选安装按 Companion 根版本生成锁文件，npm install/update 后检查 --installation-info，只有 required 组件不 ready 才阻断安装。Observer 为可选，缺少或平台不支持不影响普通评测。不能把新的 Observer 直接装到旧安装中就称为正常升级。

旧 Companion 动态解析 manifest.json（schemaVersion 1、sessionSchemaVersions 1），按 platform-arch 的相对入口定位并校验路径边界，以 --capabilities 探测实际支持；不会硬编码旧 TUI 的二进制路径。Mac APP 内的入口路径含空格也可作为单个 argv 参数执行。旧程序 prepareObservation 冻结同一次装配源码和样例，按 feature 传 comparison/backend，spawn --session、inherit stdio、等待 close 再清理临时文件，原本为终端 TUI 设计，完整 GUI 退出/恢复和终端信号行为尚需实际测试。已有原生 npm 安装 --capabilities 检查，不等于这条真实业务链路通过。

因此当时判断旧 Launcher 本身不必重新发行；要让旧生态默认使用新 GUI，需后续 Companion 更新依赖范围（助手建议 0.2.9、^0.2.0）与联调，Exam Kit 不变。独立 Observer 可以先发，旧学生环境不被自动跨不兼容的 0.x 版本边界。新版只包含两平台，旧 Intel Mac/Linux 用户仍有历史 TUI；未来 Companion 更新需明确不支持平台的降级。这里讨论的是当时旧 npm/Launcher 生态，不是后来独立 Routilet 管理器和可选应用关系；后续发展见[原生生态记录](2026-11-27-companion-native-ecosystem.md)。

## 5. 正式发行触发与对话的结束边界

[1558805](https://github.com/Routilet/c-observer/commit/155880571eed1e974e9d5e00f2cf48f48a66fff8) 将 VERSION 更新为 0.2.0、更新用户说明和发行规范；移除一次性 beta 恢复逻辑，main 的 VERSION 变更触发 PUBLISH_LATEST，PREVIEW_VERSION 触发 next，已发行跳过，保留所有原生测试及固定依赖。npm 发布与 GitHub Release 拆为独立 job，后者尝试给本次验证源码建标签并创建 Release，失败保留校验产物、明确人工恢复，不把 GitHub 权限扩大为长期访问令牌。发布正式版需重新构建嵌入正式版本号，不把 beta 二进制直接改文件名冒充 stable。

正式 [45955150115](https://github.com/Routilet/c-observer/actions/runs/45955150115) 已启动，当时仅查到计划阶段进行中。原对话结束时尚未确认 npm latest 0.2.0 可安装或 GitHub Release 创建成功。没有改 Companion、Launcher、C Exam Kit 的仓库，0.2.9 是建议不是已发布版本；没有执行全面后端审计、采集优化或删除全部旧代码。用户先发行再迭代的取舍体现真实反馈的优先级，不能倒写成所有原有测试要求已经满足。
