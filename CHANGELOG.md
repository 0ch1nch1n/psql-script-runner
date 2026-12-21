# Changelog

## 5.5 — 2026-12-21

- 修复在中文 Windows 环境下执行含中文的 UTF-8 脚本时，虽然服务端执行结果正常，但 CMD 控制台显示和同名 `.log` 日志均出现乱码的问题（原因：`PGCLIENTENCODING=UTF8` 使 `psql.exe` 输出 UTF-8 字节流，而 Windows PowerShell 5.1 默认按系统代码页 GBK/CP936 解码外部命令输出，导致字符串在写入控制台和 UTF-8 日志前已损坏）。
- 在 PowerShell 主程序启动时将 `$OutputEncoding`、`[Console]::InputEncoding` 和 `[Console]::OutputEncoding` 设为无 BOM 的 UTF-8（对无控制台句柄的重定向场景做容错）。
- 在连接预检 `Invoke-ConnectionPrecheck` 中为 `psql` 子进程显式设置 `StandardOutputEncoding` 和 `StandardErrorEncoding` 为无 BOM 的 UTF-8。

## 5.4 — 2026-11-24

- 将 Windows 启动器与 PowerShell 主程序合并为 `PSQL-Script-Runner-v5.4.cmd`，连接配置仍在文件顶部。
- 主程序直接从 CMD 载入，启动日志记录该 CMD 的实际路径。连接预检、UTF-8 检查和执行流程沿用 v5.3。

## 5.3 — 2026-11-24

- Windows 启动器设置 `PGCLIENTENCODING=UTF8`，让 psql 按 UTF-8 接收脚本内容。
- 执行总览和运行报告逐个列出备份与客户 SQL 的 UTF-8 检查结果。支持带 BOM 和不带 BOM 的 UTF-8。
- 无法读取或未通过检查的文件会阻止整批执行。Windows 下通过检查的文件在执行期间保持只读共享，以防文件在检查后被改写。
- 模拟测试覆盖有效 UTF-8、GBK、UTF-16、截断字节和文件缺失。

## 5.2 — 2026-10-23

- 针对密码后未出现预检日志的现场反馈，替换 ConsoleHost 原生凭据提示，改用 WinForms 密码窗口。
- 增加本地启动阶段日志，在控制台写入前后、密码窗口返回、密码交接、预检及总览处记录检查点。
- 在 PS1 中标明版本、更新窗口标题，并记录实际脚本路径，便于确认运行的文件。
- 增加不连接数据库的 Windows 密码窗口独立测试，以及启动流程门槛的模拟测试。
- 这些修改尚未经反馈电脑的 Windows 实机验证，现场卡死的具体根因仍待阶段日志确认。

## 5.1 — 2026-10-23

- 将只读连接预检改为独立进程，连接超时设为每地址 10 秒，整个预检设为 30 秒上限。
- 每 5 秒显示等待进度并写入运行报告；超时后清理预检进程。
- 禁止预检二次密码提示和分页，关闭标准输入，并发读取标准输出、标准错误。
- 保留总览确认后才执行所选 SQL 的流程，以及原有脚本执行顺序与失败处理。
- 仓库启动配置使用占位值；已有用户可只更新 PS1 保留自己的 CMD。
