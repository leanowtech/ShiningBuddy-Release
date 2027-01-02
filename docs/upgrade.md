# 保留数据升级

先阅读目标 Release 的实例格式、平台验收、已知问题和回退说明。保持原数据目录与项目目录，不通过清空实例解决普通升级问题。

## 升级到 v0.9.11-rc.2 前检查代理

直接访问工作台的用户无需改动。通过域名访问时，检查可信代理是否覆盖了客户端提交的地址头。已有正确的 `X-Forwarded-For` 地址链可以继续使用。只发送 `X-Real-IP` 时，必须清除传入的 `X-Forwarded-For`，并将 `X-Real-IP` 覆盖为单个客户端 IP。请参考[反向代理配置](https://github.com/leanowtech/ShiningBuddy-Release/blob/v0.9.11-rc.2/docs/install.md#通过反向代理访问工作台)。

## 发行仓库更名后，旧版检查失败怎么办

v0.9.9 及更早版本和 0.9.10 的预览版仍使用旧仓库地址。若检查失败或出现 `untrusted_update_url`，请在 macOS 或 Linux 上[下载 v0.9.10](https://github.com/leanowtech/ShiningBuddy-Release/releases/tag/v0.9.10)，按下列步骤手动升级一次。新版使用固定的 GitHub 仓库 ID。重新安装旧版无法修复地址。

v0.9.10 正式版没有 Windows 包。Windows 用户可继续使用 v0.9.9 正式版，或备份后手动试用 [v0.9.11-rc.2](https://github.com/leanowtech/ShiningBuddy-Release/releases/tag/v0.9.11-rc.2) 的 Windows 预览包。预览包为交叉构建，尚未在 Windows 实机验收。

1. 核对系统、CPU 架构和安装方式。下载对应程序及 `SHA256SUMS`，按[核对方法](https://github.com/leanowtech/ShiningBuddy-Release#下载后核对)验证文件。
2. 等待在途任务结束，按下文对应平台的步骤备份并替换程序。继续使用原实例目录，不必更改设置、删除数据或提供 GitHub 令牌。
3. 启动后核对运行版本，在工作台的「版本维护」里检查更新。确认「上次成功」时间已刷新。

## 工作台中的版本维护

从 v0.9.10-rc.2 起，未指定检测范围的实例默认检查正式版和预览版。可在「设置 → 界面与系统 → 版本维护 → 检查与提醒设置」选择「仅正式版」。检查不会自动安装。

在 v0.9.10-rc.3 及之后的工作台中，先核对运行构建、目标版本、平台和包大小。若提示选择服务管理方式，请按实际部署选择。

- **独立 CLI**。点「准备更新」下载并核验服务程序。确认前检查剩余空间和在途任务。计划在生成后 30 分钟内可确认，确认后可以继续等待长任务。提交后收起进度不会取消升级。
- **脚本或其他保活管理**。点「准备服务端 CLI」只下载和核验。等在途任务完成，使用原脚本停服，确认进程退出且保活暂停。备份实例及原程序，核对下载文件的摘要，再替换原程序。使用原脚本启动并恢复保活，保留已有定制脚本。
- **桌面应用**。在「手动下载安装包」选择桌面应用和目标平台。浏览器下载会保存到当前设备。

重启后按工作台提示重新登录或用原主密码解锁。业务放行、实际运行构建和微信连接要分别核对。连接中断时刷新状态或在服务机器运行 `shining-buddy updates status --data-dir /path/to/instance --json --no-input`。离线记录只能说明最近一次观察结果。

使用 v0.9.9 或 v0.9.10-rc.1 的工作台时，若「核对并查看升级计划」报错，请先按下文手动升级。桌面应用或自定义保活脚本管理的实例请沿用原安装方式。手动下载的文件会保存到浏览器所在设备。

## macOS GUI

1. 核对原启动器或 WebUI 当前使用的数据目录。
2. 等待正在执行的任务结束，停止服务；仅关闭窗口不会停止服务。
3. 备份原数据目录、外部项目目录和旧应用。运行期 socket 不作为备份文件。
4. 从 DMG 拷贝新应用，或解压新 ZIP，替换原应用。通过「打开已有助手…」选择原数据目录。
5. 打开工作台，按提示完成版本检查或解锁，核对项目、会话、计划和凭据状态。

## macOS / Linux CLI

自 v0.9.9-rc.7 起，可将发行附件 `stop.sh` 和 `start.sh` 放在安装目录根部，与 `bin/` 和 `instance/` 同级。脚本需要 Python 3。默认先找 `bin/shining-buddy`，也支持安装目录根部的 `shining-buddy`。脚本所在位置决定默认路径，执行时可以在任意目录。

```sh
sh /安装目录/stop.sh
# 确认已停止，备份原程序与实例，然后替换 CLI。
sh /安装目录/start.sh
```

非默认布局用 `--cli` 和 `--data-dir` 指定。停服默认等在途任务完成，明确需要取消时使用 `stop.sh --cancel-active`。启停脚本适用于手动管理的实例。已启用 Shining Buddy 内置自启动的实例继续使用 `service` 命令管理。

已有自定义 macOS LaunchAgent 保活时，可为**两份脚本**同时传入 `--keepalive-plist` 和 `--keepalive-state`，也可设置 `SB_KEEPALIVE_PLIST` 和 `SB_KEEPALIVE_STATE`。保活程序需要遵守状态目录中的 `off` 标记。脚本读取 plist 的实际 Label，停服前暂停，确认新版本的管理服务可用后恢复。普通手动实例无需设置保活。

也可使用以下 CLI 命令自行启停。

把变量设为当前旧程序与原数据目录。以下命令不会自动取消未完成任务：

```sh
SB_CLI='/实际路径/旧版/shining-buddy'
SB_DATA='/实际路径/instance'
"$SB_CLI" service status --data-dir "$SB_DATA" --json --no-input
"$SB_CLI" service stop --data-dir "$SB_DATA" --json --no-input
"$SB_CLI" service status --data-dir "$SB_DATA" --json --no-input
```

确认服务已停止后备份程序、数据与外部项目。将新版解压到新位置，保留旧程序用于回退：

```sh
SB_CLI='/实际路径/新版/shining-buddy'
chmod +x "$SB_CLI"
"$SB_CLI" --version --json
"$SB_CLI" service start --data-dir "$SB_DATA" --json --no-input
"$SB_CLI" web open --data-dir "$SB_DATA" --json --no-input
"$SB_CLI" service status --data-dir "$SB_DATA" --json --no-input
```

已有系统自启动登记的实例，还应核对登记指向的新程序路径；移动或改名后按 `service --help` 的命令更新登记。不要让旧、新程序同时服务同一实例。

## Windows

停止服务后备份实例、外部项目与旧程序目录。将新版 ZIP 完整解压到新目录，用新版启动器关联原实例。自启动实例需要核对登记的程序路径。

## 验收与回退

从 v0.9.4 起，启动可能先进入受限维护页面：可查看进度、诊断与安全停止；`ready: true` 仅表示管理可达。维护完成、凭据就绪与升级放行后，业务才恢复。

维护协议提升到 3 后，旧 CLI 拒绝继续写入；不要删除维护回执或锁来绕过检查。中断恢复需使用原操作与匹配备份，已有新写入时不能自动回退覆盖。

核对运行版本、项目、会话、计划与最近运行。凭据解锁后检查可用性，任务结果和通知送达分别核对。

升级失败时保留旧程序、原数据和错误，先读[故障排查](https://github.com/leanowtech/ShiningBuddy-Release/blob/v0.9.11-rc.2/docs/troubleshooting.md)。只有目标版本支持原格式时才直接回退程序；格式升级后的回退按对应版本说明恢复备份。不要自动重跑结果未知的任务。
