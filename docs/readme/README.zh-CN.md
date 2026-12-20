# Bastrio

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-cihalqe-bastrio-700d92e1/badge.svg)](https://www.tensorblock.co/mcp/servers/github-cihalqe-bastrio-700d92e1)

Bastrio 是一个浏览器远程管理工作区。你可以并排打开 SSH 终端和文件浏览器，查询已保存的数据库，也可以通过 Bastrio Connect 连接 NAT 后的电脑。团队可以把主机放在同一个工作区，并为每项资源指定可访问的成员。

[打开工作区](https://bastr.io/workspace/?lang=zh) · [试用访客连接](https://bastr.io/zh/#connect) · [English](../../README.md)

![Bastrio 工作区中保存了三台示例主机，快速连接已识别输入的 SSH 地址](../images/readme/zh-CN/workspace.png)

## 建立第一个连接

1. **登录工作区。** 首次注册时，请离线保存账户恢复密钥。要临时访问一个已有权限的服务，可以在「快速连接」中输入主机名、`主机:端口` 或连接 URI。例如，把 `ssh://demo@build.example.test:22` 替换为你有权访问的 SSH 主机。界面会在连接前显示识别出的协议。
2. **保存常用连接。** 在「主机」栏点击 **+（添加主机）**，选择连接协议，填写地址和凭据并保存。SSH 支持密码或私钥。凭据保险库锁定时，可用登录密码解锁。
3. **切换会话或分屏。** 可以按文件夹整理主机，也可以用「全部功能 → 导入导出」导入已有的主机清单。从侧栏打开 SSH 会话后，点击「文件」即可传输或编辑文件。使用标签切换会话，或在「布局」中并排显示两个视图。

临时访问公网服务时，也可以使用官网的访客连接。表单会显示当前开放的协议和剩余时长。访客连接不会保存到「主机」列表。

## 连接协议与网络路径

| 任务 | 工作区中的操作 |
| --- | --- |
| 终端与远程命令 | 通过 SSH、WinRM 或 Telnet 建立会话。SSH 终端可以通过链接共享，启用录制后还可查看会话回放。 |
| 文件传输 | 使用 SFTP、FTP 或 FTPS 浏览目录、上传下载、重命名，或在编辑器中打开受支持的文本文件。 |
| 远程桌面 | 通过 RDP 或 VNC 打开图形桌面。目标电脑需要运行相应的远程桌面服务。 |
| 数据库 | 浏览对象或数据、执行查询，并使用当前引擎与数据库用户权限支持的编辑和备份操作。 |

「添加主机」的数据库列表包括 PostgreSQL、MySQL、MariaDB、SQL Server、Oracle、ClickHouse、CockroachDB、TiDB、OceanBase（MySQL）、openGauss、达梦 DM8 和人大金仓 KingbaseES，也支持 Redis、MongoDB、Elasticsearch 和 OpenSearch。

<details>
<summary>查看数据库连接类型</summary>

<img src="../images/readme/zh-CN/database-types.png" width="580" alt="添加主机时的数据库选项，图中已选中 PostgreSQL" />

</details>

连接已有网络地址的服务时，可以在表单中选择出口线路、已配置的代理或 SSH 跳板机。要访问 NAT 后的电脑，打开「全部功能 → Connect 代理」，选用已配置的官方中继或设置自有中继。在那台电脑上安装 Bastrio Connect，再回工作区确认设备，它提供的服务便会出现在「主机」中。

## Docker、托管与诊断工具

- **Docker** 通过已授权的 SSH 主机管理容器。可以查看容器日志和资源使用情况、管理 Compose 项目，以及浏览镜像、卷和网络。管理员为指定用户组开放此功能。
- **托管** 允许组织在可用根域下注册域名、添加 DNS 记录，并把容器端口、主机或目录发布为站点。同一面板可以查看站点和 HTTPS 证书，可选根域和配额取决于工作区账户。
- **在线工具** 可以从所选地区的节点检查 HTTP、DNS 和 TLS，也提供 WHOIS/RDAP 查询。**开发者工具箱**在浏览器本地运行，适合格式化 JSON、比较文本、计算哈希或查看 cron 表达式的执行时间。

<details>
<summary>查看用 JSON 格式化工具整理发布清单的示例</summary>

<img src="../images/readme/zh-CN/json-formatter.png" width="680" alt="开发者工具箱校验一行示例发布清单，并显示格式化后的 JSON" />

</details>

## 团队权限、文件与笔记

在工作区切换器中选择要协作的团队。工作区所有者可以邀请成员并授予单项资源权限。「工作区活动」记录每项操作及其执行者，「命令防护」可以审核或拦截命中规则的终端命令。

**云端存储**集中显示上传文件、下载缓存、编辑器快照和受支持的数据库备份。文件列表标明来源和剩余保留时间，可以下载、分享或移入回收站。

<img src="../images/readme/zh-CN/cloud-storage.png" width="550" alt="云端存储中的三份演示发布文件，以及剩余保留时间和文件操作按钮" />

**加密笔记**适合保存需要独立密码的运维手册。用 Markdown 编写正文，预览后加密并保存。正文加密存储，标题和标签对服务可见。主机凭据保存在单独的保险库中，使用 AES-256-GCM 静态加密。「设置 → 账户与安全」可以开启两步验证，也可以查看已登录的设备。[SSH 凭据与会话安全指南](https://bastr.io/zh/articles/secure-online-ssh/)

## AI 助手与 MCP

内置 **AI 助手**可以跟随当前会话，也可以进行通用对话。**AI CLI** 可在支持的 SSH 会话中使用 Codex 或 Claude Code。外部 MCP 客户端通过 Streamable HTTP 连接 `https://bastr.io/api/mcp`。

- **使用 OAuth 的客户端**可以添加上述地址，再到浏览器核对授权范围。之后可以在「已连接应用（OAuth）」中撤销访问权限。
- **使用 API 密钥时**，在「MCP API 密钥 → 创建密钥」中选择权限和有效期，把密钥存入客户端的凭据设置。例如，只需读取主机列表和数据库数据时，可以选择 `assets:read` 和 `database:read`。

连接后，可以先让客户端列出工作区中可见的主机。客户端先调用 `identity.get`，再通过 `tools/list` 发现可用工具。如果操作返回 `approval_required`，打开结果中的链接，在浏览器中审核请求。历史操作可以在「操作记录」中查看。

<img src="../images/readme/zh-CN/mcp-permissions.png" width="580" alt="MCP 密钥创建表单，仅勾选了主机和数据库的读取权限" />

[客户端配置与插件安装指南](../plugin-install.md) · [MCP 密钥管理](https://bastr.io/workspace/integrations/mcp/api-keys)

## 指南与项目信息

本仓库收录 Bastrio 的公开使用指南和 MCP 插件配置。[多语言指南](../articles/README.md) · [插件清单](../../plugin.json) · [MCP 配置](../../mcp.json)

[官方网站](https://bastr.io/zh/) · [联系支持](mailto:sup@bastr.io) · [反馈问题](https://github.com/cihalqe/bastrio/issues) · [仓库许可证（GPLv3）](https://www.gnu.org/licenses/gpl-3.0.html)

[English](../../README.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt.md) · [العربية](README.ar.md)
