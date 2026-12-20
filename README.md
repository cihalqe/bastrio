# Bastrio

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-cihalqe-bastrio-700d92e1/badge.svg)](https://www.tensorblock.co/mcp/servers/github-cihalqe-bastrio-700d92e1)

Bastrio is a browser workspace for people who look after remote systems. Open an SSH terminal and its file browser side by side, run a query against a saved database, or reach a machine behind NAT through Bastrio Connect. A team can keep its hosts in one workspace and choose who can use each resource.

[Open the workspace](https://bastr.io/workspace/?lang=en) · [Try a guest connection](https://bastr.io/en/#connect) · [简体中文](docs/readme/README.zh-CN.md)

![Bastrio workspace with three sample hosts and an SSH address entered in Quick Connect](docs/images/readme/en/workspace.png)

## Open your first session

1. **Open the workspace and sign in.** Save the recovery key offline when you create an account. For a one-off session to a service you can access, enter a host, `host:port` or a connection URI in **Quick Connect**. For example, replace `ssh://demo@build.example.test:22` with your own SSH destination. Quick Connect shows the detected protocol before you connect.
2. **Save a connection you use often.** Choose **+ (Add Host)** in **Hosts**. Pick the connection type, enter the address and credentials, and save. SSH accepts a password or private key. Unlock the credential vault with your login password when prompted.
3. **Work across sessions.** You can group hosts in folders or bring an existing inventory into **All features → Import & export**. Open a host from the sidebar. In an SSH session, open **Files** to transfer or edit a file. Use the session tabs to switch tasks, or **Layout** to keep two views on screen.

For a temporary connection without an account, use the guest form on the website. It shows which protocols are open and how much time is available. Guest sessions reach public destinations and do not add entries to **Hosts**.

## Connections and network paths

| Task | What you can open |
| --- | --- |
| Shell and remote commands | SSH, WinRM and Telnet. For SSH, you can share a terminal by link or review a session replay when recording is enabled. |
| File transfer | SFTP, FTP and FTPS. Browse directories, upload and download files, rename items, and open supported text files in the editor. |
| Remote desktop | RDP and VNC. Open a graphical session to a machine running the corresponding remote desktop service. |
| Databases | Browse objects or data, run queries, and use the editing and backup actions available for the engine and database user. |

The **Add Host** database picker includes PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, ClickHouse, CockroachDB, TiDB, OceanBase (MySQL), openGauss, DM8 and KingbaseES. It also offers Redis, MongoDB, Elasticsearch and OpenSearch.

<details>
<summary>View the database connection types</summary>

<img src="docs/images/readme/en/database-types.png" width="580" alt="Database options in Add Host, with PostgreSQL selected" />

</details>

For a reachable service, the connection form lets you select an egress route, a configured proxy or an SSH jump host. For a computer behind NAT, open **All features → Connect agents**. Choose a configured official relay or set up your own, install Bastrio Connect on the computer, then approve it in the workspace. Its services appear in **Hosts**.

## Docker, hosting and diagnostics

- **Docker** connects through an authorized SSH host. Inspect container logs and resource usage, manage Compose projects, and browse images, volumes and networks. Docker access is enabled for selected user groups.
- **Hosting** lets an organization register a name under an available root domain, add DNS records, and publish a container port, host or folder as a site. The same panel tracks sites and HTTPS certificates. Available roots and quotas follow the workspace account.
- **Online tools** run HTTP, DNS and TLS checks from selected regional nodes and provide WHOIS/RDAP lookups. The **Developer toolbox** runs locally in the browser for tasks such as formatting JSON, comparing text, generating hashes and checking cron schedules.

<details>
<summary>See the JSON formatter with a sample release manifest</summary>

<img src="docs/images/readme/en/json-formatter.png" width="680" alt="Developer toolbox validating a one-line release manifest and displaying the formatted JSON" />

</details>

## Team access, files and notes

Switch workspaces to work with a different team. Workspace owners can invite members and grant access to individual resources. **Workspace activity** records who performed an action. **Command guard** lets the workspace review or block terminal commands that match its rules.

**Cloud Storage** collects uploads, cached downloads, editor snapshots and supported database backups. The file list shows the source and remaining retention time. You can download a file, share it or move it to Trash.

<img src="docs/images/readme/en/cloud-storage.png" width="550" alt="Cloud Storage listing three sample release files with their retention times and file actions" />

Use **Encrypted Notes** for a runbook that needs its own password. Write in Markdown, preview it, then encrypt and save. The note body is encrypted. Titles and tags remain visible to the service. Saved host credentials have a separate vault and use AES-256-GCM at rest. Under **Settings → Account & security** you can enable two-factor authentication and review signed-in devices. [SSH credential and session security](https://bastr.io/en/articles/secure-online-ssh/)

## AI assistant and MCP

The built-in **AI Assistant** can follow the focused session or open a general chat. **AI CLI** is available for working with Codex or Claude Code inside supported SSH sessions. To connect an external MCP client, use Bastrio’s Streamable HTTP endpoint at `https://bastr.io/api/mcp`.

- **OAuth.** In a client that supports it, add the endpoint and review the browser consent screen. You can revoke access in **Connected Apps (OAuth)**.
- **API key.** Open **MCP API keys → Create Key**, select permissions and an expiry, and store the key in the client’s secret settings. For example, a client that only reads the host list and database data can request `assets:read` and `database:read`.

Once connected, try asking your client to list the hosts in your workspace. The client starts with `identity.get` and discovers tools through `tools/list`. If an operation returns `approval_required`, review the linked request in the browser. **Operation Records** shows the operation history.

<img src="docs/images/readme/en/mcp-permissions.png" width="580" alt="MCP key form with only the host and database read permissions selected" />

[Client setup and plugin installation](docs/plugin-install.md) · [MCP key management](https://bastr.io/workspace/integrations/mcp/api-keys)

## Guides and project information

This repository contains the public guides and the MCP plugin manifests. [Browse the guides by language](docs/articles/README.md) · [Plugin manifest](plugin.json) · [MCP configuration](mcp.json)

[Website](https://bastr.io/en/) · [Support](mailto:sup@bastr.io) · [Report an issue](https://github.com/cihalqe/bastrio/issues) · [Repository license (GPLv3)](https://www.gnu.org/licenses/gpl-3.0.html)

[简体中文](docs/readme/README.zh-CN.md) · [繁體中文](docs/readme/README.zh-TW.md) · [日本語](docs/readme/README.ja.md) · [한국어](docs/readme/README.ko.md) · [Español](docs/readme/README.es.md) · [Deutsch](docs/readme/README.de.md) · [Français](docs/readme/README.fr.md) · [Português](docs/readme/README.pt.md) · [العربية](docs/readme/README.ar.md)
