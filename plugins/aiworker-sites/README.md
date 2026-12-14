# AI Worker — Сайты / AI Worker — Sites

Узкий MCP-плагин kra.name для работы только с подключёнными сайтами аккаунта и его контент-планом. MCP: `https://kra.name/app/api/mcp/sites`, OAuth scope `sites`. Плагин не получает полный доступ общего AI Worker MCP.

## Права и данные

**RU.** Читает список подключённых сайтов, объявленные ими способности, строки контент-плана на сегодня и их готовые результаты. Может предложить действие способности сайта или добавление/перенос/отмену строки контент-плана. По просьбе сдать материал использует способность сайта, чтобы создать черновик, и возвращает его статус вместе со строкой плана. Изменения выполняются только в подключённом аккаунте через существующее согласование. Публикация сразу допускается только по отдельному запросу владельца; по умолчанию готовится черновик. Не видит онлайн-чаты, задания, рассылки, другие аккаунты, оплату, API-ключи и общие инструменты MCP.

**EN.** Reads connected sites, their declared abilities, today's content-plan rows and existing outputs. It can propose a site ability action or add, reschedule or cancel a content-plan row. When asked to submit material, it uses the site's ability to create a draft and returns its status with the plan row. Changes stay within the signed-in tenant and use the existing approval flow. Immediate publication requires the owner's explicit request; draft is the default. It cannot access online chats, automations, messaging, other tenants, billing, API keys or general MCP tools.

The service processes only the data needed for the requested site/content-plan action. See [kra.name privacy policy](https://kra.name/privacy/) and [terms](https://kra.name/offer/). Support: [kra.name contacts](https://kra.name/contacts/).

## Installation

- **OpenAI Apps:** upload this folder's `plugin.json`, `mcp.json` and `assets/` through the Apps developer portal. OAuth uses DCR and the dedicated `sites` resource. Do not use a broad AI Worker API key.
- **Claude:** add the public repository `needtome/aiworker-skills`, install `aiworker-sites`, then connect the remote MCP server at the URL in `.mcp.json` through Claude's connector authorization flow.
- **Claude Code:** use the plugin marketplace at `https://github.com/needtome/aiworker-skills` and select `aiworker-sites`.

Claude Code command: `/plugin install aiworker-sites --marketplace needtome/aiworker-skills`.

## Daily content plan

Install the bundled `aiworker-sites` skill. It explains how to prepare only missing material for today's rows without duplicates, and how to schedule that workflow in Claude Desktop/Cowork or Codex Automations. Scheduling material preparation does not authorize publication.

## Files

- `plugin.json`, `mcp.json`: OpenAI app identity, permission disclosure, icon, OAuth resource and review cases.
- `.claude-plugin/plugin.json`, `.mcp.json`: Claude plugin and remote MCP declaration.
- `skills/aiworker-sites/SKILL.md`: site and daily content-plan workflow.
- `assets/sites-icon.svg` and `.png`: editable icon source and 512 × 512 listing icon.

