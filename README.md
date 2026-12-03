# Anonymetrics for Claude

Official Claude plugin for [Anonymetrics](https://www.anonymetrics.io), cookieless web analytics
hosted in the EU. It connects Claude to your Anonymetrics account through the Anonymetrics MCP
server and adds a skill that teaches Claude how to read cookieless metrics correctly.

Ask Claude things like:

- "Give me last week's report for my site and compare it with the week before."
- "Which pages and sources bring the most visitors and conversions?"
- "How are my Core Web Vitals on mobile?"
- "Did the latest audit find anything that got worse? Is any monitor down?"
- "Which Search Console queries are close to the first page?"
- "How do I install the Anonymetrics pixel on WordPress or with Google Tag Manager?"

Works in English and Spanish.

## What's inside

- **MCP connector**: `https://mcp.anonymetrics.io` (remote, OAuth). Read-only by default; creating
  or deleting conversion goals requires an API key with write permission and an explicit
  confirmation.
- **Skill `anonymetrics`**: workflows (weekly report, period comparison, goals, Web Vitals,
  audits, uptime, SEO ideas), installation guides and rules for reading cookieless figures
  (estimated visitors, no summing daily uniques, rolling windows).

## Requirements

An Anonymetrics account and an API key from the dashboard
(<https://app.anonymetrics.io/dashboard/api-keys>). You authorize it on the Anonymetrics
screen when Claude connects; never paste the key into the chat.

## Install

- **Claude Code**: `/plugin install anonymetrics --marketplace MonolitDigital-Products/anonymetrics-claude-plugin`,
  then `/mcp` to authorize. Once listed in the Claude directory, `/plugin install anonymetrics` also works.
- **Claude.ai and Claude Desktop**: install it from the directory, or add the connector manually
  (Customize → Connectors → custom connector → `https://mcp.anonymetrics.io`).

## Privacy

Anonymetrics only returns aggregated figures; it does not expose individual visitors or session
recordings through this plugin. Data is processed in the European Economic Area. Privacy policy:
<https://www.anonymetrics.io/politica-de-privacidad>.

## Support

<https://www.anonymetrics.io> · issues in this repository.

---

# Anonymetrics para Claude (español)

Plugin oficial de Anonymetrics, analítica web sin cookies alojada en la UE. Conecta Claude con tu
cuenta mediante el servidor MCP de Anonymetrics y añade una skill que le enseña a leer bien las
métricas sin cookies: informes, comparar periodos, fuentes y páginas, objetivos, Core Web Vitals,
auditorías, uptime, Search Console e instalación del píxel.
