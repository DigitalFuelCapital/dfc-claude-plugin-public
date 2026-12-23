# EcommIQ connector

Install the EcommIQ plugin to connect Claude or Codex to [EcommIQ](https://ecommiq.tools) and ask questions about your company's ecommerce
data in plain language: revenue, orders, AOV, customers, retention, marketing spend and ROAS.

EcommIQ ([ecommiq.tools](https://ecommiq.tools)) is owned and operated by
[Digital Fuel Capital](https://digitalfuelcapital.com) (DFC). This
repository contains DFC's EcommIQ plugin and marketplaces for Claude and Codex. The plugin is published and maintained
by DFC. The plugin contains the connector configuration and a report-navigation skill; all data
access, sign-in and permissions are handled by EcommIQ.

## Who can use it

You need an EcommIQ account at [ecommiq.tools](https://ecommiq.tools), and Digital Fuel Capital must
have turned on AI access for your company. You only see data for the companies your account can
access. If sign-in succeeds but your AI client reports that access is denied, ask your Digital Fuel Capital
contact to enable AI access for your company.

## Install in Codex

Use a current Codex CLI with `codex plugin` support:

```sh
codex plugin marketplace add DigitalFuelCapital/dfc-claude-plugin-public
codex plugin add ecommiq@dfc
```

Restart the desktop app or start a new CLI session, and authenticate with EcommIQ when prompted.
In the CLI, use `/plugins` to inspect the installed plugin and `/mcp` to check the server connection.
The marketplace installs both the `ecommiq` MCP server and the `report-navigator` skill.

For local development, add the repository checkout instead of the GitHub source:

```sh
codex plugin marketplace add /absolute/path/to/dfc-claude-plugin-public
codex plugin add ecommiq@dfc
```

Codex and Claude authenticate separately. An existing Claude connection does not grant Codex access.
If OAuth fails, ask DFC to check the server's client-registration and callback support for Codex;
this repository packages the connector but does not implement the authentication server.

See OpenAI's [plugin packaging](https://developers.openai.com/plugins/build/plugins) and
[MCP setup](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) documentation.

## Connect another MCP client

The same EcommIQ backend can be configured directly in clients that support Streamable HTTP MCP
and the server's OAuth flow:

```text
https://ecommiq.tools/api/mcp/v1/ecommiq
```

For example, to connect only the server in Codex without installing the plugin:

```sh
codex mcp add ecommiq --url https://ecommiq.tools/api/mcp/v1/ecommiq
codex mcp login ecommiq
```

This server-only setup does not install the report-navigation skill. Choose either the plugin or
the direct server setup to avoid duplicate tools. Other MCP clients need their own configuration
and authentication; their compatibility is not established by the plugin package alone.

## Install in claude.ai or Claude Desktop

EcommIQ is listed in Anthropic's directory.

1. Open [**Plugins**](https://claude.ai/customize/plugins) (**Customize → Plugins** if your sidebar
   shows **Customize**), select **EcommIQ**, then select **Add**.
2. Open EcommIQ from your plugins and connect `ecommiq` under **Connectors**. A browser window opens
   at ecommiq.tools: sign in if prompted, then click **Approve**.
3. Start a new chat and ask a question, for example "What was revenue by month this year?"

Updates arrive automatically. The plugin also becomes available in Claude Code when you sign in there
with the same account.

On a Team or Enterprise plan, an Owner controls which plugins and connectors you can use. If EcommIQ
is not listed, or you cannot connect `ecommiq`, ask an Owner to follow
[the organization steps](#install-for-your-whole-claude-organization-team-and-enterprise).

### Install from the DFC marketplace instead

Use this only if you cannot install from the directory.

1. Open **Plugins**, choose **Add → Add marketplace**, and enter the GitHub URL:
   ```
   https://github.com/DigitalFuelCapital/dfc-claude-plugin-public
   ```
2. Select **EcommIQ** from that marketplace, add it, and connect `ecommiq` as described above.

To get updates, use **Check for updates** on the marketplace or turn on **Sync automatically**.

Install from the directory or the marketplace, not both, to avoid duplicate tools. To switch to the
directory version, first remove the marketplace under **Add → Manage marketplaces**. This also
uninstalls every plugin you added from it.

## Install for your whole Claude organization (Team and Enterprise)

An Owner makes the plugin and its connector available, then each member connects their own account.

1. Open **Organization settings → Plugins & skills → Inventory** and find **EcommIQ**. If plugins from
   Anthropic's directory are not listed, choose **Add → Add marketplace → Browse Anthropic sources**
   and add the directory.
2. Open the menu on the EcommIQ row and set **Default access** to **Available to install**,
   **Installed by default** or **Required**.
3. Open **Organization settings → Connectors** and add the **EcommIQ** connector. Making the plugin
   available does not add its connector.
4. Each member connects `ecommiq` from the plugin's page and signs in with their own EcommIQ account.
   They see only the companies that account can access.

Some accounts show **Library → Plugins** instead of **Plugins & skills**. See Anthropic's guide to
[managing plugins for an organization](https://claude.com/docs/plugins/admin).

## Install in Claude Code

If you added the plugin in claude.ai or Claude Desktop, it syncs to Claude Code the next time you
start a session signed in to the same account. To install it in Claude Code only:

```
/plugin marketplace add DigitalFuelCapital/dfc-claude-plugin-public
/plugin install ecommiq@dfc
```

The first time Claude uses an EcommIQ tool, Claude Code opens the same browser sign-in. Run `/mcp`
to check that the `ecommiq` server is connected.

To get updates later:

```
/plugin marketplace update dfc
```

## What the connector can do

- List the companies and data sources your account can access.
- Find which EcommIQ report covers a question, where it sits in the sidebar, and which metrics
  and filters it supports.
- Answer questions using governed business metrics, so figures match their EcommIQ definitions.
- Run read-only SQL queries against your company's data for ad-hoc analysis, including longer
  queries in the background.
- Report a problem with EcommIQ to the EcommIQ team.

The plugin is read-only for your business data: it cannot change or delete it. What it can change:

- **Issue reports.** Reports you ask the assistant to file are sent to the EcommIQ team.
- **Custom dashboards.** Client accounts can publish a dashboard for their own company, and change,
  replace, hide or archive one they own. Everyone with access to the company can see it as soon as it
  is published, unless it is published as inactive. View-only accounts cannot publish. Digital Fuel
  Capital staff can publish for any company and can limit who sees a dashboard; admins can change any.
- **Feature release log** (EcommIQ admins only). Admins can add and edit entries; the connector
  cannot delete them.

## Package layout

- `plugins/ecommiq/plugin.json` and `mcp.json`: portable plugin metadata and MCP configuration,
  including Codex presentation metadata in `extensions.com.openai`.
- `.agents/plugins/marketplace.json`: Codex marketplace pointing to the shared plugin directory.
- `.claude-plugin/marketplace.json` and `plugins/ecommiq/.claude-plugin/plugin.json`: Claude
  marketplace and plugin metadata.
- `plugins/ecommiq/.mcp.json`: the same MCP endpoint in Claude's configuration format.
- `plugins/ecommiq/skills/`: shared client-neutral skills.

When releasing an update, keep the portable and Claude plugin identity, version and description
aligned with the Claude marketplace entry. Keep the endpoint in `mcp.json` and `.mcp.json` aligned;
their transport labels differ (`streamable-http` and `http`).

## Privacy and security

- Sign-in uses OAuth 2.1 with PKCE. The AI client never sees your EcommIQ password.
- Access is checked on every request. If your account or your company's AI access is turned off,
  the plugin stops working immediately.
- Query results are returned to your AI client as part of your conversation and are subject to
  that client's plan and workspace data retention settings.

## Support

Ask your assistant to "report an issue with EcommIQ", or contact your Digital Fuel Capital team.

## License

[MIT](LICENSE)
