# 从清晰的 ZIP 入口到 Windows 真机安装验收

研究时段：2026-11-27 前后；整理于 2026-12-03。承接[独立启动器交互](2026-11-27-routilet-launcher-interaction.md)。早期脚本、中文路径和工具链问题见[原生启动器与资源包 v2](2026-11-24-native-launcher-and-preset-v2.md)；本篇记录 v0.1.4–0.1.5 的另一类 Windows 问题。

## 1. 发行包也是用户界面

用户发现 Windows ZIP 将 Routilet.exe、pnpm.exe、README 与许可证平铺，新手可能不知道应双击哪一个，先要求讨论。助手比较单一 EXE 加 runtime 目录、将 pnpm 嵌入 EXE（仍须释放到磁盘、校验及处理占用）、正式安装器（增加安装路径、覆盖、卸载、快捷方式等职责）。现阶段选择第一种，不因减少可见文件而增加安装器复杂度。

Windows ZIP 自带稳定的 Routilet/ 顶层目录，根内只有 Routilet.exe、中文使用说明.txt 和 runtime/；pnpm.exe 与许可证移入 runtime/。不靠隐藏属性，不将开发 README 当学生说明。说明只讲完整解压、双击入口、从 Routilet 安装/打开/更新应用、不要单独移动 EXE 或删除 runtime。首次安装需联网，已安装程序可离线启动。Mac 利用 APP 封装 pnpm、图标与许可证，下载改 ZIP（ditto 保留权限及签名）。用户同意方案，暂不做 MSI、DMG 或单 EXE。Windows pnpm 定位支持新 runtime/ 和旧同级布局；此少量兼容是助手方案，不与此前用户不要求旧 CLI 兼容矛盾。

## 2. 实际管理需求：去重和禁用

用户同时报告 Windows 安装失败，只有 The system cannot find the path specified.；指出打开数据目录有两个入口，建议只留设置中的；询问能否开发“禁用”。助手将安装故障列为高优先级，指出原错误不含阶段及路径，无法判断是 pnpm、工作目录、清单还是目录链接，不能用 CI 成功否认本机问题。

助手提出禁用是保留安装、暂停使用，而非卸载或隐藏：状态独立于 activation.json，仍显示在列表并可启用、降低视觉权重；未安装应用也可禁用。停止远程版本检查，禁止新的安装、更新、修复、回退、启动及跨应用调用；仍能卸载，保留课程数据、快照及已运行实例，不强制结束进程；Routilet 自身不可禁用，无需确认。仅前端隐藏按钮并不足够。用户同意先执行，稍后 Windows 实验。

实际用每个应用目录的 disabled.json 标记，而非最初示例中的全局 disabledApps 数组；在操作锁内变更。这是用户偏好而非安全沙箱，旧管理器和绕过 Routilet 直接执行底层文件不受约束。数据目录仅留设置入口。[PR #7](https://github.com/Routilet/routilet/pull/7) 合并为 v0.1.4，保持 npm Manager 格式及自更新协议，增加安装阶段、路径错误、pnpm 预检；从最终 ZIP 解压至中文、空格及深层路径，用真实发行二进制测试安装和自更新。尚未确认用户故障根因。

## 3. CI 本身的缺陷：日志编码

v0.1.4 [首次正式 CI](https://github.com/Routilet/routilet/actions/runs/45977272917) Windows 编译、ZIP 打包和 manager probe 已通过，最终解压 self-test 失败；macOS 与前端通过。Python 解码 UTF-8 子进程输出再 print，Windows 重定向 stdout 使用 CP1252，中文导致 UnicodeEncodeError，掩盖实际安装测试结果。助手改为直接输出原始字节并 flush、再检查退出码（[86f8717](https://github.com/Routilet/routilet/commit/86f8717411dd3245ce2f1287f8ed4f7a1025bfb4)），保留中文路径测试。另扩大工作流触发范围至 desktop/** 以使构建修正重新验证，这是当次实施决定。

[重新发行 CI](https://github.com/Routilet/routilet/actions/runs/45979598051) 成功，两平台实际安装 Companion 测试候选 0.1.0-beta.2、Observer 0.2.0，查询 Observer capabilities，验证自更新候选及损坏回退。但并未复现用户电脑的故障。

## 4. 真实错误暴露后改变 Windows 安装布局

用户提供新版详细错误：“校验应用 Observer 0.2.0: 解析原生入口 …/Routilet/apps/observer/release-…/node_modules/@routilet/c-observer/bin/win32-x64/c-observer.exe: The system cannot find the path specified.”（省去个人主目录与随机快照号。）pnpm 安装已返回成功，包路径和 manifest 已解析/读取，失败在入口 EvalSymlinks；不能确定文件确实不存在还是解析异常。相同版本在 CI 成功，不能断定 npm 包普遍缺 EXE。缓存、文件落盘、链接或安全软件隔离均为可能原因，未直接检查用户机器。

助手选择 Windows 新快照写 pnpm-workspace.yaml，明确 nodeLinker: hoisted、packageImportMethod: copy、verifyStoreIntegrity: true、enableGlobalVirtualStore: false；另用 store-native 隔离旧 store。macOS 保持原状。减少目录链接与共享文件导入复杂性，可能增加磁盘占用；不删除旧缓存、安装及课程数据，不绕过 SHA256 或要求关闭安全软件。错误进一步附带 Stat 与有限父目录内容以区分缺文件、缺目录及解析失败。加入实际物理布局和暖缓存修复安装测试。

[PR #9](https://github.com/Routilet/routilet/pull/9) 合并为 v0.1.5。首次 [正式 CI](https://github.com/Routilet/routilet/actions/runs/45981072442) Windows 目录结构断言失败，Mac 随之取消；此前原生安装及哈希校验已通过，不是 Observer 仍未安装。新增测试将规范化后的 pkg 与含未规范化上级路径的 pkg 直接比较。助手判断短名展开或 junction 等规范化可能造成误判，未证实具体是哪种；改为先解析 snapshot，再从同一规范化根构造期望路径（[972d54e](https://github.com/Routilet/routilet/commit/972d54eb330b9e82e86ae93e4aceef267782fc8d)）。仍验证物理目录和哈希，不跳过测试。

[最终 v0.1.5 CI](https://github.com/Routilet/routilet/actions/runs/45981587593) 成功并正式发行。用户报告“我测试过了，Windows正常。” 可记录此用户环境的实际安装恢复正常并保留新策略，不能据此证明旧缓存损坏或所有 Windows 环境已验证；没有逐项真机清单，不填未观察的回退、卸载等结果。

用户同时要求审核 Adapter，助手先独立发行 v0.1.5，获得真机反馈再合入组件，以隔离问题。开发期 PR 未等到完整 CI 即合并，依靠主线发行门禁；不能写成合并前全部检查完成。两次 CI 失败均源于新增测试，而不是已证实的业务故障；修正测试并保留覆盖。组件接入见[组件与资源](2026-11-27-routilet-components-and-resources.md)。
