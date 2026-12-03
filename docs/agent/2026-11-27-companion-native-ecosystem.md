# 原生 Companion 的生态分工、跨应用调用与真实分发

研究时段：2026-11-27 前后；整理于 2026-12-03。承接[文件优先重构](2026-11-27-companion-file-first-reconstruction.md)。这里记录本次讨论中实际确认的边界、设计修正与发行过程，不是现行跨应用规范或以后发行的授权。

## 1. 产品解耦与仓库解耦是否应同时进行

用户问是否新开一个 npm 仓库，例如 companion、accoding 放另一仓库，还是继续集成在一个仓库但解耦。助手核对当时旧仓库的 @routilet/accoding-companion、Node 22/TS、Exam Kit 依赖、可选 Observer 依赖，以及组织共同决策中产品名称和迁移安排后，推荐新建 Routilet/companion 与 @routilet/companion，旧 accoding-companion 保留，不直接重命名或覆盖旧用户。未来 Accoding Adapter 为独立项目和包，用户体验可以协同，独立更新和可选安装不必依赖通用插件框架。

这里区分了本地功能和平台业务的耦合：普通源码、样例、编译、手册不依赖 Accoding；账号、比赛/题面、提交等平台能力可再加入。将本地核心、平台适配写在同一仓库也能做到一定模块化，但新产品已改变用户入口、运行时和发行边界，独立新仓库较便于干净迁移和旧版共存。仓库拆分不是要求马上实现 Adapter。Exam Kit 是必要的版本资源依赖，不在管理器里作为可启动程序；Observer 是独立可选程序，不随 Companion 自动安装。

用户要求两个 npm 包的占位初始化发布及 Trusted GitHub Action 发布模板。助手最初误解成完整原生发行 workflow，给出尚未实现构建脚本的模板；用户纠正为占位与 trusted publisher 配置。第二次给出 0.0.0 占位、placeholder 标签、两个包的组织/仓库/ release.yml 配置及最小 OIDC 示例。用户随后明确已配好；助手并未替用户登录 npm。配置细节和有效期限不应当作永久 npm 规则。这里的 Adapter 只是预留，并未在本轮实现或发行可用功能。

## 2. Routilet 已有管理机制，新增的是最小调用面

用户问 Routilet 集成是否只需接入。核对当时 catalog、manifest v1、激活记录、pnpm install、运行标记及清理逻辑后，助手认为安装、更新、回退、卸载等无需重新实现；主要是 Companion 的包目录项及可选应用调用。用户追问具体怎么跨应用调用。

已有 --open-app ID 快捷方式及 --supervise 进程保护安装快照；macOS 当时通过 open -n -W，Windows 直接 exec。讨论选择命令行参数传递 + 本地 session JSON + 现有 Routilet 监督进程，而非 HTTP/WebSocket、常驻服务、RPC 总线或共享数据库。观察器负责理解 session，管理器只负责安全选择、验证并启动原生入口；不读取业务文件。

拟定用法：

    routilet --app-call-probe
    routilet --open-app observer --wait -- --session /absolute/path/session.json
    routilet --query-app observer -- --capabilities

稳定应用 ID 与 npm 包名分离，-- 后原样透传。等待实际进程退出才清理会话；查询仅允许有限能力/版本命令，不自动安装或联网。管理器在操作锁内选择激活快照、校验平台/manifest/SHA256 并创建运行标记，释放锁后等待。运行期间可更新/卸载，但保留正在使用的快照。异常监督进程死亡时保守保留标记。独立 Companion 没有 Observer 时仍可正常测试。

助手初步建议向子应用注入稳定 bootstrap 路径。实施核对发现旧 bootstrap 不识别新增命令，因此改为 ROUTILET_EXECUTABLE 注入本次支持协议的管理器实际路径，ROUTILET_BOOTSTRAP 另保留初始入口；每次应用启动重新读取，不应持久化或称为永久稳定入口。旧管理器快照保留，未来清理需考虑正在调用的路径。macOS 为保持 argv、env 与真实退出状态改为直接执行 APP 内部原生入口，而不是把 open -W 的退出当作应用退出；Dock、窗口激活需要真机确认。查询与启动之间可能更新，不声称原子绑定同一 Observer 版本。

