# wecom-cli

企业微信命令行工具。通讯录、应用消息、素材、审批、打卡、日历、会议、微文档、微盘、客户联系等常用接口都能在终端里直接调用，**全部输出 JSON**，适合人工排查、Shell 管道（`jq`）以及 AI Agent 当工具使用。

底层基于开源 SDK [`wecom-core`](https://github.com/shuaidd/wecom-core)。

> 本仓库只发布编译好的安装包，不包含源码。

## 安装

### Linux / macOS

一键安装（自动识别系统与架构、校验 SHA256；装到 `/usr/local/bin`，不可写时装到 `~/.local/bin`）：

```sh
curl -fsSL https://github.com/shuaidd/wecom-cli/releases/latest/download/install.sh | sh
```

安装指定版本：

```sh
curl -fsSL https://github.com/shuaidd/wecom-cli/releases/latest/download/install.sh | WECOM_CLI_VERSION=0.1.0 sh
```

### Windows

在 [Releases](https://github.com/shuaidd/wecom-cli/releases) 下载 `wecom-cli_<版本>_windows_amd64.zip`，解压后把 `wecom-cli.exe` 放到 PATH 目录。

### 手动下载

| 文件 | 适用 |
| --- | --- |
| `wecom-cli_<版本>_linux_amd64.tar.gz` | Linux x86_64 |
| `wecom-cli_<版本>_linux_arm64.tar.gz` | Linux arm64 |
| `wecom-cli_<版本>_darwin_amd64.tar.gz` | macOS Intel |
| `wecom-cli_<版本>_darwin_arm64.tar.gz` | macOS Apple Silicon |
| `wecom-cli_<版本>_windows_amd64.zip` | Windows x86_64 |
| `wecom-cli_<版本>_windows_arm64.zip` | Windows arm64 |

每个版本都附带 `checksums.txt`，手动下载后建议校验：

```sh
sha256sum wecom-cli_0.1.0_linux_amd64.tar.gz   # macOS 用 shasum -a 256，与 checksums.txt 同名一行比对
```

## 快速开始

```sh
# 1. 写入企业与自建应用凭证（配置文件 ~/.config/wecom-cli/config.yaml，权限 0600）
wecom-cli config init --corp-id <企业ID> --agent-name notify --agent-id <应用AgentID> --secret <应用Secret>

# 2. 验证连通性（读取应用详情）
wecom-cli agent get

# 3. 发一条文本消息
wecom-cli message text --to-user <成员UserID> --content "hello"
```

- 成功结果以 JSON 输出到 stdout，错误以 JSON 输出到 stderr。退出码：`0` 成功、`1` 运行时错误、`2` 参数错误、`3` 配置错误、`4` 企微接口报错（`errcode` 在 stderr 的 JSON 里）。
- 支持多企业 / 多应用 profile、环境变量覆盖与本地 Token 缓存。
- `wecom-cli --help` 查看全部命令；`wecom-cli catalog` 离线导出全部命令的结构化清单（参数、企微接口映射、是否写操作），方便交给 AI Agent 使用。
