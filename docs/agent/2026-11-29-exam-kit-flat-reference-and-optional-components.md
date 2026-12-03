# Exam Kit 从 TUI 分类到操作标签：资源与应用的边界

研究时段：2026 年 11 月下旬，整理于 12 月 3 日。承接[旧手册呈现](2026-11-24-companion-reference-and-presentation.md)及[组件和资源分发](2026-11-27-routilet-components-and-resources.md)，记录之后的变化，不将后来结论倒写为早期共识。

## 1. 为什么否定原有分类

原手册三级分类是 TUI 时期有限屏幕、逐级菜单的产物，曾有一页不宜过多条目的约束。GUI 中用户觉得导航怪异，先问面包屑是否合适，又质疑分类本身能否重设。助手提出将分类拆到两个区域的方案 B，用户明确否定：“它把分类拆成两部分，很乱。” 他要求不要局限于官方文档，站在学生角度：快速查到、快速定位有效信息。

学生做题通常寻找一个操作的实现或调用方式，不是顺着知识体系读完整库。用户认可全面修订 Exam Kit，追问是否应该扁平化，不要分类而用标签，并关心 GUI 侧栏统一。

方向为独立操作条目、函数名/中文用途/关键词搜索、多标签交叉筛选；同一操作的 int、ll、double 变体在详情切换，常用调用在前，显式容量等扩展接口按需展示。源码文件仍按实现组织，标签不是另一棵分类树。界面采用与工作台同一外壳，见[界面记录](2026-11-29-desktop-interaction-and-shared-ui.md)。

## 2. 源码注释成为条目来源

用户问是否根本无需 reference-layout.json，把信息放到 C 源码注释即可。扁平化后目录唯一层级失去必要性，继续维护独立分类文件增加同步成本。

[Exam Kit #17](https://github.com/Routilet/c-exam-kit/pull/17) 实施结构：src/ 保留原组件实现粒度；kit.json 管语言、身份和配置；GUIDE.md 保留全局约定；REFERENCE.md 为维护规范；scripts/build.mjs 从注释、真实声明与依赖生成 dist/package/preset 下的 manifest.json 和 reference.json；根 package.json 管版本；tests/ 编译与回归。

manifest v2 装配协议不变，reference 独立升为 schemaVersion 2（version、notes、tags、entries），删除 categories、sections 和 reference-layout.json。注释保留 @public、@requires、@id、@title、@variant、@members、@example、@note、@related，新增 @tags、@keywords、@summary 及适用的 @param、@return、@pre、@error、@complexity。真实声明提取签名，不重复手写；参数名等可验证信息做检查，未结构化正文保留。标签词表如数组、整数、字符串、输入、输出、构造、修改、排序、查找、二分、统计、区间等，1–4 标签约束是助手实施选择，不是用户冻结的长期词表。旧 TUI 曾认为不另维护摘要更好，此阶段的一句用途摘要服务新列表和检索。

实施报告为 94 条操作补充标签、摘要与搜索词；二分查找、查找上界、查找下界拆成独立条目。前缀和建表与查询等共同完成一个工作流的接口仍可放一起。不全面重写 C 函数，不大量新增算法。所有示例编译通过不等于所有说明都精细准确，仍需学生视角的标题和词表审阅。

## 3. 用户否定过渡双写，但保留历史快照

助手一度准备在旧 v1 外壳嵌入 flat v2，兼容旧程序读取新资源。用户明确说不要搞过渡操作，让用户直接更新新版即可。

改为直接发行 native reference v2，不为新包生成两份数据；Companion 读 v2，历史 v1 仍可读；Routilet 检查两种历史格式。区分新资源向后兼容旧应用与新应用读取已绑定历史题目资源。前者不必增加双写，后者仍有独立价值。下载新版资源与实际更改题目绑定也仍分离。

[Companion #23](https://github.com/Routilet/companion/pull/23)、[Routilet #14](https://github.com/Routilet/routilet/pull/14) 接入，正式 [Companion #24](https://github.com/Routilet/companion/pull/24) 使用真实 v2 资源集成测试。早先单测 v2 但仍使用旧真实夹具，不能说真实跨仓库集成已经完成。新版资源靠发行次序衔接，不将当次次序变成永久运行时兼容层。

## 4. Observer 能力匹配而非版本匹配

用户反馈已安装 Observer 0.3.0-beta.1（darwin/arm64、lldb-dap、session v1）却无法从 Companion 启动，因为 Companion 要求精确 0.2.0。用户指出写死版本是根本问题。发行版本不能代替功能协议：根据平台、架构、调试后端、会话 schema 和所需能力判断；新版本可能满足原协议，旧版本也可能缺能力。助手报告修复合入并由新版覆盖，不能扩大为未来所有调试后端与 schema 都自动兼容。

## 5. 可独立更新进一步变为可选安装

此前记录中 Exam Kit 曾作为固定 npm 资源依赖，后演进为独立资源（见[组件与资源](2026-11-27-routilet-components-and-resources.md)）。正式版发行后用户问装 Companion 是否自动装 Exam Kit，助手核对回答四产品独立安装，提出由 Routilet 默认随 Companion 安装 Kit，避免重新通过 npm dependencies 绑定。

用户否定默认安装：“其实也没必要，有的用户可能不需要examkit，现在这样感觉没问题了。” 并追问不装时是否正常。源码检查显示普通文件、样例、编译运行、对比和独立源码准备均正常；新建普通 C 文件退回 stdio.h/main 骨架，不因 Kit 缺失阻止导题。未装 Kit 无新版板子和对应手册；完整历史题目快照仍可编译、提交及查阅。Observer、Adapter 分别只影响观察与在线平台功能。助手指出创建时“资源不可用”提示不应将正常可选缺失视为异常，但没有在本次改代码，也未做完全无 Kit 的原生 GUI 实测。

不是所有学生都需要板子或 Accoding；能协同不等于必须装全。这也影响宣传中工具价值与职责的表达。