用户要求先更新 Routilet 提 PR。实施 [Routilet PR #6](https://github.com/Routilet/routilet/pull/6)，与同时进行的 v0.1.2 交互 PR #5 协调；新增原生 fixture、真实 Observer 能力查询、中文路径、退出码和运行期间卸载/清理验证。初次报告 CI 正在运行，之后已确认通过；后续本次对话查到 v0.1.3 已发布并具备 Companion 安装入口、测试通道及 app-call/1。不要将这次最终看到的状态倒写为第一次提交时即已发布。协议见 [app-calls.md](https://github.com/Routilet/routilet/blob/v0.1.3/docs/app-calls.md)。

## 3. 分阶段收尾：从旧开发栈迁移，而非继续堆功能

用户要求梳理剩余工作。助手将原阶段 00–06 归并为 A 工程迁移和遗留修复、B 原生发行与生态联动、C 真机验收及正式版。暂缓 Adapter、通用插件、公共 UI 库、旧数据自动迁移及 Observer/Exam Kit 更名；先让新版真实可用。

阶段 05 Windows CI 成功、macOS 能力测试失败。错误原因经正式 Observer 代码核对为能力响应使用 gdb-mi/lldb-dap，而 session.backend 使用 gdb/lldb；两种名称混用。修复验证并增加详细错误提示，原仓库双平台 CI 通过。没有为此重新发布 Observer。

用户要求执行后，确认 Routilet/companion 新仓库已存在但为空；初始化 README 并以迁移 PR 审核。next/ 下 Go、Wails 前端、CLI、测试、设计文档与原型迁至根；Go module 路径更新，旧 TUI、OJ 逻辑和旧发行脚本不迁入。接口中断后分批提交，核对 39 个原工程文件无遗漏、仅四处因 module 路径改变有内容差异。初版迁移 CI 通过后，比较两个平台构建产物中的 go.mod、go.sum、package-lock.json，三者分别字节一致，提交真实锁文件并使用 npm ci / Go 只读检查，而非猜测校验值。[迁移 PR #1](https://github.com/Routilet/companion/pull/1)。

阶段 B [PR #2](https://github.com/Routilet/companion/pull/2) 将正式手动选择资源目录替换为自动发现。Exam Kit 0.6.10 是固定 npm 依赖；从自身可执行真实路径所属包及其嵌套/同级 node_modules（包括 pnpm virtual store）定位、校验，不扫描用户目录，不在运行中下载。已有源码版本快照不被安装升级改变。Observer 通过注入的 Routilet 入口查询能力再启动独立窗口，失败等待不明确时保留冻结会话文件。预览阶段的直接能力检查仅供开发测试。

## 4. 原生包、图标与 CI 安装试验

原生发行采用 Windows x64 EXE 和 Apple Silicon APP、现有品牌 SVG 生成 ICO/ICNS、第三方许可证、manifest v1 中平台入口及 SHA256；两个平台构建后合成一个 npm tarball，再按实际安装流程检验包入口、版本、依赖及签名。无 npm 生命周期安装脚本，无用户端 Node.js。macOS 使用 ad-hoc 签名，不宣称公证或可信签名。正式包与候选 tarball 的验证在 CI 完成，系统 WebView 仍需实际使用。

用户指出“有设计好的图标，你怎么不用？另外，CI失败了。” 核查发现已提交 SVG 与组织设计源字节相同，ICO/ICNS 也已生成；但漏了界面及 Wails 运行时设置，助手前一回复还使用图片搜索作为示意，容易造成误解。修复统一使用正式 SVG（标题栏、README、运行时 PNG、平台原生图标），没有重新设计。对话中的示意图不等于正式 SVG 渲染或原生截图。

CI 日志表明原生双平台构建与 npm 打包已通过，失败在实际安装测试：误假定 pnpm 12.22.0 具有 bin/pnpm.cjs 内部入口。改用与 Routilet 一致的固定原生 pnpm 下载、校验值和 install 参数，隔离 npm 配置，并验证安装后的 APP 签名。不为适应测试脚本而变更真正的管理器安装机制。修复提交 [802e9e6](https://github.com/Routilet/companion/commit/802e9e6420c3ab6bfc443c96f5a11a3a6740ee95)。

## 5. 预发行用于真实使用，而非以 CI 代替体验

用户明确要求合并并发布测试版，自己在测试版内真实验收。GitHub 连接没有手动 dispatch 能力，助手选择对本次已授权的 0.1.0-beta.1 增加限定 main push 自动发布条件；仅所有构建和实际安装检查通过才发布 next，已存在版本不重复发布或改标签，其他版本仍需手动授权。这是助手为当次操作限制采取的具体方案，不是用户已经认可常规自动发布策略。合并时修复后的分支完整 CI 尚未结束，依赖主分支最终检查作为发行门禁；不应写成先确认全部检查再合并。

先合并 #2 到迁移分支，再合并 #1 到 main（4f57d8ecd92324d8c99b8d2bb0ce3e9b3f1eb6a7），[beta.1 主分支流水线](https://github.com/Routilet/companion/actions/runs/45968313129) 后续查到成功。Routilet v0.1.3 已具备入口，无需额外改管理器；用户可切换测试通道安装，Exam Kit 随依赖提供，Observer 单独可选。旧 Accoding Companion 不变；不提升正式 latest。

首次测试版很快暴露三个按钮及界面布局问题。原生安装成功证明了分发，不证明交互正确；后续研究见[beta 工作区记录](2026-11-27-companion-beta-workspace.md)。
