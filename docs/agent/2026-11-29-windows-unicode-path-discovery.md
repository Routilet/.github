# Observer 中文用户名问题：临时目录与真实环境兼容

研究时段：2026 年 11 月 29 日前后，整理于 12 月 3 日。紧接海报讨论，记录此段最后的故障发现和方案比较，不将未实施建议写成结果。

用户反馈部分学生 Windows 用户名为中文，Observer 临时文件目录报错，询问是否有关及解决方案。助手查 engine、GDB/MI、DAP、Companion 观察交接等源码：os.MkdirTemp 默认目录可能为 C:\Users\中文用户名\AppData\Local\Temp。现有非 ASCII 路径检测尝试 %LOCALAPPDATA%\Temp，但仍常在同一用户目录；备用机制不能解决中文用户名。源码有 this Windows GCC needs an ASCII TEMP path for compiler artifacts 提示。

Go 本身支持 Unicode，Windows GCC/GDB 及子进程路径传递才是可疑兼容环节；未收到具体用户日志，不能断言所有反馈均为该错误或所有版本 GCC/GDB 都不支持中文。还需分别验证编译器临时文件、exe、stdin/stdout、采集脚本、源码与工作目录、Companion 观察会话临时文件。只移动 GCC TEMP 不保证解决后续调试。

方案比较：
- 要求学生改系统 TEMP 或用户名：实现简单，但增加负担、影响其他软件，不推荐。
- 固定 C:\Routilet\Temp：不保证普通用户写权限。
- %ProgramData%\Routilet\Temp：通常不含用户名，但需 ACL、用户隔离、写权限。
- GetShortPathNameW：可尝试现有 8.3 短路径，无需移动数据，但微软文档说明短名不一定存在；调用成功也不保证 ASCII。
- 自动选择兼容临时目录：用户无感知，增加少量目录管理和验证。
- 更换编译调试工具链：可能缓解根源，需重新大量测试，暂不优先。

助手推荐系统默认可写且 ASCII 时使用；否则尝试短路径，再验证独立备用目录，仍失败允许手动指定。每次任务随机隔离子目录，统一编译/调试/输入输出/脚本，只给子进程设置 TEMP/TMP，不改系统环境，正常、取消、超时清理。共享根须保证不同用户不能覆盖彼此的临时可执行文件。这些是待实施设计，不是已经通过 ACL 安全审计。

建议统一整个生态的路径兼容约定：Observer 编译调试，Companion 本地编译、装配、观察交接，Routilet 安装更新启动，检查 Adapter 是否有类似外部工具依赖。先统一约定，无需新建共享运行时或仓库。

验收需覆盖中文用户名和 TEMP、空格路径、不可写备用目录、中文源码目录、并发任务及取消超时；实际编译和调试，不仅 Go 目录创建。已有安装器中文路径 CI（见[Routilet Windows 记录](2026-11-27-routilet-distribution-and-windows.md)）不能代替这一不同工具链的测试。此段结束时尚未实施修复或获得 Windows 实机证据，用户也尚未确认新的目录策略。助手提出尽量在内部消化环境差异而非让学生配置系统。
