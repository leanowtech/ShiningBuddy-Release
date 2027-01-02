# 安装与首次启动

先在 [Releases](https://github.com/leanowtech/ShiningBuddy-Release/releases) 选择系统与 CPU 架构对应的附件，阅读该版本的已知问题和验证状态。

## 新助手的默认设置

在空目录创建新助手时，默认使用**创造模式**和**私人助理**。助手可在当前系统用户的权限内直接执行命令、修改文件和对外发送消息。默认单次删除超过 100 个文件时需要确认，已有的明确禁止和确认规则仍生效。可在「设置 → 执行与授权」调整。CLI 首次启动也可通过 `--permission-profile cautious` 选择「谨慎使用」。升级和打开已有助手会沿用原设置。

## 打开工作台后，完成首次对话

以下按钮和步骤对应 [v0.9.11-rc.2 预览版](https://github.com/leanowtech/ShiningBuddy-Release/releases/tag/v0.9.11-rc.2)。使用 v0.9.10 正式版时，微信绑定后如有提示，请点「重新检查连接」，再到「设置 → 对话与模型」添加模型服务。

准备好手机微信和模型服务商提供的 API Key。下列步骤适用于新助手的默认微信登录方式，已有助手按页面提示解锁或继续使用。

1. **保护密钥**。建议设置至少 12 个字符的主密码，用来加密保存微信凭据和模型密钥。请妥善保管，重启后还需要它解锁。普通模式会将密钥明文保存在数据目录。
2. **连接微信**。用本人微信扫码，在手机上确认绑定。向刚绑定的助手发送「你好」。收到「模型尚未配置」说明通道已连通。回到浏览器，按页面提示在微信里确认本次登录。只批准自己发起的请求。
3. **设置模型**。在对话页点「连接模型」。选择服务商，核对自动填入的 API 地址与模型 ID，再粘贴 API Key。自建网关可选择「自定义」手动填写。点「保存服务」，等密钥关联完成。第一个模型会成为默认模型。
4. **发送第一条消息**。可以直接对话，也可以先点「测试连接」。测试会向所选服务商发送简短请求，可能产生费用。已写好的网页草稿会保留，请自行发送。微信中配置前发过的消息也需要重发。称呼和风格以后可在「设置 → 人设」修改。

若未看到登录确认，请检查是否用刚才扫码的微信给助手发过消息。也可在运行服务的机器上通过启动器或下方 CLI 获取工作台入口。不要转发登录链接或登录指令。

未指定额度的新模型默认使用 1,000,000 token 上下文和最多 128,000 token 输出。预设可能填写服务商对应的限制。输入和输出共用窗口，可在「更多设置 → 模型能力」中按实际额度修改。

## macOS GUI

1. 打开 `Shining-Buddy-v<版本>-macos-arm64.dmg`，将 `Shining Buddy.app` 拷贝到「应用程序」后再打开。也可解压同版 ZIP 并把应用移到固定目录。
2. 若 macOS 阻止打开，先核对下载摘要与发行说明的签名状态，再按「隐私与安全性」提示操作。
3. 新用户选择「创建新助手…」；已有实例选择「打开已有助手…」，选中原数据目录。
4. 点击「启动并打开工作台」，按上方引导完成首次对话。后续若提示解锁，使用原主密码。

关闭启动器窗口不等于停止服务；需要停止时使用「停止服务」或 CLI。

## macOS / Linux CLI

把下面的文件名替换为实际下载的 CLI。示例使用自己的用户目录，不需要 root：

```sh
SB_CLI="$PWD/shining-buddy-v<版本>-<目标>"
SB_DATA="$HOME/shining-buddy/instance"
chmod +x "$SB_CLI"
"$SB_CLI" --version
"$SB_CLI" service start --data-dir "$SB_DATA" --json --no-input
"$SB_CLI" web open --data-dir "$SB_DATA" --json --no-input
```

使用返回的完整浏览器入口完成设置。默认 WebUI 端口为 `18790`，以启动输出为准。远程服务器若需监听其他网卡，可在首次启动时加 `--bind-address 0.0.0.0`，按自己的网络访问策略配置入口。

配置完成后，可使用发行附带的 `start.sh` 和 `stop.sh` 手动启停已有实例。目录布局和自定义保活参数见 [保留数据升级](upgrade.md)。

服务器没有浏览器时，在监听 `0.0.0.0` 的前提下，将返回入口中的 `127.0.0.1` 或 `localhost` 换成服务器实际 IP，保留端口、路径与参数。打不开时核对监听地址、端口和防火墙；默认仅监听本机的服务不能直接通过外网访问。

## Windows

[v0.9.9 正式版](https://github.com/leanowtech/ShiningBuddy-Release/releases/tag/v0.9.9) 和 [v0.9.11-rc.2 预览版](https://github.com/leanowtech/ShiningBuddy-Release/releases/tag/v0.9.11-rc.2) 均提供 x64 和 ARM64 包。预览版为交叉构建，尚未在 Windows 实机验收。v0.9.10 正式版没有 Windows 包。

完整解压对应架构的 GUI ZIP，保留其中所有文件，打开 `Shining Buddy.exe`，选择实例并打开 WebUI。CLI 的 PowerShell 示例：

```powershell
$SbCli = (Resolve-Path '.\shining-buddy-v<版本>-windows-x64.exe').Path
$SbData = Join-Path $env:USERPROFILE 'shining-buddy\instance'
& $SbCli --version
& $SbCli service start --data-dir $SbData --json --no-input
& $SbCli web open --data-dir $SbData --json --no-input
```

## 数据与凭据

CLI 日常启动选择同一个 `data-dir` 即可，实例设置由其中的 `config.toml` 管理。实例外的项目目录需要另行备份。GUI 会保存实例书签，系统自启动登记位于操作系统规定的位置；这些入口不替代实例设置。

在「设置 → 模型」管理模型服务和密钥，在「设置 → 凭据安全」查看凭据保护状态。不要在聊天、Issue 或截图中提交密码和密钥。

## 通过反向代理访问工作台

使用 IP 直连时可跳过本节。通过独立域名访问时，在「设置 → 界面与系统 → 工作台登录 → 配置反向代理」填写浏览器实际使用的地址，只信任你控制的代理 IP。代理须保留原始 Host、端口和 Origin，使用 HTTPS 时传递正确的外部协议。保存配置后重启服务。

从 v0.9.11-rc.2 起，若可信代理未发送 `X-Forwarded-For`，工作台会读取单个 `X-Real-IP`。请在入口代理覆盖来自客户端的地址头。在直接面向浏览器的 Nginx 中，可在原有的 `location` 配置里使用以下两行。

```nginx
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Real-IP $remote_addr;
```

若只发送 `X-Real-IP`，把第一行改为 `proxy_set_header X-Forwarded-For "";`。在 Kong Gateway 上请为对应的 Route 启用 `preserve_host`。多层代理要逐跳核对信任范围。工作台从右向左跳过可信代理，使用遇到的第一个未受信任的地址。

部署后重新打开反向代理设置，核对“连接来源”是否为最后一跳代理，“识别到的客户端”是否为浏览器的出口 IP。
