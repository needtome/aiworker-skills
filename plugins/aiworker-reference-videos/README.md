# AI Worker — Справочные видео / AI Worker — Reference Videos

Узкий MCP-плагин kra.name для установки и проверки расширений AI Worker и AI Worker Recorder и записи обучающего видео через захват экрана, взведённый владельцем. MCP: `https://kra.name/app/api/mcp/reference-video`, OAuth scope `reference-video`.

## Права и данные

**RU.** Проверяет состояние браузерного расширения AI Worker и Recorder, выдаёт инструкции и ссылки установки, читает руководство, статус и настройки Recorder, управляет только ограниченным списком действий записи в выбранном клиентском браузере. Подключение к браузеру возможно лишь после того, как владелец сам выбрал вкладку и взвёл Recorder. На Android владелец принимает системное согласие на запись экрана. Плагин не предоставляет произвольное управление браузером, чтение страниц, данные аккаунта, сайты, контент-план, задания, чаты, рассылки, оплату или ключи.

**EN.** Checks AI Worker and AI Worker Recorder extension readiness, provides installation links and the recording guide, reads Recorder status/settings, and controls a limited list of capture actions in the selected client browser. Browser attachment requires the owner to select a tab and arm Recorder. On Android, the owner accepts the system screen-recording prompt. The plugin does not provide general browser control, page reading, account data, website management, content plans, automations, chats, messaging, billing or keys.

Only the screen and session selected by the owner are recorded. The owner must keep credentials, one-time codes, API keys and private customer data out of the frame. See [kra.name privacy policy](https://kra.name/privacy/) and [terms](https://kra.name/offer/). Support: [kra.name contacts](https://kra.name/contacts/).

## Installation

- **OpenAI Apps:** upload this folder's `plugin.json`, `mcp.json` and `assets/` through the Apps developer portal. OAuth uses DCR and the dedicated `reference-video` resource. Do not use a broad AI Worker API key.
- **Claude:** add `needtome/aiworker-skills`, install `aiworker-reference-videos`, then authorize its remote MCP connector.
- **Claude Code:** install `aiworker-reference-videos` from the public plugin marketplace.
- Official extension packages: [AI Worker extension](https://kra.name/app/downloads/aiworker-extension-chrome.zip) and [AI Worker Recorder](https://kra.name/app/downloads/aiworker-recorder-chrome.zip). Browser permission setting: [AI Worker panel → Browsers](https://kra.name/app/panel/browsers).

Claude Code command: `/plugin install aiworker-reference-videos --marketplace needtome/aiworker-skills`.

## Recording workflow

Install the bundled skill, then call `browser_targets` to check that both extensions are installed and connected. If anything is missing, call `browser_extensions_install`. Read `video_recording_guide`, prepare scenes, ask the owner to arm Recorder on the chosen tab, and capture each requested interface language separately. Use `recorder_read` for status/settings and `recorder_control` for supported capture actions. Stop/save, verify status, disarm and release the browser session. Follow the guide for privacy settings, scene timing, Android consent and final video checks.

## Files

- `plugin.json`, `mcp.json`: OpenAI app identity, bilingual scope disclosure, icon, OAuth resource and review cases.
- `.claude-plugin/plugin.json`, `.mcp.json`: Claude plugin and remote MCP declaration.
- `skills/aiworker-reference-videos/SKILL.md`: installation/readiness and reference-video workflow.
- `assets/reference-video-icon.svg` and `.png`: icon source and 512 × 512 listing image.

For current store status and owner submission steps, see [`docs/cards/4125/store-checklist.md`](../../../../docs/cards/4125/store-checklist.md).
