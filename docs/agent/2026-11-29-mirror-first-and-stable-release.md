# 安装更新：镜像优先与一次正式版收敛

研究时段：2026 年 11 月下旬，整理于 12 月 3 日。承接[Routilet 分发与 Windows](2026-11-27-routilet-distribution-and-windows.md)。本篇记录之后的真实网络问题与发行取舍。

## 1. 下载时间是实际成本

用户指出单包超过 10 MB，安装下载需几十秒，进度条有必要；若做不可靠则允许不做。窗口大小及中文介绍需改，后者突出程序解决的痛点。用户提出能否只获取当前设备包，避免同时下载两平台二进制，可能接近减半下载；要求评估难度再做。评估后用户决定暂缓，目前影响不大，不为此重写包布局。

用户继而问 pnpm 内置国内镜像能否加速、同步是否及时，授权增加镜像机制。普通学生不应为工具配置 npm 或等待跨境网络。

## 2. 官方权威优先为何被否定

第一版仅优化 tarball 下载，仍用官方 registry 查询版本及 SHA-512，再确认镜像摘要。助手主动构建下载器和额外校验，并非用户要求该安全等级。

用户提供真实错误：Companion、Observer、C Exam Kit、Routilet 查询 npm 官方 /latest 超时，Adapter DNS 失败。更新在版本查询就阻断，无法进入下载阶段。助手在 [Routilet #14](https://github.com/Routilet/routilet/pull/14) 先做官方不可达时回退镜像，并允许使用镜像摘要，仍重复访问官方源。用户纠正：“你全面优先用镜像就行了，包的安全性和校验，没有你想的那么严格。”

最终改为：
- 自动模式版本查询、元数据及安装均首选 npmmirror，失败回退 npm 官方。镜像返回正常版本就采用，不二次交叉验证；手动官方模式完全不访问镜像。
- 移除自建 tarball 下载器，由 pnpm 解析、缓存、安装及常规完整性检查。保留禁用生命周期脚本、原生入口、资源清单、候选安装与激活检查；不是取消所有安全约束。
- 镜像失败时清理新候选的部分安装和锁文件后重试官方，不影响激活版本。应用查询并行，避免一个失败拖住全部。
- 镜像同步可能滞后，正常旧版本不再查官方；需要立即获取可切官方。缺失 next 视为没有测试版，缺失 latest 或查询失败时回退。是已接受的同步取舍，不承诺实时。

首轮原生 CI 发现固定 pnpm 12.22.0 不接受助手新增的 --fetch-retries 等参数，移除后用 Go 控制镜像尝试超时（实现为 2 分钟）。必须以实际固定工具版本验证。之后用户实测镜像“速度非常快”，确认真实收益；没有因此确认所有失败回退、同步和平台场景。不再扩大到更多镜像或平台拆包。

## 3. “读取中”是另一个问题

用户截图中下载源已选自动，仍出现灰色读取中。助手先怀疑后端读取挂起，增加独立读取、4 秒超时、失败状态、关闭后重试，两个设置互不阻塞，读取时可关闭。但之后发现截图实为已成功读取却残留禁用 option；前一修复没有彻底解决视觉问题。

用户要求发行同时修复。[#15](https://github.com/Routilet/routilet/pull/15) 在成功后移除临时占位，重新打开或 pending/failed 才创建；更新通道同样处理，测试真实 option 列表。为不覆盖正在发行的 0.2.0-beta.3，另升 beta.4。之后原生下拉风格又促成共享 UI 0.3.0（见[界面记录](2026-11-29-desktop-interaction-and-shared-ui.md)）。读取健壮性、DOM 状态、交互样式三者是不同问题。

## 4. 发行不是一个布尔状态

用户询问 npm 安全检查慢时能否并行推进，先发测试版，并授权 beta 不影响正常用户。next 与 latest 分离，便于真实安装测试；不是无条件跳过 CI。一次收敛涉及 UI 0.2.0、Routilet 0.2.0-beta.3/4、Companion 0.2.0-beta.2、Observer 0.3.0-beta.2、Exam Kit 0.7.0-beta.1，Adapter 0.1.1 已发行。先提交候选、CI、合并、npm 发布，再实际安装；不混为一谈。

Exam Kit 新构建迁移时发行脚本首次改写不完整，修订为根 package.json 驱动、PR dry-run、main 发行，稳定 latest/预览 next，C99 测试及数据包验证后 OIDC 发布。用户否定双写过渡资源（见[资源记录](2026-11-29-exam-kit-flat-reference-and-optional-components.md)），应用要先支持新版资源。旧 Routilet 若无法访问官方源不能自更，可直接从 GitHub Releases 获取新版。

用户实测后主要剩标签、复制、全局状态和选择框，接受最后一轮后直接全面发布正式版。版本和当时发行记录：

| 产品 | 版本 | 关联 |
|---|---|---|
| UI | 0.3.0 | [#2](https://github.com/Routilet/ui/pull/2)，共享内部资源 |
| Routilet | 0.2.0 | [#16](https://github.com/Routilet/routilet/pull/16)，[发行](https://github.com/Routilet/routilet/actions/runs/46102706017) |
| Companion | 0.2.0 | [#24](https://github.com/Routilet/companion/pull/24)，[发行](https://github.com/Routilet/companion/actions/runs/46102711728) |
| Observer | 0.3.0 | [#21](https://github.com/Routilet/c-observer/pull/21)，[发行](https://github.com/Routilet/c-observer/actions/runs/46102717067) |
| Exam Kit | 0.7.0 | [#18](https://github.com/Routilet/c-exam-kit/pull/18)，[发行](https://github.com/Routilet/c-exam-kit/actions/runs/46102726150) |
| Adapter | 0.1.1 | 沿用已发行正式版 |

助手为 Exam Kit 增加一次性 npm latest 检查，待 Routilet/Companion 0.2.0 可用才发布；是当次实施选择，不是永久绑定。正式 PR 合并时原生验证仍有进行中，依靠 main 发行工作流门禁，不能倒写成先全部验收才合并。后来用户要求宣传时助手再次核对，报告四个正式包发行成功、必要自动测试通过；镜像是否全部同步、实际 WebView 新控件仍未逐项验证。

阶段性停止条件为完成版本收敛，只处理实际缺陷；暂缓更多算法、引擎深入研究、平台拆包、更多镜像和继续重设计。
