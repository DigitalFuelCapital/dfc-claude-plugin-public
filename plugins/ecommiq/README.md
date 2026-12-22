# EcommIQ

Ask your assistant questions about your company's ecommerce data in plain language: revenue, orders,
AOV, customers, retention, marketing spend and ROAS. The plugin connects Claude or Codex to
EcommIQ, the business intelligence platform owned and operated by Digital Fuel Capital (DFC).

## Requirements

You need an EcommIQ account, and Digital Fuel Capital must have turned on AI access for your
company. You only see data for the companies your account can access. The first time the assistant
uses EcommIQ, a browser window opens so you can sign in to EcommIQ and approve access.

## What the plugin contains

- **The EcommIQ connector**, a remote service hosted by EcommIQ. Sign-in, permissions and all data
  access are handled by EcommIQ.
- **A report navigator skill** that helps the assistant find which EcommIQ report answers a
  question, where it sits in the sidebar, and which metrics and filters it supports.

Nothing runs on your computer.

## What the connector can do

- List the companies and data sources your account can access.
- Find and explain EcommIQ reports.
- Answer questions using governed business metrics, so figures match their EcommIQ definitions.
- Run read-only queries against your company's data. Longer queries run as a background job that
  the assistant checks on and then reads the results from.
- Show product images in an inline gallery. The gallery appears in Claude on the web and desktop;
  other clients may show a text summary instead.

## What the connector can change

Your business data is read-only: the connector cannot change or delete it. The connector can:

- **Send an issue report** to the EcommIQ team, when you ask the assistant to report a problem.
- **Publish custom dashboards.** When you ask, the assistant can publish a dashboard for your own
  company, and change, replace, hide or archive a dashboard you own. Everyone with access to your
  company can see it as soon as it is published, unless you publish it as inactive. View-only
  accounts cannot publish. Digital Fuel Capital staff can publish for any company and can limit who
  sees a dashboard, and admins can change any dashboard.
- **Log feature releases** (EcommIQ admins only). Admins can add and edit entries in the EcommIQ
  feature release log. The connector cannot delete entries.

## Data handling

The connector talks only to EcommIQ, with one exception: in clients that show the product image
gallery, public product photos load from Shopify's image service directly in your client, and those
images are not sent to the AI model. Report descriptions and query results are returned to your AI
client as part of your conversation. EcommIQ records each request (user, tool, parameters, result
summary and timing) for security, auditing and support, and may keep query results for up to 24
hours. Access is checked on every request and stops immediately if your account or your company's
AI access is turned off. See the EcommIQ privacy policy linked from this listing.

## Support

Ask your assistant to "report an issue with EcommIQ", or contact your Digital Fuel Capital team.

## License

MIT
