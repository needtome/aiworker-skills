---
name: aiworker-reference-videos
description: Check AI Worker and AI Worker Recorder installation and connection, then guide owner-authorized reference-video capture in a selected browser or Android device.
---

# AI Worker — Справочные видео

Use only the `aiworker-reference-videos` MCP connection. The server permits extension readiness checks, installation guidance, the recording guide, `recorder_read` for status/files/settings, and `recorder_control` for a small list of capture actions. Browser attachment is limited to the owner's selected client browser after Recorder is armed; arbitrary browser commands and general page reading are rejected.

## Readiness check

1. Call `browser_targets`; check the selected browser's `online`, `mcp_allowed`, AI Worker extension and Recorder status. If the browser is not known, ask which browser (Chrome, Edge, Brave, Opera or Yandex).
2. Call `browser_extensions_install` with the selected browser if an extension is missing. Official downloads: [AI Worker extension](https://kra.name/app/downloads/aiworker-extension-chrome.zip) and [AI Worker Recorder](https://kra.name/app/downloads/aiworker-recorder-chrome.zip). The panel's browser permission is at [Browsers](https://kra.name/app/panel/browsers). Never request or paste an API key in chat.
3. Do not promise recording until both extensions are installed, the browser is online and connected, and Recorder is armed on the chosen tab. Ask the owner to click the Recorder icon and verify the armed state. For Android, the owner must accept the system screen-capture consent.

## Recording workflow

1. Call `video_recording_guide` and follow the current server guide. The browser extension controls the owner's selected page; Recorder captures the screen, cursor, narration and subtitles. The phone path requires owner consent. Never use this plugin to browse a site or make unrelated changes.
2. Prepare `scenario.md` before capture. Each scene must specify the URL, actions, spoken line, what must be visible in the final frame, and how long to hold it. Use real representative data, not secrets. Record each requested interface language separately.
3. If a high-cost model leads the reference video (Claude Opus/Fable or Codex Astra/Sol), it writes `scenario.md` and starts a separate low-cost capture session using the same MCP: Claude Code Agent with `model:"sonnet"` (or `claude --model sonnet -p`), Codex `codex exec -m gpt-6-luna`. Only one capture session may record at a time. The capture model follows the scenario exactly; on any deviation it calls `recording_pause` and returns a question to the scenario author, without improvising. The authoring model accepts and sends the recording.
4. Before capture, use `recorder_read {action:"recording_settings_get"}` to verify Recorder settings and privacy choices. Privacy masking is off by default; change it only when the owner requested it. Keep passwords, one-time codes, tokens, keys and private customer data out of frame.
5. Use `recorder_control` with the supported actions from `video_recording_guide`: `recording_start`, pause/resume, marker/caption/highlight, rewind, and stop/save. Voice and action run together. Move the cursor to each target, hover 1–1.5 s, then click; hold the result in frame at least 3 s (for text, 2.5 s + 0.3 s per 5 words). Type character by character under the voice, wait 1.5 s after typing before Send, and allow at least 4 s from cursor arrival to the next screen change. Do not end a spoken line on a still screen. Follow speak → hover → wait → click → hold result → pause, and review the finished video at 1× speed. Refresh browser references after the page changes. If a segment is wrong, use the supported rewind action rather than replaying unrelated steps.
6. Use `recorder_read {action:"recording_status"}` to verify the take, then disarm Recorder and release the browser session. Do not claim a final video passed checks that were not run. This plugin does not upload the recording to third parties.

## Privacy and permissions

This plugin accesses extension readiness, the selected client browser's Recorder capture session, recording status and the capture the owner chose to save. It does not expose general website browsing, account data, content plans, automations, chats, messaging, billing or API keys. A visible page may contain personal data; check the frame before recording and use only an owner-authorized account and test/preview site.
