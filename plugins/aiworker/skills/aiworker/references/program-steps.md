# Program steps (task scenarios)

Generated from the server's catalogue — the same list the AI Worker editor and its own AI use. A program is
`{"start_url": "https://…", "steps": [ {"op": "…", …}, … ]}`. Values may use variables: `{{item.title}}`,
`{{d.reply}}`, `{{params.profile}}`, filters `{{query|url}}`, `{{list|count}}`, `{{x|json}}`. Account-wide reusable values are
`{{account.NAME}}`; read-only profile values are `{{company.name}}`, `{{company.site}}`, `{{company.email}}`, and `{{owner.name}}`.
Only referenced global values are sent to the task runtime; missing values block the run, and values marked personal are
masked in runtime logs and reports. Keys in API requests use `{{secret.NAME}}` in `api` steps; built-in services use keys connected in Settings → Integrations. Steps marked «kind: web» are for
site tasks, «telegram» for Telegram tasks, «common» for both. `classify` uses Jev for a quick yes/no or short-list first filter; send uncertain or nuanced cases to `decide`. Its `key_source` is `auto` (your Jev key first, then the shared platform key), `own`, or `platform`. The platform key spends the task account token limit; your own key is billed by TypeSafe. A step that sends something (`submit: true`, `tg_send`) runs only after a `decide` allowed it or the owner approved the item and the runtime entered `procedures.respond`. `persona_reply` saves a draft by default and stops the remaining steps for that event until approval; task mode `auto` is an explicit alternative. The approved procedure receives the current editable text as `d.reply`.

## Popular YouTube video → reviewable Russian short (ADR-536)

Use the existing tenant-owned `youtube_popular_search` user template in a source task (the task-285 style search). It must save each result with `title` and `url`; connect its delivery to the receiver task with `params.deliver.tasks: [<receiver task id>]`. The receiver can set `params.event_pick` to `best` and `params.events_per_run` to `1`; incoming events are scored once and the highest-interest due event is selected (ADR-530; unscored or failed scoring starts at 50).

The receiver reads the source video, creates a new script, renders an MP4, saves it as a draft item, then sends that video to the configured owner-review Telegram destination. `video_remake_script` is a public, server-only step template. It requires the transcript and accepts the original title, URL and detected transcript language. It asks for Russian wording based only on transcript facts, as JSON `{title, scenes:[...]}`. `video_from_text` validates the JSON shape, Russian scene text, links, source framing, scene length (about 8 seconds each) and total length (about 60 seconds); it also accepts plain scene lines. The JSON title is retained as `video_title` on the saved item. No upload or publish step belongs in this review pipeline.

```json
{
  "params": {
    "event_pick": "best",
    "events_per_run": 1,
    "deliver": {
      "employee_telegram": {"account_id": "<connected Telegram account id>", "recipient": "<owner Telegram username or chat id>"}
    }
  },
  "mode": "draft",
  "program": {
    "steps": [{"op":"for_each","list":"events","as":"item","limit":1,"steps":[
      {"op":"youtube_transcript","where":"server","url":"{{item.url}}","languages":"auto","key_source":"auto","into":"transcript","required":true},
      {"op":"use","template":"video_remake_script","where":"server","params":{
        "transcript":"{{transcript.text}}","source_title":"{{item.title}}","source_url":"{{item.url}}","language":"{{transcript.language}}"
      }},
      {"op":"video_from_text","where":"server","text":"{{video_remake_script}}","formats":"9:16","image_mode":"stock","allow_ai_fallback":false,"cover":"frame","into":"video"},
      {"op":"save"}
    ]}]
  }
}
```

Connect the source task by setting its own `params.deliver.tasks` to the receiver task ID. Turn on the receiver's video delivery destination using a connected employee Telegram account; `notify` sends text only and does not attach the MP4. The current video-delivery authorization requires the recipient to match the Telegram identity linked to the platform owner, and a cross-company sending account must be explicitly authorized. `save` stores the rendered file with the event; after the run, the normal employee-Telegram outbox sends the finished MP4 and caption for review. A draft remains unpublished until a person approves it and publishes separately.

## Semantic field bindings

`selector` can be a CSS/XPath string or a semantic descriptor. The shared runtime resolves visible elements by an
accessible name, explicit label, placeholder, `aria-label`, button text, or role. Text is matched after normalizing
whitespace and case; an exact match wins over a partial match. If multiple best matches remain, the step fails and lists
the candidate elements; it never picks one arbitrarily. A missing match is also a step error for required actions.

```json
{"op":"set_value","selector":{"by":"label","any":["Текст ставки","Коментар до ставки","Proposal text"]},"value":"{{item.text}}"}
```

Allowed `by` values: `label`, `placeholder`, `aria-label`, `button`, `role`, `name`. `role` also supplies a role, such as
`{"by":"role","role":"combobox","any":["Portfolio work"]}`. The selector resolver is shared by the extension's
client browser and the server's Playwright driver.

## Freelancer.com bid safeguards

Attach listing guards directly to the `persona_reply` step so they run on the collected project card before any persona
or reply-generation call. `max_bids` and `max_age_minutes` are structured integer limits; set them to 77 and 30 for
the Freelancer.com rule. A `decide` step also accepts these guards, but it cannot protect an earlier `persona_reply`;
put them on `persona_reply` when the persona must not run for stale or crowded projects.

For a Place Bid click, configure `confirm.minimum_retry` with the currency, bid field selector, and variables holding
the bid and expected bid. Add `minimum_selector` when the form shows its minimum as text; otherwise the runtime reads
the bid input's native `min` attribute. The runtime keeps the project budget unless that displayed form minimum is
higher, then uses and verifies the minimum. Use `timeout_outcome:"uncertain"` so an unconfirmed submit remains
`pending_verification`. A new Your bid marker or bid-edit control confirms success; an error inside the bid modal
records `not_sent` with the site's message.

Freelancer.com persona replies and job-site vacancy replies receive the detected language of the customer's project or
vacancy title/description, independent of site UI language, and are checked after generation. One rewrite is allowed for a
mismatch; a second mismatch fails the item. The structured `decision:"skip"` is terminal and cannot
become a draft or bid. The final reply is stripped of known service labels and checked before the submit procedure.

## Freelancehunt bid template (`fh_bid`, ADR-207)

`fh_bid` is a platform web template for `freelancehunt.com`, restricted to `client_browser`. It takes `project_url`
(must contain `/project/` on the exact Freelancehunt host), approved `text`, positive `price`, `days` (1–365), optional
`currency`, optional portfolio `sample_title`, and `mode` (`fill_only` by default, or `submit`). It opens the project,
checks login/closed/already-bid states, opens and fills the form, reads back the supplied values, and saves a screenshot.
It chooses one exact portfolio option title from a custom combobox as well as from a native select. Missing or duplicate
titles fail the step. `fill_only` leaves the form unsent. `submit` clicks with `submit:true`, checks the existing task
decision and server permit, verifies a success notice or closed form, and saves a second screenshot. A Cloudflare
challenge stops for the owner to handle in their own browser; the template does not bypass it.

For webhook items or a task-built `items` list, pass the values per item. Keep `decide` and the `d.action == send`
condition before the template so a task in automatic mode sends only the items its regular decision approved. There is
no extra confirmation for each item, and every submission still passes ADR-094's `permit(action_id)` and ADR-200's
server pacing limits.

```json
{
  "start_url":"https://freelancehunt.com/",
  "steps":[{"op":"for_each","list":"events","as":"item","limit":10,"steps":[
    {"op":"decide","input":["item"],"into":"d"},
    {"op":"if","cond":{"var":"d.action","eq":"send"},"then":[{
      "op":"use","template":"fh_bid","where":"client_browser","params":{
        "project_url":"{{item.project_url}}","text":"{{item.text}}","price":"{{item.price}}",
        "days":"{{item.days}}","sample_title":"{{item.sample_title}}","mode":"submit"
      }
    }]}
  ]}]
}
```

Example task pacing: `max_actions_per_day=10`, `min_interval_minutes=60`, `events_per_run=10` and optionally
`event_max_age_minutes=1440`. Keep `fill_only` while validating labels in the owner's logged-in browser. After the owner
confirms the live checklist, the original draft templates #30/#31 can be archived with
`cd laravel && php artisan automation:archive-freelancehunt-drafts --live-validated`; this command preserves both rows
and their versions and has not been run by the DEV implementation.

## freelancermap application template (`fm_apply`, ADR-288)

`fm_apply` is a platform web template for `freelancermap.com`. It runs in the AI employee's server browser by default
(`server`; `client_browser` is also allowed), because that is where the freelancermap login lives. It takes `project_url`
(`https://www.freelancermap.com/project/<slug>`), approved `text` (up to 4000 characters), `mode` (`fill_only` by default,
or `submit`), `send_email` and `send_phone` (`yes` by default, or `no`) and an optional `already_applied_pattern` (the
site's «already applied» wording as a regular expression; English and German defaults). It stops with an error on a
browser check, a logged-out browser or «Applications remaining this month: 0/N», and with `ok` on an earlier application
or a closed project. freelancermap shows two forms: its own (a required «Message» box, optional attachments, the contact
checkboxes) and an agency's embedded form (resume upload, name, phone, salary…). The agency form is never filled: the
template stops `ok` with «форма агентства: отклик нужно отправить вручную». On its own form it types the text, reads it
back, sets the two checkboxes and, for `submit`, clicks «Send application» with `submit:true`, the task's permit and
pacing, and a site confirmation (no confirmation within 20 s is `uncertain`). freelancermap has no working RSS feed; the
list reader `freelancermap_new_projects` collects title, url, card text, client, location, remote share, contract type,
start and publication time from one list page.

```json
{
  "start_url":"https://www.freelancermap.com/",
  "steps":[{"op":"for_each","list":"events","as":"item","limit":20,"steps":[
    {"op":"goto","url":"{{item.url}}","where":"server"},
    {"op":"persona_reply","persona_id":"756","url":"{{item.url}}","instruction":"…","into":"d","where":"server"},
    {"op":"if","cond":{"var":"d.decision","eq":"respond"},"then":[{"op":"call","name":"respond"}],"else":[{"op":"save"}]}
  ]}],
  "procedures":{"respond":[{"op":"use","template":"fm_apply","where":"server",
    "params":{"project_url":"{{item.url}}","text":"{{d.reply}}","mode":"submit"}}]}
}
```

## DOU application and Gmail send templates (ADR-314)

`dou_apply` applies to a DOU vacancy in `client_browser` (`jobs.dou.ua/companies/*/vacancies/*`). It checks the sign-in
state and the site's already-applied wording before opening the reply form, writes and reads back the approved cover
letter, and leaves the DOU profile CV in place. `fill_only` is the default; `send` uses `submit:true` and the task permit,
and reports success only when DOU shows a confirmation. Synthetic public fixtures cover expected Ukrainian, Russian and
English accessible button labels; live DOU markup has not been verified.

`gmail_send` checks the expected Gmail account in the open `mail.google.com` UI before opening Compose. It fills one
recipient, subject and body, verifies the subject and text, and leaves the draft open by default. `send` uses the task
permit and waits for Gmail's sent confirmation. It is restricted to `client_browser`. The extension uploader accepts a
protected file id, but it cannot resolve a tenant-storage path for this template, so attachments are not an input.

For task-style vacancy programs, put the sending template in `procedures.respond` after `persona_reply` has returned
`d`. The decision includes `d.contact_email` only when the page explicitly shows an application email, verified against
the page text; `d.subject` is optional and uses an explicit page subject or visible vacancy title. Route `jobs.dou.ua`
to `dou_apply`; route `rabota.md` (or another page without an apply template) to `gmail_send` only when
`d.contact_email` exists. Add `mail.google.com` to the task targets for Gmail. Use `mode:"send"` only in the approved
respond procedure; use `fill_only` to validate a browser form without sending. Gmail requires a nonempty subject; if the
page has no visible title or subject, leave the email unsent until the owner supplies one.

```json
{
  "start_url":"https://jobs.dou.ua/",
  "steps":[{"op":"for_each","list":"events","as":"item","steps":[
    {"op":"goto","url":"{{item.url}}","where":"client_browser"},
    {"op":"persona_reply","persona_id":"756","url":"{{item.url}}","instruction":"Оціни вакансію та підготуй відгук. Якщо на сторінці є адреса для відгуку e-mail, вкажи її лише якщо вона явно показана.","into":"d","where":"client_browser"},
    {"op":"if","cond":{"var":"d.decision","eq":"respond"},"then":[{"op":"call","name":"respond"}]}
  ]}],
  "procedures":{"respond":[{"op":"if","cond":{"var":"item.url","contains":"jobs.dou.ua"},"then":[{"op":"use","template":"dou_apply","where":"client_browser",
    "params":{"vacancy_url":"{{item.url}}","text":"{{d.reply}}","mode":"send"}}],"else":[
      {"op":"set","var":"vacancy_contact_email","value":"{{d.contact_email}}"},
      {"op":"if","cond":{"var":"vacancy_contact_email","ne":""},"then":[
        {"op":"set","var":"vacancy_subject","value":"{{d.subject}}"},
        {"op":"if","cond":{"var":"vacancy_subject","ne":""},"then":[{"op":"use","template":"gmail_send","where":"client_browser",
          "params":{"account":"owner@example.com","to":"{{d.contact_email}}","subject":"{{d.subject}}","body":"{{d.reply}}","mode":"send"}}]}
      ]}
    ]}]}
}
```

## Step templates

### `use` — Step template (kind: common)

Готовая группа шагов, которую собрали и проверили разработчики платформы для трудного сайта (например, публикация поста или одобрение заявок в группе Facebook): выполняется как один шаг, вы указываете только параметры — адрес группы, текст. Шаблон работает на своих сайтах: они должны быть среди сайтов задания. Задание хранит выбранную версию шаблона: правки шаблона не меняют уже сохранённые задания. Чтобы применить новую версию, обновите шаг шаблона в задании. Шаблон с отправкой ставьте туда же, где обычную отправку: внутрь «Для каждого» после «ИИ оценивает» или в процедуру respond.

| field | type | meaning |
|---|---|---|
| `template` | tpl | Which template |
| `params` | tparams | Template parameters |

```json
{"op":"use","template":"facebook_group_approve_requests","params":{"group_url":"https://www.facebook.com/groups/gloap"}}
```

## Page and navigation

### `email_listing_renewal` — Renew a free listing from email (kind: web)

Processes new email received by the task's mail trigger. Checks one site from the owner's exact list and an HTTPS link on the catalog sender's domain, then checks the page and its single safe button. Skips paid, ambiguous, already confirmed, or redirected pages. Test runs do not click. In a live task, the action is marked as a submission and recorded in the log.

| field | type | meaning |
|---|---|---|
| `messages` | s | Save to variable — e.g. `events` |
| `owned_sites` | csv | Exact owner website domains |
| `into` | s | Save to variable — e.g. `email_renewals` |
| `submit` | b | Confirm free renewals |

```json
{"op":"email_listing_renewal","messages":"events","owned_sites":"site.example","into":"email_renewals","submit":true,"where":"client_browser"}
```

Connect a mailbox in Channels → Email, then select it in the task's mail trigger. Enter the owner's exact website list. Only new email events are processed; the trigger controls frequency. Paid listings, password login, and CAPTCHA are skipped.

### `goto` — Open page (kind: web)

Goes to an address. Only the task's sites; the address can be built from variables. How to open it: in the employee's browser (the default: with their sign-in and the site's scripts, like a person) or by a plain request without a browser, like curl — directly or through the platform's proxy. A plain request is faster and does not load the browser, but the site's scripts do not run: it suits pages where the list is visible in the source HTML.

| field | type | meaning |
|---|---|---|
| `url` | s | Address — e.g. `https://… or {{item.url}}` |
| `via` | choice | How to open — one of: `browser` (in the browser), `http` (by a plain request (like curl)), `proxy` (by a plain request through a proxy) |

```json
{"op":"goto","url":"https://site.example/search?q={{query|url}}&page={{page}}"}
```

A WhatsApp chat by number: https://web.whatsapp.com/send?phone={{phone}}

### `back` — Back (kind: web)

Returns to the previous page, like the browser's «Back» button.

```json
{"op":"back"}
```

### `reload` — Reload page (kind: web)

Reloads the current page — for example, if it froze or a fresh state is needed.

```json
{"op":"reload"}
```

### `check_auth` — Check that you’re signed in (kind: web)

Checks the «sign-in marker» from the scenario settings. If the sign-in has dropped, the run stops and you get a request to sign in on the employee's desktop. The employee never types passwords.

```json
{"op":"check_auth"}
```

### `page_state` — Detect page state (kind: web)

Writes into a variable: ok — the page is fine; unavailable — the site does not respond (5xx, 429, 403, network error); challenge — an «I'm not a robot» check, a captcha or Cloudflare; login — a sign-in form is visible. Then «If» decides what to do.

| field | type | meaning |
|---|---|---|
| `into` | s | Save to variable — e.g. `state` |
| `wait_for_challenge` | b | Ждать завершения проверки безопасности |

```json
{"op":"page_state","into":"state","wait_for_challenge":false}
```

### `stripe_setup` — Мастер подключения Stripe (kind: web)

Только для системного шаблона Stripe в браузере клиента. Создаёт restricted key с правами webhook и чтения каталога, передаёт его напрямую в хранилище компании и не возвращает секрет сценарию.

| field | type | meaning |
|---|---|---|
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (in the client's browser) |

```json
{"op":"stripe_setup","where":"client_browser"}
```

### `await_user` — Подождать действие человека (kind: web)

Останавливает шаг задания и показывает в боковой панели, что нужно сделать на странице. Можно дождаться подтверждения, ответа текстом или выбора. Доступно в браузере клиента.

| field | type | meaning |
|---|---|---|
| `message` | t | Что нужно сделать — e.g. `Нажмите «Зарегистрироваться» и введите код из SMS` |
| `highlight` | sel | Элемент для подсветки (необязательно) — e.g. `button[type=submit]` |
| `expect` | choice | Какой ответ ждать — one of: `done` (Done), `text` (Text), `choice` (Select) |
| `options` | csv | Варианты (для выбора) — e.g. `повторить, пропустить` |
| `timeout` | n | Сколько ждать, минут — e.g. `15` |
| `into` | s | Save to variable — e.g. `owner_answer` |
| `on_fail` | choice | Если человек не смог или время вышло — one of: `stop` (Остановить с причиной), `skip_item` (Пропустить элемент), `retry` (Повторить шаг) |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (in the client's browser) |
| `persona_id` | s | Persona |

```json
{"op":"await_user","where":"client_browser","message":"Завершите проверку по SMS на странице","highlight":"input[name=code]","expect":"done","timeout":15,"into":"owner_answer","on_fail":{"mode":"stop","reason":"Регистрация не завершена владельцем"}}
```

### `dismiss` — Закрыть объявленное окно (kind: web)

Исполняет только заранее объявленные interruption rules с action.type=close. Общие cookie / consent-кнопки и Escape не нажимаются.

```json
{"op":"dismiss"}
```

### `dismiss_overlays` — Закрыть объявленные окна (kind: web)

Явно вызывает проверенные interruptions в этой точке программы. Runtime автоматически проверяет их перед wait / wait_until и в обработчиках click / click_text после разрешений и проверки цели. Перед type, select, extract и другими шагами, которым мешает окно, добавьте этот шаг явно. Только уникальное закрытие; общие OK / Got it / consent и действия формы запрещены. Цель, документ и URL сверяются до и после.

```json
{"op":"dismiss_overlays"}
```

## Actions on the page

### `site_write` — Write to a connected site (kind: web)

Calls a selected risk=write ability from a connected site's catalog. The step runs only when the owner has saved it in an active task; it runs on the AI employee's server, never in dry runs or tests. args is a JSON object whose values may use task variables. The result or pending-confirmation state is stored in a variable.

| field | type | meaning |
|---|---|---|
| `site` | choice | Connected site — one of: |
| `ability` | choice | Write ability — one of: |
| `args` | t | JSON arguments (object; values may be templates) — e.g. `{}` |
| `into` | s | Save to variable — e.g. `result` |
| `optional` | b | Optional step |

```json
{"op":"site_write","site":"1","ability":"catalogued/update-item","args":"{\"id\":\"{{item.id}}\",\"title\":\"{{item.title}}\"}","into":"write_result"}
```

Only abilities marked risk=write and write=true are allowed. Destructive and sensitive abilities are refused. A retry in the same run sends the same request key so the site does not repeat the action. If the site asks for confirmation, the result is pending, not successful.

### `click` — Click an element (kind: web)

Наводит мышь по плавной траектории и нажимает. «Это отправка» — шаг выполнится, только если отправку разрешил ИИ по вашему порогу или вы одобрили черновик. Для отправки можно задать confirm.gone (и необязательные confirm.appear/error): шаг ждёт подтверждения до 60 секунд, иначе элемент не считается отправленным.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `submit` | b | This is a submission (only with permission) |
| `optional` | b | Optional step |

```json
{"op":"click","selector":"button.search"}
```

### `click_text` — Click an element with text (kind: web)

Находит среди элементов (селектор) тот, в тексте которого есть нужные слова, и нажимает на него мышью. Удобно для строк списка, кнопок и вкладок без стабильных классов. Для отправки можно задать confirm.gone (и необязательные confirm.appear/error): шаг ждёт подтверждения до 60 секунд.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Among which elements — e.g. `[role=row], button, li` |
| `text` | s | Text (or a /regular expression/) — e.g. `{{name}}` |
| `submit` | b | This is a submission (only with permission) |
| `optional` | b | Optional step |

```json
{"op":"click_text","selector":"[role=listitem]","text":"Непрочитанные"}
```

### `type` — Type text (kind: web)

Types like a person: at its own speed, line breaks with Shift+Enter (suits messengers). The field is cleared first.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `text` | t | Text — e.g. `can be {{d.reply}}, {{item.title}}` |

```json
{"op":"type","selector":"input[name=q]","text":"{{query}}"}
```

### `set_value` — Set a field value (kind: web)

Ставит значение сразу, без набора по буквам, и сообщает странице об изменении. Для числовых полей, дат и скрытых фильтров. paste — вставка через буфер обмена (Ctrl+V), как это делает человек: HTML сохраняет заголовки и жирный шрифт, весь видимый текст сверяется после вставки.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `value` | s | Value — e.g. `{{dwt_from}}` |
| `paste` | b | Вставить через буфер обмена (с форматированием) |

```json
{"op":"set_value","selector":"input[name=dwt_from]","value":"5000"}
```

### `clear` — Clear a field (kind: web)

Selects everything (Ctrl+A) and deletes it — works both in ordinary fields and in editable blocks (a message field in a messenger).

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |

```json
{"op":"clear","selector":"div[contenteditable=true]"}
```

### `select` — Choose from a list (kind: web)

Chooses a drop-down item by its value or by its text (an exact match first, then a partial one).

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `value` | s | Value or item text — e.g. `Master` |

```json
{"op":"select","selector":"select[name=rank]","value":"{{rank}}"}
```

### `check` — Tick a checkbox (kind: web)

Ticks or unticks a checkbox. If it is already in the right position, does nothing.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `checked` | b | Ticked |

```json
{"op":"check","selector":"#remember","checked":true}
```

### `press` — Press a key (kind: web)

Enter, Escape, Tab, arrows, End/Home, Backspace, Shift+Enter (a line break in a messenger), Ctrl+A (select all).

| field | type | meaning |
|---|---|---|
| `key` | key | Key |

```json
{"op":"press","key":"Enter"}
```

### `hover` — Hover the mouse (kind: web)

Moves the cursor over an element — opens menus and tooltips that appear on hover.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `optional` | b | Optional step |

```json
{"op":"hover","selector":".menu"}
```

### `mouse` — Move the mouse like a human (kind: web)

A few random smooth movements across the page. Together with pauses, it makes the behaviour look human.

| field | type | meaning |
|---|---|---|
| `times` | n | How many movements — e.g. `3` |

```json
{"op":"mouse","times":3}
```

### `scroll` — Scroll (kind: web)

Scrolls the page or a single block (a chat list, a message feed): down, up, to the very bottom or to the very top, with the mouse wheel.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Block (empty — the whole page) — e.g. `#pane-side` |
| `direction` | choice | Where — one of: `down` (down), `up` (up), `bottom` (to the very bottom), `top` (to the very top) |
| `times` | n | How many times — e.g. `2` |

```json
{"op":"scroll","selector":"[data-testid=conversation-panel-messages]","direction":"bottom"}
```

### `threads_reply_post` — Ответить на комментарий Threads (kind: web)

Переходит по ссылке на конкретный комментарий, печатает одобренный ответ и отправляет его только при явном submit=true. Доступен в серверном браузере либо через редактируемый recipe на Android 0.10.0+; неопределённый результат требует проверки владельцем.

| field | type | meaning |
|---|---|---|
| `comment_url` | s | Ссылка на комментарий — e.g. `{{item.comment_url}}` |
| `reply_text` | t | Одобренный текст ответа — e.g. `{{d.reply}}` |
| `submit` | b | Отправить (явное одобрение владельца) — e.g. `true` |
| `into` | s | Save to variable — e.g. `threads_reply` |

```json
{"op":"threads_reply_post","where":"server","submit":true,"comment_url":"{{item.comment_url}}","reply_text":"{{d.reply}}","into":"threads_reply"}
```

## Reading data

### `collection_algorithm` — Алгоритм сбора аудитории (kind: web)

Открывает только заданные публичные страницы и возвращает наблюдения с источником и временем. Взаимодействие с сайтом запрещено.

| field | type | meaning |
|---|---|---|
| `algorithm` | s | Algorithm — e.g. `google_maps_business` |
| `params_json` | t | Параметры JSON — e.g. `{}` |
| `into` | s | Result variable — e.g. `items` |

```json
{"op":"collection_algorithm","algorithm":"google_maps_business","params_json":"{\"niche\":\"кафе\",\"city\":\"София\",\"limit\":3}","into":"items"}
```

### `site_read` — Read a list from a connected site (kind: web)

Calls a selected read-only ability from a connected site's catalog. Choose the site and its read ability; args is a JSON object whose values may use task variables. It runs only on the AI employee's server. It returns a bounded list of untrusted data; each item gets a stable key from its id, and any title or url is kept.

| field | type | meaning |
|---|---|---|
| `site` | choice | Connected site — one of: |
| `ability` | choice | Read ability — one of: |
| `args` | t | JSON arguments (object; values may be templates) — e.g. `{}` |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"site_read","site":"1","ability":"catalogued/read-list","args":"{}","into":"items"}
```

Only abilities marked risk=read and write=false in the selected site's catalog are available. The signing secret stays in core and is never sent to the executor. A connection failure or site refusal stops the run and alerts the owner.

### `web_mentions` — Check web mentions (kind: web)

Searches for public phone, email, or domain mentions through core search, Bing, and available DDG engines. Domain checks use four query forms and result pages; the company's own site is excluded. A page counts when it contains the domain or company name, or links to the domain. An unavailable page stays in the search-found total and does not increase the confirmed count. Results include search_count, verified_count, and count_basis=search_found; domain checks search up to 40 unique sites by default, configurable up to 50. Runs only on a server node with the collector component.

| field | type | meaning |
|---|---|---|
| `query_type` | choice | What to search for — e.g. `phone` — one of: `phone` (Phone), `email` (Email), `domain` (Domain) |
| `value` | s | Value or variable — e.g. `{{phone}}` |
| `into` | s | Save to variable — e.g. `mentions` |
| `max_results` | n | Maximum results (1–50) — e.g. `40` |
| `verify_pages` | b | Verify found pages |
| `request_id` | s | Request ID to prevent repeated searches — e.g. `{{request_id}}` |

```json
{"op":"web_mentions","query_type":"phone","value":"{{phone}}","into":"phone_mentions","max_results":5,"verify_pages":true,"request_id":"{{request_id}}"}
```

The collector Python component must be installed on the server node. Query and page counts, time, and response size are bounded; internal addresses are never opened. A repeated request_id does not start another search for 24 hours.

### `web_search` — Найти и прочитать страницы в интернете (kind: web)

Ищет по запросу и безопасно открывает найденные публичные страницы. Возвращает заголовок и текст, прочитанный со страницы; поисковые сниппеты не используются как факты. Выполняется только на серверном узле с компонентом collector.

| field | type | meaning |
|---|---|---|
| `query` | t | Search query — e.g. `Что нужно уточнить по теме` |
| `into` | s | Save to variable — e.g. `research` |
| `max_results` | n | Страниц прочитать (1–3) — e.g. `2` |

```json
{"op":"web_search","query":"{{research_query}}","into":"research","max_results":2}
```

Использует установленный в collector поиск DDGS и SSRF-защищённую загрузку public_fetch. Внутренние адреса не открываются; число страниц, время и объём текста ограничены.

### `auth_check` — Проверить доступ к сайту (без входа) (kind: web)

Read-only проверка: ok, login_required, site_unavailable или uncertain. Пароли не вводятся, CAPTCHA и Turnstile не решаются. uncertain/site_unavailable требуют повтора или ручной проверки.

| field | type | meaning |
|---|---|---|
| `login_selector` | sel | Признак формы входа — e.g. `input[type=password]` |
| `auth_selector` | sel | Признак вошедшего пользователя |
| `into` | s | Save to variable — e.g. `auth_state` |
| `required` | b | Остановить сценарий при неуспешной проверке |

```json
{"op":"auth_check","login_selector":"input[type=password]","auth_selector":".account-menu","into":"auth_state"}
```

### `site_lookup` — Найти значение в списке сайта (kind: web)

Вводит варианты названия в поле и ищет точное совпадение в подсказках/autocomplete. Возвращает выбранное значение и ID. Используйте только для справочников сайта; отправка формы запрещена. При отсутствии селектора выдаёт явную ошибку «selector not found».

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `options_selector` | sel | Селектор списка подсказок — e.g. `.autocomplete-option` |
| `variants` | t | Варианты названий, JSON-массив или текст — e.g. `["Chief Engineer","Chief Eng."]` |
| `value_attr` | attr | Атрибут ID подсказки — e.g. `data-id` |
| `select_option` | b | Выбрать найденную подсказку |
| `into` | s | Save to variable — e.g. `lookup` |

```json
{"op":"site_lookup","selector":"input[name=rank]","options_selector":".suggestion","variants":"[\"Chief Engineer\",\"Chief Eng.\"]","value_attr":"data-id","select_option":true,"into":"rank"}
```

### `crewell_search` — Собрать анкеты Crewell для Gloap (kind: web)

Один проход по списку, строковые фильтры, отдельная вкладка карточки, проверка полной видимости, callback Gloap для кандидатов и пропусков, итоговый статус. Селекторы остаются параметрами с CSS fallback и не считаются проверенными.

| field | type | meaning |
|---|---|---|
| `search_url` | s | Страница поиска — e.g. `https://crewell.net/en/seafarers/` |
| `row_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `card_link_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `next_url_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `name_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `rank_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `rank_options_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `rank_variants` | t | Варианты rank JSON — e.g. `[]` |
| `type_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `citizenship_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `row_contract_date_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `full_profile_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `hidden_contact_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `stars_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `position_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `available_from_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `last_contract_date_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `attachment_selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `gloap_import_page_url` | s | Gloap page import endpoint |
| `gloap_import_file_url` | s | Gloap file import endpoint |
| `gloap_run_webhook_url` | s | Gloap run-finished webhook (optional) |
| `vacancy_id` | s | Gloap vacancy id |
| `task_ref` | s | Gloap task reference |
| `task_criteria` | t | Критерии |
| `search_plan` | t | План поиска JSON — e.g. `[]` |
| `resume_limit` | n | Лимит просмотренных, максимум 80 — e.g. `80` |
| `known_profiles` | t | Известные анкеты JSON — e.g. `[]` |
| `excluded_urls` | t | Исключённые URL JSON — e.g. `[]` |
| `last_contract_cutoff_date` | s | Дата отсечения контракта |
| `continuation_point` | t | Continuation JSON — e.g. `{}` |
| `into` | s | Save to variable — e.g. `crewell_result` |

```json
{"op":"crewell_search","search_url":"https://crewell.net/en/seafarers/","row_selector":"div.seaman-item","card_link_selector":"h3 a","next_url_selector":"a.page-link","rank_selector":"input[name=rank]","rank_options_selector":".autocomplete-option, [role=option]","full_profile_selector":"a[href*=\"seafarer\"]","rank_variants":"[\"Captain\"]","vacancy_id":"{{vacancy_id}}","task_ref":"{{task_ref}}","gloap_import_page_url":"{{gloap_import_page_url}}","gloap_import_file_url":"{{gloap_import_file_url}}","resume_limit":80}
```

### `page_html` — Capture page source (kind: web)

Stores the current page URL and title, safe outerHTML, and absolute links [{href,text}] in a variable. Password, hidden, and file inputs and their contents are removed. Scripts are excluded by default; keep_scripts includes them. max_kb caps the HTML size (1500 KB by default); truncated indicates clipping. Pass the result to an api step, for example POST {url, html, links}.

| field | type | meaning |
|---|---|---|
| `into` | s | Save to variable — e.g. `page` |
| `keep_scripts` | b | Keep scripts — e.g. `false` |
| `max_kb` | n | Maximum HTML size, KB — e.g. `1500` |

```json
{"op":"page_html","into":"page","keep_scripts":false,"max_kb":1500}
```

### `wait` — Wait for an element (kind: web)

Waits until the element appears on the page.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `timeout` | n | Wait, seconds — e.g. `15` |
| `optional` | b | Optional step |

```json
{"op":"wait","selector":".results","timeout":20}
```

### `wait_until` — Wait for a condition (kind: web)

Checks the condition every half second until the timeout: an element appeared or disappeared, the page has a text, the address contains a word, a list stopped changing. If it does not happen — an error (it can be caught with «Try»).

| field | type | meaning |
|---|---|---|
| `cond` | cond | Condition |
| `timeout` | n | Wait, seconds — e.g. `20` |

```json
{"op":"wait_until","cond":{"selector":"footer [contenteditable]","state":"visible"},"timeout":30}
```

### `get` — Get a value or attribute (kind: web)

Reads one element: its text, link, image, field value, HTML or any attribute. The whole page: selector html, what to take — HTML. Passwords and hidden fields are never read.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Селектор CSS/XPath или semantic-привязка к подписи, placeholder, aria-label, кнопке или роли — e.g. `.card a или {"by":"label","any":["Цена","Price"]}` |
| `attr` | attr | What to take |
| `into` | s | Save to variable — e.g. `value` |
| `optional` | b | Optional step |

```json
{"op":"get","selector":"//h1","attr":"text","into":"title"}
```

### `publication_match` — Подтвердить публикацию по тексту и ссылке (kind: web)

expected задаётся переменной; параметры шаблона доступны как tpl.<имя> и в тексте {{tpl.<имя>}}. По умолчанию сравнивает начало ожидаемого текста после удаления ссылок, t.co, хэштегов и нормализации пробелов. В режиме exact_or_url требует точный текст либо совпавшую ссылку; require_text_match запрещает подтверждение только по ссылке. Можно пропускать закреплённые посты. После submit несовпадение оставляет публикацию неподтверждённой.

| field | type | meaning |
|---|---|---|
| `posts` | s | Список публикаций — e.g. `newest_posts` |
| `expected` | s | Переменная с ожидаемым текстом — e.g. `tpl.post_text` |
| `url_field` | s | Поле permalink — e.g. `url` |
| `text_field` | s | Поле текста — e.g. `text` |
| `mode` | s | Режим сравнения — e.g. `exact_or_url` |
| `require_text_match` | b | Требовать совпадения текста независимо от совпадения ссылки |
| `pinned_field` | s | Поле признака закреплённого поста — e.g. `pinned` |
| `link_field` | s | Поле ссылки в посте — e.g. `vacancy_url` |
| `created_at_field` | s | Поле времени публикации — e.g. `created_at` |

```json
{"op":"publication_match","posts":"newest_posts","expected":"tpl.post_text"}
```

### `publication_fail` — Остановить неподтверждённую публикацию (kind: web)

До submit завершает элемент как неотправленный; после submit — как uncertain, чтобы не повторять отправку без проверки. Исключение: если видимое уведомление совпадает с распознанным сообщением об отклонении дубликата, результат — неотправленный.

| field | type | meaning |
|---|---|---|
| `reason` | s | Reason — e.g. `пост не появился в профиле` |

```json
{"op":"publication_fail","reason":"пост не появился в профиле"}
```

### `publication_readback` — Получить ссылку на опубликованный пост (kind: web)

После подтверждённой отправки открывает профиль или группу (Facebook-группа — по новизне), находит этот пост по началу текста и времени отправки и сохраняет его ссылку как результат публикации. Только чтение; если пост ещё не виден (на одобрении, ролик обрабатывается), исход публикации не меняется — ссылку найдёт проверка публикаций.

| field | type | meaning |
|---|---|---|
| `platform` | choice | Platform — e.g. `facebook` — one of: `facebook` (Facebook), `instagram` (Instagram) |
| `profile_url` | s | Профиль или группа — e.g. `https://www.facebook.com/groups/gloap` |
| `expected` | s | Текст поста ({{…}}; HTML станет текстом) — e.g. `{{tpl.html}}` |
| `attempts` | n | Attempts — e.g. `2` |
| `wait_seconds` | n | Пауза между попытками, секунд — e.g. `15` |

```json
{"op":"publication_readback","platform":"facebook","profile_url":"{{tpl.group_url}}","expected":"{{tpl.html}}"}
```

### `publication_diagnostics` — Сохранить подтверждение отказа публикации (kind: web)

Сразу после отправки читает видимые ошибки страницы и состояние composer, сохраняет снимок и пишет ограниченное подтверждение в журнал запуска.

| field | type | meaning |
|---|---|---|
| `platform` | s | Platform — e.g. `x` |
| `composer_selector` | sel | Поле публикации — e.g. `[role="dialog"] [contenteditable="true"]` |
| `into` | s | Save to variable — e.g. `publish_evidence` |
| `confirm_from_toast` | b | Считать подтверждением ссылку из уведомления «Пост отправлен» |

```json
{"op":"publication_diagnostics","platform":"x","composer_selector":"[data-testid=\"tweetTextarea_0\"]","into":"publish_evidence"}
```

### `extract` — Read fields from the page (kind: web)

Reads several page fields at once into one object variable. If every field is empty the layout has changed: the run goes to the AI for repair (inside «For each» — when more than half of the pages are empty). «Optional step» — for pages that may lack these fields. On a field: «canon» — the value becomes its canonical address (strips a search engine's redirect wrapper, reduces t.me/s/… and t.me/<name> to https://t.me/<name>) — for a one-off collection and «Remove duplicates» by this field; «number» — the field's text («12,345 members», «1.2K») becomes a number — the metric for sorting and filtering.

| field | type | meaning |
|---|---|---|
| `page_fields` | fields | Page fields |
| `into` | s | Save to variable — e.g. `detail` |
| `optional` | b | Optional step |

```json
{"op":"extract","fields":{"title":{"selector":"h1","attr":"text"},"price":{"selector":".price","attr":"text"}},"into":"detail"}
```

### `extract_list` — Collect a list of cards (kind: web)

Находит все карточки (результаты поиска, сообщения чата, строки таблицы) и из каждой берёт поля. Ключ — поле, по которому «только новые» узнаёт уже виденные. «Очистить HTML» у поля убирает теги и HTML-сущности; «Исключения» отбрасывают карточки, в полях которых встречается указанный текст (без учёта регистра). «Ошибка, если карточек меньше» — для страниц, где карточки есть всегда (лента, каталог, результаты поиска): если найдено меньше, вёрстка сайта изменилась, и ИИ сам чинит сценарий; клиенту приходит уведомление, только если починить не удалось. Пусто — не проверять (страницы, где пустой список — нормально: новые сообщения, результаты по редкому запросу). «Читать полную карточку» открывает страницу каждой новой карточки на том же сайте, последовательно и с паузой, и записывает описание в item.text; при ошибке item.enrich_error объясняет, почему описание отсутствует. Лимит шага ограничивает число страниц за запуск. «Селектор описания» заменяет body, если в нём нужно выбрать только область описания. У поля: «canon» — значение становится каноническим адресом (снимает обёртку поисковика, t.me/s/… и t.me/<имя> сводит к https://t.me/<имя>) — ставьте на поле-ссылку перед «Убрать дубликаты»; «number» — текст поля становится числом (метрика: численность, посещаемость) — для сортировки и отбора разового сбора.

| field | type | meaning |
|---|---|---|
| `item` | sel | Card selector — e.g. `.project-card` |
| `fields` | fields | Card fields |
| `key_field` | s | Item key (for «new only») — e.g. `url` |
| `limit` | n | At most — e.g. `20` |
| `min_items` | n | Error if fewer cards than — e.g. `do not check` |
| `exclude` | t | Exclusions: one per line — a card with such text in a field does not get into the list — e.g. `archive
closed` |
| `enrich_full_card` | b | Читать полную карточку |
| `card_selector` | sel | Селектор описания (пусто — вся страница) — e.g. `article, main` |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"extract_list","item":".message-in, .message-out","fields":{"text":{"selector":".copyable-text","attr":"text"},"dir":{"selector":":self","attr":"class"}},"key":"text","into":"messages"}
```

### `video_ideas_validate` — Проверить результаты видеопоиска (kind: web)

Завершает чтение Instagram с видимой ошибкой, если несколько источников не дали валидных роликов или все вернули один и тот же ролик.

| field | type | meaning |
|---|---|---|
| `minimum_sources` | n | Минимум источников — e.g. `2` |

```json
{"op":"video_ideas_validate","minimum_sources":2}
```

### `feed` — Read an RSS feed (kind: web)

Reads the site's RSS/Atom feed with the employee's browser: title, link, description, date. More reliable than parsing the page if a feed exists. «Error if fewer entries» is for a feed that always has entries: if fewer arrive, the AI will check and fix the address.

| field | type | meaning |
|---|---|---|
| `url` | s | Feed address — e.g. `https://site.example/rss` |
| `limit` | n | At most — e.g. `50` |
| `min_items` | n | Error if fewer entries than — e.g. `do not check` |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"feed","url":"https://freelancehunt.com/en/projects.rss","into":"items"}
```

### `fetch` — Request to the site (kind: web)

Loads an address of the task's site from inside the page, with its sign-in (cookies): JSON becomes an object, anything else — text. For filter lists and the site's service data.

| field | type | meaning |
|---|---|---|
| `url` | s | Address — e.g. `/ajax/form-data/?type=rank` |
| `into` | s | Save to variable — e.g. `data` |

```json
{"op":"fetch","url":"/api/options?type=vessel","into":"options"}
```

### `api` — API request (kind: web)

Calls the API of the task's site directly, with no browser and no page: address, method, parameters, headers and a JSON body. A JSON answer becomes an object in the variable, anything else stays text; “List from JSON” takes the items out of it. Do not write an API key into the step: add it to the task's “Access keys” and use it as {{secret.NAME}} in a header, a parameter, the address or the body. The AI sees only the key's name, and logs and reports show *** instead of the value. If the API answers 401 or 403, the task stops and asks you to check the key. A dry run and a check send only GET and HEAD: POST, PUT, PATCH and DELETE may change data and are skipped, unless the step is marked “Safe request” (for example a POST search that changes nothing). The browser's cookies are not sent unless “With browser cookies” is on. A redirect to another site is not followed; answers up to 5 MB. Pages: “Repeat” + “Remember value” (page number, offset or a cursor from the answer).

| field | type | meaning |
|---|---|---|
| `url` | s | Address — e.g. `https://site.example/api/jobs` |
| `method` | choice | Method — one of: `GET` (GET), `POST` (POST), `PUT` (PUT), `PATCH` (PATCH), `DELETE` (DELETE) |
| `query` | map | Query parameters (name → value) — e.g. `page = {{page}}` |
| `headers` | map | Headers (name → value) — e.g. `Authorization = Bearer {{secret.API_TOKEN}}` |
| `body` | t | Request body (JSON; for POST, PUT, PATCH, DELETE) — e.g. `{"query": "{{params.query}}", "page": {{page}}}` |
| `timeout` | n | Wait for the answer, seconds (up to 60) — e.g. `30` |
| `safe` | b | Safe request: changes nothing, allowed in a dry run |
| `submit` | b | This is a submission (only with permission) |
| `with_cookies` | b | With browser cookies (the site login) |
| `optional` | b | Optional step |
| `into` | s | Save to variable — e.g. `data` |

```json
{"op":"api","method":"GET","url":"https://remoteok.com/api","into":"data"}
```

Для зарегистрированного сервиса бери base_url, auth и операции с полями из context.task_api_connectors (SetupAssistant/MCP); владелец сохраняет его ключ в «Настройки → Интеграции → Подключённые API», а шаг использует только {{secret.ИМЯ_КЛЮЧА}}. API-хост откроется шагу только при совпадении с сервисом в реестре и ссылке на его ключе. Для произвольного API: Authorization = Bearer {{secret.API_TOKEN}} из «Ключей доступа» задания.

### `currency_rates` — Официальные курсы валют НБУ (kind: web)

Читает текущие официальные курсы валют с фиксированного публичного API Национального банка Украины. Адрес назначения задан платформой и не может быть заменён шагом. Возвращает массив записей с кодом валюты cc и курсом rate в UAH.

| field | type | meaning |
|---|---|---|
| `into` | s | Save to variable — e.g. `currency_rates` |

```json
{"op":"currency_rates","into":"currency_rates"}
```

### `freelancehunt_bid_pricing` — Медианная ставка Freelancehunt (kind: web)

Читает видимые предложения на странице Freelancehunt, переводит цены в валюту формы по курсам НБУ, выбирает медиану (или среднюю) цены и медиану срока и сохраняет размер выборки в данные элемента. Если предложений не видно, использует бюджет или резерв и учитывает минимум проекта.

| field | type | meaning |
|---|---|---|
| `currency` | s | Валюта формы — e.g. `{{fh_target_currency}}` |
| `budget` | s | Бюджет проекта — e.g. `{{fh_budget}}` |
| `fallback` | s | Резервная цена — e.g. `{{tpl.price}}` |
| `minimum` | s | Минимальная цена проекта |
| `rule` | choice | Правило цены — e.g. `median` — one of: `median` (Медиана (по умолчанию)), `budget` (Бюджет проекта) |
| `statistic` | choice | Цена по видимым ставкам — one of: `` (Медиана), `average` (Средняя (предел — большее из бюджета и медианы; учитывается минимум формы)) |
| `price_into` | s | Save to variable — e.g. `fh_price` |
| `days_into` | s | Save to variable — e.g. `fh_days` |
| `into` | s | Save to variable — e.g. `fh_bid_pricing` |

```json
{"op":"freelancehunt_bid_pricing","currency":"{{fh_target_currency}}","budget":"{{fh_budget}}","fallback":"{{tpl.price}}","rule":"median","into":"fh_bid_pricing"}
```

### `tgstat` — TGStat API (kind: web)

Ищет каналы или чаты через Stat API, читает их статистику либо ищет публикации через отдельный Search API. Ключ берётся из «Настройки → TGStat API»: свой либо ключ платформы, если администратор задал месячный лимит. Бесплатный Stat API читает статистику только собственных подтверждённых каналов; поиск каналов требует Stat S+. Для поиска каналов через API укажите страну; без страны используйте открытый мировой каталог в сборе аудиторий. Один запрос ключом платформы на вид API за запуск.

| field | type | meaning |
|---|---|---|
| `action` | choice | What to do — one of: `channels_search` (Поиск каналов и чатов), `channel_stat` (Статистика канала/чата), `posts_search` (Поиск публикаций) |
| `source` | choice | Чей ключ — one of: `auto` (Свой, затем платформы), `own` (Только свой), `service` (Платформы (если есть квота)) |
| `query` | s | Search phrase — e.g. `{{params.query}}` |
| `channel` | s | Канал/чат для статистики — e.g. `{{item.telegram}}` |
| `country` | s | Код страны (обязателен для поиска каналов) — e.g. `ua` |
| `peer_type` | choice | Type — one of: `all` (каналы и чаты), `channel` (каналы), `chat` (чаты) |
| `limit` | n | At most — e.g. `20` |
| `into` | s | Save to variable — e.g. `tgstat` |

```json
{"op":"tgstat","action":"channels_search","source":"auto","query":"{{params.query}}","country":"ua","peer_type":"all","limit":20,"into":"tgstat"}
```

В ответе — объект TGStat. Для каналов: «Список из JSON» с from=tgstat, path=response.items, key=username.

### `telemetr` — Telemetr API (kind: web)

Официальный API Telemetr: поиск каналов или групп по названию и описанию, расширенный каталог (при наличии доступа) или статистика по internal_id. Ключ задаётся в «Настройки → Telemetr API». Страна необязательна: без неё поиск идёт по всему миру. API возвращает внутренние ID; ссылку t.me берите отдельным запросом информации о канале. Бесплатный ключ ограничен подтверждёнными каналами, каталог требует Advanced/Team либо отдельное разрешение.

| field | type | meaning |
|---|---|---|
| `action` | choice | What to do — one of: `channels_search` (Поиск каналов и групп), `catalog_search` (Расширенный каталог), `channel_info` (Карточка и ссылка t.me), `channel_stat` (Статистика канала/группы) |
| `source` | choice | Чей ключ — one of: `auto` (Свой, затем платформы), `own` (Только свой), `service` (Платформы (если есть квота)) |
| `query` | s | Search phrase — e.g. `{{params.query}}` |
| `channel` | s | Внутренний ID для карточки или статистики — e.g. `{{item.internal_id}}` |
| `country` | s | Страна (ID из справочника, пусто — весь мир) — e.g. `ukraine` |
| `peer_type` | choice | Type — one of: `channel` (каналы), `group` (groups) |
| `limit` | n | At most — e.g. `20` |
| `into` | s | Save to variable — e.g. `telemetr` |

```json
{"op":"telemetr","action":"channels_search","source":"own","query":"{{params.query}}","peer_type":"channel","limit":20,"into":"telemetr"}
```

В поиске ответ — массив с internal_id, title, members_count и peer. «Список из JSON»: from=telemetr, key=internal_id. Затем по internal_id используйте «Карточка и ссылка t.me». В каталоге массив находится в items.

### `apify` — Apify: community search (kind: web)

Runs one of two paid Actors using your token from Settings → Apify API: Facebook groups or Instagram profiles. Returns an array of cards. Apify bills separately from your AI Worker plan. Up to 50 results and $0.50 per Actor run; each Actor runs at most once per task execution. Preview skips this paid step.

| field | type | meaning |
|---|---|---|
| `actor` | choice | Source — one of: `facebook_groups` (Facebook groups), `instagram_profiles` (Instagram profiles) |
| `query` | s | Search phrase — e.g. `{{params.query}}` |
| `limit` | n | Maximum results (1–50) — e.g. `20` |
| `into` | s | Save to variable — e.g. `apify` |

```json
{"op":"apify","actor":"facebook_groups","query":"{{params.query}}","limit":20,"into":"apify"}
```

Add the key once in Settings → Apify API. JSON list: from=apify, key=url. Apify may charge again on repeated runs.

### `json_list` — List from JSON (kind: web)

Takes the items out of an API answer (or another variable holding JSON). “From” is the variable, “Path to the list” is where the array lies inside it (for example data.jobs; empty means the variable itself). Fields are paths inside an item, dotted, [0] is an array element: company, salary.min, tags[0]. The key is the field “only new” uses to recognise items already seen; items without a key and items that are not objects (such as a service first record) are skipped. “Clean HTML”, “Exclusions”, “Error if fewer items than”, «canon» and «number» on a field work as in “Collect a list of cards”: fewer items means the answer's format changed, and the AI repairs the scenario itself.

| field | type | meaning |
|---|---|---|
| `from` | s | From (variable) — e.g. `data` |
| `path` | s | Path to the list inside (optional) — e.g. `data.jobs` |
| `json_fields` | jfields | Item fields |
| `key_field` | s | Item key (for «new only») — e.g. `id` |
| `limit` | n | At most — e.g. `100` |
| `min_items` | n | Error if fewer items than — e.g. `do not check` |
| `exclude` | t | Exclusions, one per line: an item with such text in any of its fields is left out of the list — e.g. `archive
closed` |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"json_list","from":"data","key":"id","fields":{"position":"position","company":"company","url":"url","tags":"tags","description":"description","date":"date"},"into":"items"}
```

### `storage_get` — Read from site storage (kind: web)

Reads a value from the open site's localStorage (for example, the number signed in to WhatsApp).

| field | type | meaning |
|---|---|---|
| `key` | s | Key — e.g. `last-wid-md` |
| `into` | s | Save to variable — e.g. `value` |

```json
{"op":"storage_get","key":"last-wid-md","into":"me"}
```

### `youtube_transcript` — Получить текст видео YouTube (kind: web)

Read-only. Берёт субтитры через Video Download API, Supadata и youtube-transcript.io. Если в событии передан закрытый source_video_file_id, при отсутствии субтитров распознаёт уже сохранённый файл через faster-whisper; на узле YouTube не скачивается. Без готового файла ядро использует Video Download API для аудио. Секреты хранятся в «Ключи и доступы» аккаунта или в «Ключи API платформы». key_source=auto сначала использует личный ключ и затем платформенный; платформенные вызовы учитывают лимиты и стоимость Video Download API или выбранного провайдера, личный ключ не расходует токены аккаунта. Итог в переменной: text, language, source, duration_seconds, segments_count, processing_seconds, attempts и platform_remaining. Для Whisper ограничение длительности по умолчанию 20 минут; временный файл удаляется после распознавания. Шаг не отправляет данные и не требует подтверждения.

| field | type | meaning |
|---|---|---|
| `url` | s | Ссылка на видео YouTube, Shorts или youtu.be — e.g. `{{item.url}}` |
| `languages` | csv | Предпочтительные языки (auto — определить) — e.g. `en,ru` |
| `key_source` | choice | Источник API-ключей — e.g. `auto` — one of: `auto` (Личный, затем платформенный (2 500 токенов за видео)), `own` (Только личный), `platform` (Только платформенный (2 500 токенов за видео)) |
| `into` | s | Save to variable — e.g. `transcript` |
| `required` | b | Остановить задание, если текст получить не удалось |

```json
{"op":"youtube_transcript","where":"server","url":"{{item.url}}","languages":"en,ru","key_source":"auto","into":"transcript"}
```

### `transcribe` — Transcribe audio (kind: common)

Загружает аудиофайл по URL (или использует ранее сохранённый URL шага download); для MP3 из «Файлов» можно указать mcp-file:<file_id>. Передаёт заголовки доступа через защищённые ключи задания, нормализует и при необходимости делит запись через ffmpeg, затем распознаёт её настроенной STT-моделью. Язык auto определяется автоматически. Результат — текст в указанной переменной; необязательно сохранить сегменты с временными метками. По умолчанию максимум 60 минут за файл, действуют ограничения тарифа, размера файла и месячного лимита ИИ.

| field | type | meaning |
|---|---|---|
| `source` | s | URL аудио, файл download или MP3 из «Файлов» в виде mcp-file:<file_id> — e.g. `{{item.url}}` |
| `headers` | map | Request headers (secrets only via {{secret.NAME}}) — e.g. `Authorization = Bearer {{secret.API_TOKEN}}` |
| `language` | s | Language (auto detects it) — e.g. `auto` |
| `into` | s | Save to variable — e.g. `transcript` |
| `segments_into` | s | Save to variable |
| `max_minutes` | n | Maximum minutes (60 by default, capped by plan) — e.g. `60` |
| `required` | b | Stop the task if transcription fails |

```json
{"op":"transcribe","where":"server","source":"{{item.recording_url}}","headers":[],"language":"auto","into":"transcript","segments_into":"segments","max_minutes":60}
```

### `threads_comments_read` — Прочитать комментарии к своим постам Threads (kind: web)

Читает ответы и упоминания Threads в серверном браузере либо редактируемым Android recipe (0.10.0+). Телефон открывает нижнюю вкладку «Действия», переключает категории и собирает доступные строки до курсора; только чтение.

| field | type | meaning |
|---|---|---|
| `profile_url` | s | Ссылка на профиль Threads — e.g. `https://www.threads.com/@my_company` |
| `device_id` | n | ID Android-телефона (для where=phone) — e.g. `1` |
| `max_items` | n | Сколько строк (1–30) — e.g. `30` |
| `recipe` | recipe | Сценарий телефона |
| `into` | s | Save to variable — e.g. `comments` |

```json
{"op":"threads_comments_read","where":"server","profile_url":"https://www.threads.com/@my_company","into":"comments"}
```

### `dialog_unread_check` — Check the new-message badge (kind: web)

Checks the supplied CSS/XPath selector in the owner's browser. If an unread-message badge is found, queues the inbox synchronization task through an internal event with a five-minute duplicate guard.

| field | type | meaning |
|---|---|---|
| `selector` | s | Unread badge selector — e.g. `[aria-label*="unread"], [aria-label*="непрочитан"], [data-unread="true"]` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (owner's browser) |

```json
{"op":"dialog_unread_check","selector":"[aria-label*=\"unread\"], [aria-label*=\"непрочитан\"], [data-unread=\"true\"]","where":"client_browser"}
```

Read-only. The selector must point to the unread badge itself, not the link to the messages section.

## Files and tabs

### `open_tab` — Open in a new tab (kind: web)

Opens the address in a new tab and switches to it; the main tab with the list stays where it is.

| field | type | meaning |
|---|---|---|
| `url` | s | Address — e.g. `{{item.url}}` |

```json
{"op":"open_tab","url":"{{item.url}}"}
```

### `close_tab` — Close tab (kind: web)

Closes the current tab and returns to the previous one.

```json
{"op":"close_tab"}
```

### `download` — Download a file (kind: web)

Downloads a file (by clicking a button or by address) of up to 15 MB and stores it with the task; the variable holds a link to it. The file goes into the found items and the e-mails.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Download button or link — e.g. `a.download` |
| `url` | s | or the file address — e.g. `{{item.cv}}` |
| `into_base64` | b | Вернуть PDF/DOC/DOCX base64 (макс. 10 МБ) |
| `into` | s | Save to variable — e.g. `file` |

```json
{"op":"download","selector":"a.cv-pdf","into":"cv"}
```

### `upload` — Выбрать файл в поле загрузки (kind: web)

Выбирает защищённый файл по file_id в точном input[type=file] и сверяет имя, размер, MIME и SHA-256 там, где браузер его читает. Форма не отправляется этим шагом; отправка — отдельное действие после подтверждения владельца. Старый URL файла задания/сайта сначала проходит импорт, MIME/ADR-084/антивирусные проверки и приватное хранение.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Точное поле input[type=file] — e.g. `input[type=file]` |
| `file_id` | s | Защищённый file_id владельца — e.g. `{{resume_file_id}}` |
| `url` | s | Адрес файла задания или сайта (legacy) — e.g. `{{file}}` |

```json
{"op":"upload","selector":"input[type=file]","file_id":"{{resume_file_id}}"}
```

### `screenshot` — Screenshot (kind: web)

Captures the page or a single element and stores it with the task; the variable holds the link. For a report or a QR code.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Element (empty — the visible part of the page) — e.g. `canvas` |
| `into` | s | Save to variable — e.g. `shot` |

```json
{"op":"screenshot","selector":"canvas","into":"qr"}
```

### `coremind_fetch` — Fetch CoreMind generations (kind: web)

Показывает и скачивает только генерации CoreMind с отдельной локально подтверждённой связью с этой компанией. История общего аккаунта и совпадение промпта не подтверждают владельца. Повторный запуск не дублирует файлы по глобальному ID генерации. Этот шаг только читает готовые результаты и не запускает генерацию.

| field | type | meaning |
|---|---|---|
| `model` | s | CoreMind model — e.g. `veo3.1-lite` |
| `after` | s | After time (ISO 8601, optional) |
| `type` | choice | Type — e.g. `video` — one of: `video` (Videos), `image` (Image), `audio` (Audio) |
| `prompt` | t | Prompt text (optional) |
| `limit` | n | Maximum generations per run (1–10) — e.g. `5` |
| `into` | s | Save to variable — e.g. `coremind_generations` |

```json
{"op":"coremind_fetch","model":"veo3.1-lite","after":"2026-01-01T00:00:00Z","type":"video","prompt":"{{item.prompt}}","limit":10,"into":"coremind_generations","where":"server"}
```

Запрашивает только GET /v1/generations и GET /v1/generations/{id}/outputs/{kind}/{index}. Этот шаг только читает готовые результаты и не создаёт генерации.

## Telegram

### `tg_join` — Join a group (kind: telegram)

Вступает только в публичную группу или канал без заявки, капчи и обхода проверок. Приватные ссылки и источники с одобрением передаёт человеку на ручное решение.

| field | type | meaning |
|---|---|---|
| `chat` | s | Group or channel — e.g. `@channel or {{chat}}` |

```json
{"op":"tg_join","chat":"@keto_recipes"}
```

### `tg_fetch` — Read messages (kind: telegram)

Публикации Telegram: в режиме auto открытый канал сначала читается через публичную страницу t.me/s без Telegram-аккаунта; для группы, закрытого или недоступного превью используется аккаунт. Можно явно выбрать public, account или auto. «Только исходящие» читает лишь сообщения, помеченные Telegram как отправленные этим аккаунтом; работает только через account. Альбом — одна строка с подписью, количеством медиафайлов и ссылкой на первое сообщение; публикации без текста пропускаются, если не включено «Сообщения без текста» (только через аккаунт). «За последние дней» — свежие (до 500).

| field | type | meaning |
|---|---|---|
| `chat` | s | Group or channel — e.g. `{{chat}}` |
| `since_days` | n | For the last days — e.g. `7` |
| `limit` | n | At most — e.g. `50` |
| `via` | choice | Message source — e.g. `auto` — one of: `auto` (Automatically (public preview when available)), `public` (Public preview only), `account` (Telegram account only) |
| `outgoing_only` | b | Только исходящие сообщения аккаунта |
| `include_textless` | b | Сообщения без текста (фото, голосовые, файлы) — только через аккаунт |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"tg_fetch","chat":"{{chat}}","since_days":7,"via":"auto","into":"items"}
```

### `tg_search` — Search in a group (kind: telegram)

Searches messages by words inside a group.

| field | type | meaning |
|---|---|---|
| `chat` | s | Group or channel — e.g. `@chat` |
| `query` | s | Query — e.g. `salad` |
| `limit` | n | At most — e.g. `50` |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"tg_search","chat":"@keto","query":"салат","into":"items"}
```

### `tg_send` — Написать в Telegram (kind: telegram)

Отправляет сообщение — только с разрешения (порог или ваше одобрение). Для личного сообщения укажите contact_id, чтобы ответ продолжил диалог сотрудника.

| field | type | meaning |
|---|---|---|
| `chat` | s | Получатель или группа — e.g. `{{chat}}` |
| `contact_id` | s | ID контакта для личного диалога (необязательно) — e.g. `{{item.contact_id}}` |
| `text` | t | Text — e.g. `{{d.reply}}` |
| `reply_to` | s | Reply to message — e.g. `{{item.id}}` |

```json
{"op":"tg_send","chat":"{{chat}}","contact_id":"{{item.contact_id}}","text":"{{d.reply}}","reply_to":"{{item.id}}"}
```

### `tg_post` — Опубликовать в канал (kind: telegram)

Публикует в Telegram-канал через аккаунт сотрудника или подключённого BotFather-бота. Только после решения задания и серверного permit; бот должен быть администратором с правом публикации.

| field | type | meaning |
|---|---|---|
| `channel` | s | Канал: @username, ссылка t.me или ID из списка — e.g. `@channel или -1001234567890` |
| `via` | choice | Отправлять через — e.g. `account` — one of: `account` (аккаунт Telegram сотрудника), `bot` (подключённый Telegram-бот) |
| `bot` | s | ID или @username подключения бота (для via=bot) — e.g. `1` |
| `text` | t | Текст публикации или подпись — e.g. `{{d.reply}}` |
| `photo` | s | Ссылка или file_id фотографии |
| `video` | s | Ссылка или file_id видео |
| `media` | t | Медиагруппа JSON: до 10 элементов type photo/video и media — e.g. `[{"type":"photo","media":"https://example.com/photo.jpg"}]` |
| `disable_preview` | b | Отключить предпросмотр ссылки |
| `into` | s | Save to variable — e.g. `post` |

```json
{"op":"tg_post","channel":"@keto_news","via":"bot","bot":1,"text":"{{d.reply}}","disable_preview":false,"into":"post"}
```

### `tg_admin_channels` — Список каналов аккаунта (kind: telegram)

Только читает диалоги подключённого Telegram-аккаунта и возвращает каналы вещания, где у аккаунта есть права администратора.

| field | type | meaning |
|---|---|---|
| `limit` | n | Не больше (до 500) — e.g. `100` |
| `into` | s | Save to variable — e.g. `channels` |

```json
{"op":"tg_admin_channels","limit":100,"into":"channels"}
```

### `tg_forum_topics` — Прочитать темы группы Telegram (kind: telegram)

Только читает темы указанной группы через подключённый Telegram-аккаунт. Ничего не публикует.

| field | type | meaning |
|---|---|---|
| `channel` | s | Telegram group — e.g. `@group` |
| `limit` | n | Не больше (до 100) — e.g. `100` |
| `into` | s | Save to variable — e.g. `topics` |

```json
{"op":"tg_forum_topics","channel":"@group","limit":100,"into":"topics"}
```

### `tg_discover` — Find channels by query (kind: telegram)

Ищет публичные группы и каналы по нескольким запросам, разделённым переносами строк, запятыми или точками с запятой. Возвращает источники с недавними постами-заказами.

| field | type | meaning |
|---|---|---|
| `query` | t | Запросы (по одному в строке) — e.g. `фриланс
удалённая работа
ищу разработчика` |
| `limit` | n | At most — e.g. `30` |
| `into` | s | Save to variable — e.g. `found` |

```json
{"op":"tg_discover","query":"фриланс\nищу разработчика","into":"found"}
```

### `add_target` — Add a channel to the group list (kind: telegram)

Adds the found channel to this task or to task #N (it will read it on its next runs).

| field | type | meaning |
|---|---|---|
| `chat` | s | Channel — e.g. `{{item.chat}}` |
| `task` | n | To task # |

```json
{"op":"add_target","chat":"{{item.chat}}","task":2}
```

### `audience_fetch` — Take channels collected on the web (kind: telegram)

Channels from the «Telegram channels» collection in the «Audiences» section.

| field | type | meaning |
|---|---|---|
| `limit` | n | At most — e.g. `200` |
| `into` | s | Save to variable — e.g. `found` |

```json
{"op":"audience_fetch","into":"found"}
```

### `telegram_discussion_comments_read` — Прочитать комментарии связанной группы Telegram (kind: telegram)

Через Telegram userbot на узле читает ответы в привязанной группе обсуждения последних публикаций канала. Если группы нет, завершает запуск с инструкцией привязать её. Только чтение.

| field | type | meaning |
|---|---|---|
| `channel` | s | Публичный канал или ссылка t.me — e.g. `https://t.me/channel` |
| `limit` | n | At most — e.g. `30` |
| `into` | s | Save to variable — e.g. `comments` |

```json
{"op":"telegram_discussion_comments_read","channel":"{{tpl.channel}}","limit":30,"into":"comments"}
```

## YouTube

### `youtube` — YouTube (kind: common)

YouTube videos and channels through the official YouTube Data API v3 — no browser, no captcha: search for videos and channels, new videos of channels, video and channel statistics, comments on a video. Every element has title, url, channel, channel_url, published_at, views, likes, comments, subscribers, description (a channel also has videos, country, links and emails from its description); its key is url — ready for «For each» with «only new», «AI judges» and «Save». Key: your own YOUTUBE_API_KEY in the task's «Access keys» (your own Google quota) or the platform's key with a daily limit by plan; when the limit is spent, the step stops the run with the error «today's YouTube quota is spent» instead of an empty list. New videos of a channel without a key (or with the RSS mark) are read from the channel's RSS feed: the last ~15 videos, without views and likes. A repeated request within a day (a search — 6 hours) comes from the cache and spends no quota. Search has its own Google quota, 100 requests a day for the whole platform: search rarely, and take new videos of known channels with the channel_videos action.

| field | type | meaning |
|---|---|---|
| `action` | choice | What to do — one of: `search_videos` (find videos), `search_channels` (find channels), `channel_videos` (new videos of a channel), `video_stats` (video statistics), `channel_stats` (channel statistics), `comments` (comments on a video) |
| `query` | s | Query (for a search) — e.g. `{{params.query}} or coffee machine review` |
| `channel` | s | Channels: UC… id, @handle or link, several separated by commas — e.g. `@mkbhd, UCBJycsmduvYEL83R_U4JriQ` |
| `video` | s | Video: id or link (for statistics — several separated by commas) — e.g. `https://youtu.be/dQw4w9WgXcQ` |
| `limit` | n | At most (up to 200) — e.g. `25` |
| `order` | choice | Order — one of: `relevance` (by relevance), `date` (newest first), `viewCount` (by views), `rating` (by rating), `videoCount` (by number of videos (channels)) |
| `published_after` | s | Not earlier than (a date or a number of days back) — e.g. `7d or 2026-10-01` |
| `region` | s | Country (ISO, for a search) — e.g. `UA` |
| `lang` | s | Language (ISO, for a search) — e.g. `uk` |
| `rss` | b | Through the channel's RSS (no key, no statistics) |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"youtube","action":"channel_videos","channel":"{{params.channels}}","published_after":"7d","limit":30,"into":"items"}
```

Google quota: channels / videos / playlistItems / commentThreads — 1 unit a request of up to 50 ids (10,000 units a day per project), search.list — its own quota of 100 calls a day. The day starts at midnight Pacific Time.

### `youtube_upload` — Опубликовать видео на YouTube (kind: common)

Загружает готовый ролик из результата шага создания видео. Core берёт MP4 из приватного B2 и выполняет resumable upload в фоновом задании; байты видео не проходят через браузер. Требуется подключённый YouTube-канал в настройках интеграции и конкретное, явно выраженное согласие владельца на этот сценарий загрузки; один OAuth-доступ не разрешает публикацию. Необязательное поле channel выбирает подключение; пустое значение использует основной канал компании. По умолчанию публикация приватная. Повторная попытка продолжает ту же загрузку и не создаёт вторую публикацию. The contains_synthetic_media field passes the disclosure flag for synthetic or altered content to the API. Thumbnail: none leaves the YouTube thumbnail unchanged by default; cover sets the image from video.cover_url after upload. YouTube custom thumbnail restrictions (such as an unverified channel or missing youtube.force-ssl scope) appear as an item warning; the video upload remains successful. The result contains thumbnail.status.

| field | type | meaning |
|---|---|---|
| `channel` | choice | YouTube channel (empty uses default) — one of: `` (Default channel) |
| `video` | s | Ready video ID — e.g. `{{video.videos.0.video_id}}` |
| `title` | s | Title — e.g. `{{item.title}}` |
| `description` | t | Description — e.g. `{{item.description}}` |
| `tags` | csv | Tags — e.g. `обзор, видео` |
| `privacy` | choice | Видимость — e.g. `private` — one of: `private` (Private), `unlisted` (Unlisted), `public` (Public) |
| `made_for_kids` | b | Made for kids |
| `contains_synthetic_media` | b | Contains synthetic or altered content |
| `category_id` | s | YouTube category ID (optional) |
| `publish_at` | s | Запланировать (дата и время, необязательно; только private) — e.g. `2026-12-01T16:00:00Z` |
| `playlist_id` | s | YouTube playlist ID (optional) — e.g. `PLxxxxxxxxxxxxxxxx` |
| `add_to_playlist` | b | Add to the task or connection playlist |
| `cover_url` | s | Cover URL (empty uses the video cover) — e.g. `{{video.cover_url}}` |
| `caption_content` | t | SRT or WebVTT subtitles (optional) |
| `caption_format` | choice | Subtitle format — e.g. `srt` — one of: `srt` (SRT), `vtt` (WebVTT) |
| `caption_language` | s | Subtitle language (BCP 47, for example ru) |
| `caption_name` | s | Subtitle track name — e.g. `Subtitles` |
| `thumbnail` | choice | Preview — e.g. `none` — one of: `none` (Leave unchanged), `cover` (Our thumbnail (video cover)) |
| `into` | s | Save to variable — e.g. `youtube` |

```json
{"op":"youtube_upload","where":"server","submit":true,"video":"{{video.videos.0.video_id}}","title":"{{item.title}}","description":"{{item.description}}","privacy":"private","made_for_kids":false,"contains_synthetic_media":false,"playlist_id":"","thumbnail":"none","into":"youtube"}
```

### `youtube_comments_collect` — Прочитать комментарии канала YouTube (kind: web)

Свежим OAuth-запросом читает новые комментарии и ответы к видео подключённого канала. Свои комментарии исключаются, каждый элемент получает ключ youtube:<comment_id>.

| field | type | meaning |
|---|---|---|
| `channel` | s | ID подключения YouTube |
| `limit` | n | At most — e.g. `100` |
| `max_age_days` | n | Не старше (дней) — e.g. `30` |
| `into` | s | Save to variable — e.g. `comments` |

```json
{"op":"youtube_comments_collect","where":"server","limit":100,"into":"comments"}
```

### `youtube_comment_reply` — Ответить на комментарий YouTube (kind: web)

Публикует ответ через OAuth и считает его отправленным только если comments.list прочитал опубликованный ответ. Требует разрешение youtube.force-ssl.

| field | type | meaning |
|---|---|---|
| `channel` | s | ID подключения YouTube |
| `parent_id` | s | ID родительского комментария — e.g. `{{item.parent_id}}` |
| `text` | t | Reply text — e.g. `{{d.reply}}` |
| `into` | s | Save to variable — e.g. `youtube_reply` |

```json
{"op":"youtube_comment_reply","where":"server","submit":true,"parent_id":"{{item.parent_id}}","text":"{{d.reply}}","into":"youtube_reply"}
```

## Instagram

### `instagram_publish` — Publish through the Instagram API (kind: web)

Publishes a photo, video, Reel, Story or carousel through the connected Instagram Graph API. Use a ready video from the task's private storage or a public HTTPS media URL, and give the connected Instagram account ID. The owner approves the task's post. A Story takes one photo or video; alt_text is for photos, share_to_feed and thumb_offset are for Reels.

| field | type | meaning |
|---|---|---|
| `account` | s | Connected Instagram account ID |
| `media_type` | choice | Media — e.g. `video` — one of: `image` (Photo), `video` (Videos), `carousel` (Carousel) |
| `format` | choice | Format — e.g. `reels` — one of: `feed` (Publishing), `reels` (Reels), `story` (Story) |
| `media_url` | s | Public HTTPS media URL (optional) — e.g. `{{item.media_url}}` |
| `video` | s | Ready video ID (when no URL is given) — e.g. `{{video.videos.0.video_id}}` |
| `size_bytes` | n | File size in bytes (for an external URL) |
| `duration_seconds` | n | Video duration in seconds (for an external URL) |
| `media_items` | t | Carousel media: JSON array {type,url} |
| `caption` | t | Label — e.g. `{{item.caption}}` |
| `location_id` | s | Instagram location ID |
| `collaborators` | csv | Collaborators (up to 3 names without @) |
| `user_tags` | t | People tags: JSON username/x/y (x/y for photos only) |
| `alt_text` | t | Photo alternative text |
| `thumb_offset` | n | Reels cover frame, milliseconds |
| `share_to_feed` | choice | Share Reels to feed — one of: `` (Default), `true` (Yes), `false` (No) |
| `into` | s | Save to variable — e.g. `instagram` |

```json
{"op":"instagram_publish","where":"server","submit":true,"account":"{{params.instagram_account_id}}","media_type":"video","format":"reels","video":"{{video.videos.0.video_id}}","caption":"{{item.caption}}","share_to_feed":"true","into":"instagram"}
```

## Facebook

### `facebook_page_comments_collect` — Прочитать комментарии Страницы Facebook (kind: web)

Только чтение: через токен подключённой Страницы читает новые комментарии к последним публикациям и возвращает ключ facebook:<comment_id>. Не публикует и не отвечает.

| field | type | meaning |
|---|---|---|
| `page` | s | ID подключённой Страницы Facebook |
| `limit` | n | At most — e.g. `100` |
| `max_age_days` | n | Не старше (дней) — e.g. `30` |
| `into` | s | Save to variable — e.g. `comments` |

```json
{"op":"facebook_page_comments_collect","where":"server","page":"123456789","limit":100,"into":"comments"}
```

## Threads

### `threads_publish` — Publish via Threads API (kind: web)

Publishes an approved text, image, video, or carousel through the connected Threads API. Supports topic_tag, link_attachment, alt_text, reply_control, location_id, AI and spoiler labels. An uncertain result is checked without blindly reposting.

| field | type | meaning |
|---|---|---|
| `account` | choice | Connected Threads account ID — one of: |
| `media_type` | choice | Post type — e.g. `text` — one of: `text` (Text), `image` (Photo), `video` (Videos), `carousel` (Carousel) |
| `media_url` | s | Public HTTPS image or video URL |
| `video` | s | Ready video ID from this task — e.g. `{{video.videos.0.video_id}}` |
| `media_items` | t | Carousel items: JSON type/url/alt_text (2–20) |
| `caption` | t | Post text (up to 500 characters) — e.g. `{{item.caption}}` |
| `topic_tag` | s | Threads topic (up to 50 characters) |
| `link_attachment` | s | HTTPS link (text only) |
| `alt_text` | t | Alternative text (up to 1000 characters) |
| `reply_control` | choice | Who can reply — one of: `` (Default), `everyone` (All), `accounts_you_follow` (Accounts you follow), `mentioned_only` (Mentioned accounts only), `parent_post_author_only` (Parent post author), `followers_only` (Followers / subscribers) |
| `location_id` | s | Threads location ID |
| `is_made_with_ai` | b | Post contains AI-generated content |
| `is_spoiler_media` | b | Mark media as spoiler |
| `into` | s | Save to variable — e.g. `threads` |

```json
{"op":"threads_publish","where":"server","submit":true,"account":"{{params.threads_account_id}}","media_type":"text","caption":"{{item.caption}}","topic_tag":"{{item.topic}}","into":"threads"}
```

## LinkedIn

### `linkedin_post` — Publish on LinkedIn (kind: web)

Publishes text, images, MP4 videos, PDFs, or polls through the official LinkedIn API. Videos and PDFs are uploaded from public HTTPS URLs or AI Worker private video storage. Posts support visibility and alt text; polls have 2–4 options. The task publishes only after the owner approves the item and does not create a duplicate on retry.

| field | type | meaning |
|---|---|---|
| `account` | choice | LinkedIn account (empty uses the default) — one of: |
| `content_type` | choice | Post type — e.g. `text` — one of: `text` (Text), `video` (Videos), `image` (One image), `multi_image` (Several images), `document` (PDF document), `poll` (Poll) |
| `text` | t | Post text (up to 3000 characters) — e.g. `{{item.text}}` |
| `video` | s | Ready video ID — e.g. `{{video.videos.0.video_id}}` |
| `video_asset` | s | ID сохранённого видео Instagram |
| `images` | t | HTTPS image URLs, one per line (up to 20) — e.g. `{{item.image_url}}` |
| `cover_url` | s | HTTPS URL обложки видео (необязательно) — e.g. `{{item.data.cover_url}}` |
| `title` | s | Video title (optional) — e.g. `{{item.title}}` |
| `document_url` | s | Public HTTPS URL for a PDF — e.g. `{{item.document_url}}` |
| `document_title` | s | LinkedIn document title — e.g. `{{item.title}}` |
| `poll_question` | s | Poll question (up to 140 characters) — e.g. `{{item.poll_question}}` |
| `poll_options` | t | Poll options, one per line (2–4, up to 30 characters each) |
| `poll_duration` | choice | Poll duration — e.g. `THREE_DAYS` — one of: `ONE_DAY` (1 day), `THREE_DAYS` (3 days), `SEVEN_DAYS` (7 days), `FOURTEEN_DAYS` (14 days) |
| `document_fallback_text` | t | Text instead of the PDF if LinkedIn does not take it (empty: do not publish) |
| `first_comment` | t | First comment under the post (up to 1250 characters, empty for none) |
| `alt_text` | t | Media alt text |
| `visibility` | choice | Post visibility — e.g. `PUBLIC` — one of: `PUBLIC` (All), `CONNECTIONS` (1st-degree connections), `LOGGED_IN` (Logged-in LinkedIn members) |
| `destination` | s | LinkedIn profile or organization |
| `content_language` | s | Content language |
| `into` | s | Save to variable — e.g. `linkedin` |

```json
{"op":"linkedin_post","where":"server","submit":true,"content_type":"video","video":"{{item.data.video_id}}","text":"{{item.data.copy.text}}","into":"linkedin"}
```

## TikTok

### `tiktok_publish` — Publish through TikTok Direct Post API (kind: web)

Publishes a video through the client's own TikTok app with the Content Posting API and the video.publish permission. Before every post it reads creator_info and stops when the chosen privacy level is no longer available. privacy_level is required and has no default on purpose. The source is the task's saved MP4 video or a URL on a domain verified in TikTok for Developers; an uncertain result is not sent again.

| field | type | meaning |
|---|---|---|
| `account` | choice | Connected TikTok account with the video.publish scope — one of: |
| `video` | s | Ready MP4 video ID or public HTTPS video URL on a verified domain — e.g. `{{video.videos.0.video_id}}` |
| `caption` | t | TikTok caption (up to 2200 characters) — e.g. `{{item.caption}}` |
| `privacy_level` | choice | TikTok privacy — must be chosen — one of: `` (Load creator_info and choose an option), `PUBLIC_TO_EVERYONE` (All), `MUTUAL_FOLLOW_FRIENDS` (Mutual followers), `FOLLOWER_OF_CREATOR` (The creator's followers), `SELF_ONLY` (Only me) |
| `disable_comment` | b | Disable comments |
| `disable_duet` | b | Disable Duet |
| `disable_stitch` | b | Disable Stitch |
| `is_aigc` | b | Mark the video as AI-generated |
| `brand_content_toggle` | b | Paid partnership (another brand) |
| `brand_organic_toggle` | b | Promotes your own brand |
| `video_cover_timestamp_ms` | n | Video cover frame, ms (optional) |
| `into` | s | Save to variable — e.g. `tiktok` |

```json
{"op":"tiktok_publish","where":"server","submit":true,"account":"{{params.tiktok_account_id}}","video":"{{video.videos.0.video_id}}","caption":"{{item.caption}}","privacy_level":"{{params.tiktok_privacy_level}}","into":"tiktok"}
```

## Phone publishing

### `phone_publish` — Опубликовать через телефон (kind: web)

Совместимый старый шаг публикации через телефон владельца. Для новых заданий используйте phone_recipe и редактируемые шаблоны площадок: Android 0.10.0+ получает сценарии чтения, ответов и действий профиля вместе с job; изменение действий и селекторов применяется к следующему job без выпуска приложения. Поддерживаются TikTok, Instagram Reels, Threads и Facebook; Reddit требует заголовок и текст без URL. Reddit останавливается при CAPTCHA или лимите без обхода проверки. Требуется разрешение владельца и подключённый телефон; за раз выполняется одна публикация. Не повторяйте результат uncertain, пока владелец не проверил профиль. Старые приложения продолжают выполнять встроенный flow. Thumbnail none leaves the cover unchanged; cover passes the signed {{video.cover_url}} to the phone job payload as cover_url. Android cover application will be added separately.

| field | type | meaning |
|---|---|---|
| `device_id` | n | ID телефона со страницы «Телефоны» — e.g. `1` |
| `platform` | choice | Platform — e.g. `tiktok` — one of: `tiktok` (TikTok), `instagram` (Instagram), `threads` (Threads), `reddit` (Reddit), `facebook` (Facebook) |
| `destination` | choice | Куда публиковать — e.g. `tiktok_video` — one of: `tiktok_video` (Видео TikTok), `instagram_reel` (Instagram Reels), `instagram_post` (Instagram: публикация), `instagram_story` (Instagram: история), `threads_post` (Threads: публикация), `reddit_post` (Reddit: текстовый пост), `facebook_page` (Facebook: страница), `facebook_group` (Facebook: группа) |
| `media_id` | s | ID готового медиафайла (для Threads и Reddit необязательно) — e.g. `{{video.videos.0.video_id}}` |
| `caption` | t | Текст публикации / подпись — e.g. `{{item.caption}}` |
| `thumbnail` | choice | Preview — e.g. `none` — one of: `none` (Leave unchanged), `cover` (Our thumbnail (video cover)) |
| `community` | s | Сообщество Reddit (r/name) — e.g. `r/AI_in_Practice` |
| `title` | s | Заголовок Reddit — e.g. `{{item.title}}` |
| `body` | t | Текст Reddit без ссылок — e.g. `{{item.body}}` |
| `into` | s | Save to variable — e.g. `phone_publish` |

```json
{"op":"phone_publish","where":"phone","submit":true,"device_id":1,"platform":"tiktok","destination":"tiktok_video","media_id":"{{video.videos.0.video_id}}","caption":"{{item.caption}}","thumbnail":"none","into":"phone_publish"}
```

### `phone_recipe` — Телефон: сценарий (kind: web)

Передаёт подключённому Android-телефону версионированный список действий. Android 0.10.0+ принимает recipe вместе с job: можно менять чтение Threads, ответы и профиль, поиск Reels, Facebook и работу с уведомлениями без обновления приложения. Доступны сбор строк, курсор и прокрутка, переменные, ограниченный repeat, проверки и terminal result. Старые версии приложения продолжают использовать встроенные сценарии. Перед set_result status=sent проверяйте видимое подтверждение отправки.

| field | type | meaning |
|---|---|---|
| `device_id` | n | ID подключённого телефона со страницы «Телефоны» — e.g. `1` |
| `platform` | choice | Platform — e.g. `tiktok` — one of: `tiktok` (TikTok), `instagram` (Instagram), `threads` (Threads), `reddit` (Reddit), `facebook` (Facebook) |
| `destination` | choice | Действие телефона — e.g. `tiktok_video` — one of: `tiktok_video` (TikTok: видео), `instagram_reel` (Instagram Reels), `instagram_post` (Instagram: photo carousel), `threads_post` (Threads: публикация), `threads_reply` (Threads: ответ), `threads_follow` (Threads: подписка), `threads_profile_bio` (Threads: биография), `reddit_post` (Reddit: текстовый пост), `facebook_page` (Facebook: страница), `facebook_group` (Facebook: группа) |
| `media_id` | s | ID готового медиафайла (если нужен) — e.g. `{{video.videos.0.video_id}}` |
| `carousel_id` | s | Carousel ID (Instagram: photo carousel) — e.g. `{{item.data.carousel_id}}` |
| `caption` | t | Подпись или текст (можно использовать {{item.caption}}) — e.g. `{{item.caption}}` |
| `comment_url` | s | Ссылка на комментарий Threads — e.g. `{{item.comment_url}}` |
| `reply_text` | t | Ответ на комментарий — e.g. `{{d.reply}}` |
| `author_handle` | s | Автор комментария — e.g. `{{item.author_handle}}` |
| `comment_text` | t | Comment text — e.g. `{{item.text}}` |
| `bio` | t | Биография Threads (до 150 символов) — e.g. `{{bio}}` |
| `queries` | t | Запросы поиска Threads через запятую — e.g. `AI tools, Threads` |
| `count` | n | Максимум подписок — e.g. `5` |
| `community` | s | Сообщество Reddit (если выбрано) — e.g. `r/AI_in_Practice` |
| `title` | s | Заголовок Reddit (если выбран) — e.g. `{{item.title}}` |
| `body` | t | Текст Reddit без URL (если выбран) — e.g. `{{item.body}}` |
| `recipe` | recipe | Действия сценария телефона |
| `into` | s | Save to variable — e.g. `phone_publish` |

```json
{"op":"phone_recipe","where":"phone","submit":true,"device_id":1,"platform":"facebook","destination":"facebook_group","media_id":"{{video.videos.0.video_id}}","caption":"{{item.caption}}","recipe":{"version":1,"steps":[{"id":"share","action":"share_media","params":{"package":"com.zhiliaoapp.musically","mime":"video/mp4"},"timeout_ms":20000,"retries":0,"on_fail":"fail"},{"id":"published","action":"wait_for","params":{"type":"text","match":"contains","any_of":["Your video is being uploaded","Видео загружается"]},"timeout_ms":180000,"retries":0,"on_fail":"fail"},{"id":"result","action":"set_result","params":{"code":"tiktok_upload_started","status":"sent","post_confirmed":true},"timeout_ms":1000,"retries":0,"on_fail":"fail"}]}}
```

### `phone_read` — Найти ролики и активности через телефон (kind: web)

Read-only. Телефон может искать Instagram Reels и TikTok по хэштегу, читать ответы и упоминания Threads или видимые Threads-уведомления. Для поиска укажите ключевое слово или #хэштег; для Threads — профиль и курсор. Рецепт можно редактировать в задании, он доставляется вместе с job на Android 0.10.0+; более старые версии сохраняют встроенные потоки чтения.

| field | type | meaning |
|---|---|---|
| `device_id` | n | ID телефона со страницы «Телефоны» — e.g. `1` |
| `destination` | choice | Что читать — e.g. `instagram_reels_search` — one of: `instagram_reels_search` (Instagram: искать Reels), `tiktok_hashtag_search` (TikTok: искать видео по хэштегу), `threads_activity` (Threads: ответы и упоминания), `threads_notifications` (Threads: уведомления) |
| `profile_url` | s | Профиль Threads (для чтения Threads) — e.g. `https://www.threads.com/@my_company` |
| `query` | s | Поисковый запрос / хэштег — e.g. `#кето` |
| `max_items` | n | Сколько роликов просмотреть (1–30, по умолчанию 15) — e.g. `15` |
| `min_views` | n | Минимум просмотров (необязательно) — e.g. `10000` |
| `min_likes` | n | TikTok: минимум лайков (необязательно) — e.g. `10000` |
| `max_age_days` | n | TikTok: не старше дней (1–90) — e.g. `7` |
| `max_minutes` | n | Максимум минут (1–20, по умолчанию 8) — e.g. `8` |
| `recipe` | recipe | Сценарий телефона |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"phone_read","where":"phone","device_id":1,"platform":"instagram","destination":"instagram_reels_search","query":"#кето","max_items":15,"min_views":10000,"max_minutes":8,"into":"items"}
```

### `threads_phone_follow` — Подписаться на подходящие профили Threads через телефон (kind: web)

Ищет профили по запросам на подключённом Android-телефоне, проверяет описание и недавние публикации на тему ИИ, пропускает свой профиль, исключённые и уже отслеживаемые аккаунты. Нажимает Follow только в подходящем профиле и считает результат подтверждённым после появления Following. Между подписками ждёт случайное число секунд из заданного диапазона; лимит — 10 фактических попыток подписки на телефон за день. Не ставит отметки «Нравится», не комментирует и не пишет сообщения.

| field | type | meaning |
|---|---|---|
| `device_id` | n | ID Android-телефона — e.g. `1` |
| `queries` | t | Запросы Threads, по одному в строке — e.g. `AI tools
ChatGPT
Claude AI` |
| `expected_handle` | s | Проверить свой handle до действий (необязательно) — e.g. `@ai_kra_name` |
| `count` | n | Подписок (1–10, по умолчанию 10) — e.g. `10` |
| `min_pause_seconds` | n | Минимальная пауза, секунд — e.g. `20` |
| `max_pause_seconds` | n | Максимальная пауза, секунд — e.g. `60` |
| `exclude_handles` | t | Исключить аккаунты, по одному в строке |
| `submit` | b | Подписаться (разрешённое действие задания) — e.g. `true` |
| `into` | s | Save to variable — e.g. `threads_follow` |

```json
{"op":"threads_phone_follow","where":"phone","submit":true,"device_id":1,"queries":["AI tools","ChatGPT","Claude AI"],"expected_handle":"@ai_kra_name","count":10,"min_pause_seconds":20,"max_pause_seconds":60,"exclude_handles":[],"into":"threads_follow"}
```

### `threads_phone_bio` — Update Threads bio by phone (kind: web)

Открывает собственный профиль Threads в подключённом Android-приложении, заменяет только поле «Биография» и подтверждает результат, когда новый текст снова виден в профиле. Принимает до 150 символов; публикации, подписки, отметки «Нравится» и сообщения не меняет.

| field | type | meaning |
|---|---|---|
| `device_id` | n | ID Android-телефона — e.g. `1` |
| `expected_handle` | s | Проверить свой handle (необязательно) — e.g. `@ai_kra_name` |
| `bio` | t | Новая биография Threads (до 150 символов) |
| `submit` | b | Сохранить (разрешённое действие задания) — e.g. `true` |
| `into` | s | Save to variable — e.g. `threads_bio` |

```json
{"op":"threads_phone_bio","where":"phone","submit":true,"device_id":1,"expected_handle":"@ai_kra_name","bio":"Практический ИИ: инструменты, новости и автоматизация.","into":"threads_bio"}
```

## Videos

### `image_generate` — Create an image (CoreMind Nano Banana) (kind: web)

Creates one image from a prompt through CoreMind Nano Banana on the platform free quota: company tokens are not spent and there is no paid or Codex reserve. The file is stored with us; the variable holds job_id, image_url (a permanent signed link), width and height. Without a free quota, or if CoreMind refuses, the step fails. A task with a coremind_image_v1 webhook accepts {prompt, aspect, news_id, callback_url}, answers job_id at once and sends a signed callback when the image is ready.

| field | type | meaning |
|---|---|---|
| `provider` | choice | Provider — e.g. `coremind` — one of: `coremind` (CoreMind (free quota)) |
| `prompt` | t | Prompt — e.g. `{{item.prompt}}` |
| `aspect` | choice | Format — e.g. `16:9` — one of: `16:9` (16:9), `1:1` (1:1), `9:16` (9:16) |
| `model` | choice | Model — e.g. `nano-banana-2-lite` — one of: `nano-banana-2-lite` (Nano Banana 2 Lite), `nano-banana-2.1` (Nano Banana 2.1) |
| `wait_seconds` | n | Maximum wait (30–1800 seconds) — e.g. `900` |
| `into` | s | Save to variable — e.g. `image` |

```json
{"op":"image_generate","provider":"coremind","prompt":"{{item.prompt}}","aspect":"16:9","model":"nano-banana-2-lite","into":"image","where":"server"}
```

Hourly image limit of the task is params.image_hourly_limit (30 by default). The free CoreMind queue can take several minutes.

### `replicate_run` — Run a Replicate model (kind: web)

Runs a Replicate model on the server node. model is owner/name or owner/name:version; input is a JSON object whose string values can contain task variables. The result includes status, output, urls, prediction_id, and metrics. Output files are copied to private task storage for later steps. The account API token takes priority; the shared platform token uses the account monthly allowance.

| field | type | meaning |
|---|---|---|
| `model` | s | Model owner/name or owner/name:version — e.g. `black-forest-labs/flux-schnell` |
| `input` | t | Input JSON object (values may be templates) — e.g. `{"prompt":"{{item.prompt}}"}` |
| `into` | s | Save to variable — e.g. `replicate` |
| `wait_seconds` | n | Maximum wait (1–1800 seconds) — e.g. `300` |

```json
{"op":"replicate_run","model":"black-forest-labs/flux-schnell","input":{"prompt":"{{item.prompt}}"},"into":"replicate","wait_seconds":300,"where":"server"}
```

Результаты файлов сохраняются приватно, не используйте URL Replicate напрямую: временные ссылки провайдера истекают.

### `video_generate` — Сгенерировать видео (kind: web)

Генерирует MP4 через выбранный сервис. CoreMind поддерживает text-to-video и image-to-video; оценка цены приходит из API до отправки задания, бесплатная квота показывается в оценке, платформенный ключ списывает лимит клиента с общей наценкой 10%. Результат сохраняется приватно. Ошибка провайдера останавливает шаг без переключения на другую модель.

| field | type | meaning |
|---|---|---|
| `provider` | choice | Provider — e.g. `fal` — one of: `kling` (Kling), `gemini` (Gemini Omni), `runway` (Runway), `minimax` (MiniMax Hailuo), `fal` (fal.ai), `coremind` (CoreMind) |
| `model` | s | Модель провайдера — e.g. `fal-ai/minimax/hailuo-3.0/standard` |
| `coremind_model` | choice | CoreMind model — one of: `` (Модели появятся после настройки платформенного ключа CoreMind) |
| `prompt` | t | Prompt — e.g. `{{item.prompt}}` |
| `reference_images` | t | URL референсов JSON или через запятую — e.g. `[]` |
| `last_frame` | s | Конечный кадр: URL (необязательно; нужен первый кадр; Kling, Runway, MiniMax, fal.ai, CoreMind-модели с конечным кадром) |
| `duration` | n | Длительность в секундах — e.g. `10` |
| `aspect` | choice | Format — e.g. `9:16` — one of: `9:16` (9:16), `16:9` (16:9), `1:1` (1:1) |
| `resolution` | choice | Разрешение CoreMind — e.g. `720p` — one of: `480p` (480p), `720p` (720p), `1080p` (1080p), `4K` (4K) |
| `audio` | b | Генерировать звук — e.g. `false` |
| `max_cost_usd` | n | Лимит стоимости запуска, USD — e.g. `2` |
| `into` | s | Save to variable — e.g. `clip` |

```json
{"op":"video_generate","provider":"fal","model":"fal-ai/minimax/hailuo-3.0/standard","prompt":"{{item.prompt}}","reference_images":"[]","duration":10,"aspect":"9:16","audio":false,"max_cost_usd":2,"into":"clip","where":"server"}
```

Ключ подключается в «Настройки → Интеграции → Подключённые API». CoreMind: зарегистрируйтесь по партнёрской ссылке, создайте API key и вставьте его в подключение. Точная оценка запрашивается у API до запуска; бесплатная квота отправляется с promo_mode: queue.

### `video_talking` — Создать говорящую голову (kind: web)

Синтезирует речь ElevenLabs голосом выбранной персоны, затем создаёт talking-head видео с её референсным изображением через Kling Avatar, HeyGen или Hedra. MP3 и MP4 сохраняются в приватных файлах задания.

| field | type | meaning |
|---|---|---|
| `text` | t | Текст речи — e.g. `{{item.text}}` |
| `persona_id` | n | ID персоны с voice_id и референсом — e.g. `0` |
| `provider` | choice | Avatar — e.g. `kling` — one of: `kling` (Kling Avatar), `heygen` (HeyGen Avatar IV), `hedra` (Hedra Character-3) |
| `duration` | n | Максимальная длительность, секунд — e.g. `30` |
| `into` | s | Save to variable — e.g. `talking` |

```json
{"op":"video_talking","text":"{{item.text}}","persona_id":1,"provider":"kling","duration":30,"into":"talking","where":"server"}
```

Нужны подключённые ElevenLabs и API выбранного аватара. Голос должен иметь сохранённый voice_id; реальные лица — только с правами и необходимым согласием.

### `video_from_text` — Video from text (stock footage + voice + subtitles) (kind: web)

Создаёт вертикальное или горизонтальное видео из текста: разбивает текст на сцены, одним тарифицируемым запросом ИИ готовит запросы для стоков, ищет Pexels → Pixabay → фото Pexels/Unsplash/Pixabay, при подключённом Zvukogram озвучивает каждую сцену, добавляет субтитры и сохраняет MP4 в файлы задания. Возвращает video_url, video_urls, duration и сцены с атрибуцией. Готовые аудиодорожки можно указать в voice_tracks по одной ссылке на строку в порядке сцен; сцена с voice_url не вызывает синтез речи, а длительность берётся из аудиофайла. custom_accents задаёт ударения по одному слову на строку, например белОк. pronunciation заменяет слова и фразы только в тексте для синтеза речи; субтитры, хук и запросы стоков сохраняют исходное написание. Для кадров можно оставить стоки, включить генерацию при отсутствии подходящего медиа или генерировать картинку каждой сцены. Промпт включает предложение, весь сценарий, общий стиль и палитру; изображения без текста, субтитры накладываются отдельно. Codex/ChatGPT использует вашу подписку; AI Worker списывает настроенную цену. Выполняется на серверном узле. The Professional Editing profile is on by default: an early hook, safe zones, scene rhythm, animated subtitles, ducked music, loudness normalisation and permitted transitions. Quality check results and video-editor remarks are saved with the video. By default, the cover uses the account template. If there is no matching template, the built-in band uses the title and logo from the video style. Set none to disable the cover. You can choose the best frame, create an AI image, or provide a URL; the title is overlaid separately with a contrast check. cover_seconds sets the first-frame duration. By default, one track from the B2 library plays throughout the video; music_track_id selects a track and an empty value selects one automatically. none disables music, own uses music from a video style or URL, and generate creates an instrumental track only when explicitly requested. music_model selects Lyria 3 Clip or Pro, and music_reuse sets how many videos reuse a track before generating another. Generated background music is a paid feature: each new track costs 10 000 tokens (Lyria 3 Clip) or 20 000 tokens (Lyria 3 Pro) from the account limit unless the account's own OpenRouter key is connected; with that key, the charge goes to the account's OpenRouter balance. Reusing a track from the library is free.

| field | type | meaning |
|---|---|---|
| `style_id` | choice | Video style — one of: `` (Account default style) |
| `style_overrides_json` | t | Video style overrides — e.g. `{}` |
| `professional_profile` | choice | Editing profile — e.g. `on` — one of: `on` (Professional Editing), `off` (Disabled) |
| `hook_text` | s | Opening hook text (blank uses the first line) |
| `review_mode` | choice | Video-editor review — e.g. `off` — one of: `off` (Off), `report` (Add remarks to result), `remake` (Add remarks and re-render) |
| `text` | t | Text or variable — e.g. `{{item.text}}` |
| `stock_topic` | t | Overall topic for stock footage (optional) — e.g. `cargo ships, ports, seafarers` |
| `stock_miss_fallback` | choice | Fallback when video stocks are empty — e.g. `none` — one of: `none` (Stop without a video), `photos` (Search photos on Pexels, Unsplash, and Pixabay), `coremind` (Photos, then CoreMind Nano Banana 2 Lite), `stop` (Stop the video and tell the owner which scene to pick), `image` (Generate a picture), `animation` (Create an animation (CoreMind)) |
| `stock_kinds` | choice | Stocks «Auto» may use — e.g. `both` — one of: `both` (Photos and videos), `video` (Videos only), `photo` (Photos only), `none` (No stocks) |
| `auto_animation` | b | «Auto» may animate frames (CoreMind) |
| `character_persona_ids` | csv | ID личностей персонажей (общие для сцен; дополнительно можно задать в scenes_json) |
| `formats` | csv | Formats (9:16, 1:1, 4:5, 16:9) — e.g. `9:16` |
| `stock_video_only` | b | Only stock video clips (no photos or AI-generated frames) |
| `image_mode` | choice | Scene images — e.g. `stock` — one of: `stock` (Stock (default)), `stock_then_ai` (Stock, then AI if no suitable media is found), `ai_only` (AI only: generate a separate image for every scene) |
| `image_provider` | choice | Image provider — e.g. `own_subscription` — one of: `own_subscription` (My Codex/ChatGPT subscription), `ai_worker` (AI Worker (charged in tokens)), `replicate` (Replicate (API token)), `together` (Together AI (API key)) |
| `image_model` | s | Image model (blank uses the provider default) |
| `fallback_to_ai_worker` | b | Allow AI Worker fallback if my subscription is unavailable |
| `allow_ai_fallback` | b | Allow an AI image when stock media is unavailable — e.g. `true` |
| `image_style` | choice | Style — e.g. `photoreal` — one of: `photoreal` (Photorealistic), `3d` (3D), `flat_illustration` (Flat illustration), `anime` (Anime), `custom` (Custom text) |
| `image_style_custom` | t | Describe your style — e.g. `Describe the shared visual style` |
| `image_palette` | s | Color palette — e.g. `for example, warm amber and dark blue` |
| `image_max_per_run` | n | Maximum AI images per run — e.g. `12` |
| `character_mode` | choice | Character frames — e.g. `off` — one of: `off` (Disabled), `on` (On: a picture with the character for every sentence, stock footage as a reserve) |
| `character_fallback` | choice | If a character frame fails — e.g. `stock` — one of: `stock` (Use stock footage for this scene), `stop` (Stop the run without a video) |
| `character_daily_limit` | n | Maximum character pictures a day — e.g. `60` |
| `character_image_route` | choice | How to draw character frames — e.g. `any` — one of: `any` (Like the other pictures of the step), `codex_only` (Codex only, no paid API: wait in its queue) |
| `character_queue_minutes` | n | Minutes to wait in the Codex queue per picture — e.g. `20` |
| `cover` | choice | Video cover — e.g. `frame` — one of: `none` (No cover), `frame` (Style the best frame), `ai` (Generate an AI image), `url` (Image from URL) |
| `fact_check` | choice | Headline check against the source — e.g. `off` — one of: `off` (Disabled), `on` (On: the script, title, cover and hook are compared with the source and repaired once; remarks go to the log and do not stop the video) |
| `check_headline_quotes` | b | Check that the headline follows from the quotes |
| `fact_source` | t | Source text for the check — e.g. `{{item.data.article_text}}` |
| `fact_title` | s | Video title to check |
| `cover_title` | s | Cover headline (up to 7 words and 45 characters) |
| `cover_image_url` | s | Cover image URL (for URL mode) — e.g. `https://example.com/cover.jpg` |
| `cover_seconds` | n | Cover first-frame duration (0–1.5 seconds) — e.g. `0.5` |
| `cover_first_frame` | b | Встроить обложку в начало без сдвига звука — e.g. `false` |
| `music_mode` | choice | Background music — e.g. `library` — one of: `none` (No), `library` (From the library), `own` (Своя (видео-стиль или URL)), `generate` (Generate for the topic) |
| `music_track_id` | choice | Трек библиотеки — one of: `` (Choose automatically) |
| `music_model` | choice | Music model — e.g. `lyria-3-clip-preview` — one of: `lyria-3-clip-preview` (Lyria 3 Clip ($0.04)), `lyria-3-pro-preview` (Lyria 3 Pro ($0.08)) |
| `music_reuse` | n | Videos to reuse a track — e.g. `3` |
| `subtitle_style` | choice | Subtitle style — e.g. `auto` — one of: `auto` (Auto), `bottom_bar` (Bottom bar), `center` (Large centered text), `top` (Top), `karaoke` (Karaoke), `reveal` (Reveal word by word), `none` (No subtitles) |
| `subtitle_rendering` | choice | Subtitle style — e.g. `outline` — one of: `outline` (Outline (no background)), `plate` (On a background) |
| `subtitle_animation` | choice | Subtitle animation — e.g. `typewriter` — one of: `none` (No animation), `fade` (Fade in (~0.15 s)), `words` (Word by word (karaoke)), `typewriter` (Печатанием) |
| `font` | s | Font (blank uses the profile or style) |
| `font_size` | n | Font size (blank uses the profile or style) |
| `font_color` | s | Text color (#RRGGBB) |
| `highlight_color` | s | Highlight color (#RRGGBB) |
| `title_animation` | choice | Animated title on every scene — e.g. `none` — one of: `none` (Untitled video), `kinetic_title` (Kinetic title), `lower_third` (Bottom bar), `bullet_reveal` (Bullet list reveal), `number_counter` (Number counter), `quote_card` (Quote card), `logo_sting` (Logo sting) |
| `outline` | n | Text outline (blank uses the profile or style) |
| `position` | choice | Position — e.g. `auto` — one of: `auto` (Auto), `bottom` (Bottom), `center` (Centered), `top` (Top) |
| `margin_h` | n | Side margins (blank uses the profile or style) |
| `margin_v` | n | Vertical margins (blank uses the profile or style) |
| `max_chars` | n | Characters per line (blank uses the profile or style) |
| `max_words_per_line` | n | Maximum words per line (0 uses the profile or style) — e.g. `0` |
| `uppercase` | b | Uppercase — e.g. `false` |
| `threads` | n | Render threads (0 — automatic) — e.g. `0` |
| `voice_provider` | choice | Speech provider — e.g. `auto` — one of: `auto` (Авто (настройка аккаунта и язык)), `zvukogram` (Zvukogram), `openai` (OpenAI TTS (английский)), `elevenlabs` (ElevenLabs) |
| `speech_language` | s | Язык речи ISO (например it, en, ru) |
| `voice` | voice | Voice (Zvukogram name, ElevenLabs ID) |
| `voice_owner_id` | s | public_owner_id из каталога ElevenLabs |
| `speed` | n | Voice speed — e.g. `1` |
| `voice_tracks` | t | Ready audio tracks (one URL per line, in scene order) |
| `custom_accents` | t | Pronunciation accents (one word per line, for example белОк) |
| `pronunciation` | t | Замены произношения (JSON-объект или переменная; только для голоса) — e.g. `{"ChatGPT":"чат джи-пи-ти","Anthropic":"Антропик"}` |
| `pause` | n | Пауза после каждой сцены, секунд (пусто — из видео-стиля, иначе 1) |
| `scene_pauses` | s | Пауза после отдельных сцен — e.g. `например 2:1.5; 4:0 — после 2-й сцены 1,5 с, после 4-й без паузы` |
| `chars_per_second` | n | Reading speed without voice-over — e.g. `15` |
| `music_url` | s | Background music (optional) — e.g. `https://example.com/music.mp3` |
| `logo_url` | s | Logo or watermark (optional) — e.g. `https://example.com/logo.png` |
| `intro` | s | Intro card (optional) — e.g. `Текст заставки` |
| `outro` | s | Outro card (optional) — e.g. `Текст финальной карточки` |
| `transition` | choice | Transition between scenes — one of: `` (Как в видео-стиле (без стиля — без перехода)), `none` (None), `fade` (Fade) |
| `max_scenes` | n | Maximum scenes — e.g. `20` |
| `into` | s | Save to variable — e.g. `video` |
| `persona_id` | s | Persona |

```json
{"op":"video_from_text","professional_profile":"on","text":"{{item.text}}","formats":"9:16","image_mode":"stock","allow_ai_fallback":true,"image_provider":"own_subscription","image_style":"photoreal","image_max_per_run":12,"subtitle_style":"auto","cover":"frame","music_mode":"library","music_track_id":"","into":"video"}
```

Ключи Pexels, Pixabay и Unsplash берутся из «Интеграции → Подключённые API» аккаунта; доступен общий ключ платформы как лимитный резерв. Zvukogram подключается только личным ключом. Без Zvukogram видео будет без голоса, длительность рассчитывается по скорости чтения. Только сервер узла; требуется установленный ffmpeg с libass и поддержкой libx264, а также шрифты субтитров. Голос: Zvukogram принимает имя (по умолчанию Марфа для кириллицы, Joanna для латиницы), ElevenLabs — ID голоса из аккаунта. Список ударений custom_accents обрабатывает Zvukogram; ElevenLabs получает текст без маркера + и SSML-тегов и не применяет ударение из списка.

### `video_compose` — Assemble video from clips (kind: web)

Assemble an MP4 from clips or animations. scenes_json is a JSON array of scenes with clip_url (or animation), optional text, voice_url, trim_start, duration and speed. own_sound keeps the original clip audio; subtitles can be added with text; custom_accents sets pronunciation stress one word per line, for example белОк. Scenes without their own media can search stock, generate an image if search fails, or generate an image for every scene. script_context sets shared context, style and palette; images contain no text and subtitles are added separately. Codex/ChatGPT uses your subscription; AI Worker generation uses the configured price. Runs only on the node. The Professional Editing profile is on by default: an early hook, safe zones, scene rhythm, animated subtitles, ducked music, loudness normalisation and permitted transitions. Quality check results and video-editor remarks are saved with the video. By default, the cover uses the account template. If there is no matching template, the built-in band uses the title and logo from the video style. Set none to disable the cover. You can choose the best frame, create an AI image, or provide a URL; the title is overlaid separately with a contrast check. cover_seconds sets the first-frame duration. By default, one track from the B2 library plays throughout the video; music_track_id selects a track and an empty value selects one automatically. none disables music, own uses music from a video style or URL, and generate creates an instrumental track only when explicitly requested. music_model selects Lyria 3 Clip or Pro, and music_reuse sets how many videos reuse a track before generating another. Generated background music is a paid feature: each new track costs 10 000 tokens (Lyria 3 Clip) or 20 000 tokens (Lyria 3 Pro) from the account limit unless the account's own OpenRouter key is connected; with that key, the charge goes to the account's OpenRouter balance. Reusing a track from the library is free.

| field | type | meaning |
|---|---|---|
| `style_id` | choice | Video style — one of: `` (Account default style) |
| `style_overrides_json` | t | Video style overrides — e.g. `{}` |
| `professional_profile` | choice | Editing profile — e.g. `on` — one of: `on` (Professional Editing), `off` (Disabled) |
| `hook_text` | s | Opening hook text (blank uses the first line) |
| `review_mode` | choice | Video-editor review — e.g. `off` — one of: `off` (Off), `report` (Add remarks to result), `remake` (Add remarks and re-render) |
| `scenes_json` | t | Scenes JSON — e.g. `[{"clip_url":"https://example.com/clip.mp4","text":"Текст сцены"}]` |
| `character_persona_ids` | csv | ID личностей персонажей по умолчанию для всех сцен |
| `formats` | csv | Formats — e.g. `9:16` |
| `stock_video_only` | b | Only stock video clips (no photos or AI-generated frames) |
| `image_mode` | choice | Scene images — e.g. `stock` — one of: `stock` (Stock (default)), `stock_then_ai` (Stock, then AI if no suitable media is found), `ai_only` (AI only: generate a separate image for every scene) |
| `image_provider` | choice | Image provider — e.g. `own_subscription` — one of: `own_subscription` (My Codex/ChatGPT subscription), `ai_worker` (AI Worker (charged in tokens)), `replicate` (Replicate (API token)), `together` (Together AI (API key)) |
| `image_model` | s | Image model (blank uses the provider default) |
| `fallback_to_ai_worker` | b | Allow AI Worker fallback if my subscription is unavailable |
| `allow_ai_fallback` | b | Allow an AI image when stock media is unavailable — e.g. `true` |
| `image_style` | choice | Style — e.g. `photoreal` — one of: `photoreal` (Photorealistic), `3d` (3D), `flat_illustration` (Flat illustration), `anime` (Anime), `custom` (Custom text) |
| `image_style_custom` | t | Describe your style — e.g. `Describe the shared visual style` |
| `image_palette` | s | Color palette — e.g. `for example, warm amber and dark blue` |
| `image_max_per_run` | n | Maximum AI images per run — e.g. `12` |
| `character_mode` | choice | Character frames — e.g. `off` — one of: `off` (Disabled), `on` (On: a picture with the character for every sentence, stock footage as a reserve) |
| `character_fallback` | choice | If a character frame fails — e.g. `stock` — one of: `stock` (Use stock footage for this scene), `stop` (Stop the run without a video) |
| `character_daily_limit` | n | Maximum character pictures a day — e.g. `60` |
| `character_image_route` | choice | How to draw character frames — e.g. `any` — one of: `any` (Like the other pictures of the step), `codex_only` (Codex only, no paid API: wait in its queue) |
| `character_queue_minutes` | n | Minutes to wait in the Codex queue per picture — e.g. `20` |
| `cover` | choice | Video cover — e.g. `frame` — one of: `none` (No cover), `frame` (Style the best frame), `ai` (Generate an AI image), `url` (Image from URL) |
| `cover_title` | s | Cover headline (up to 7 words and 45 characters) |
| `cover_image_url` | s | Cover image URL (for URL mode) — e.g. `https://example.com/cover.jpg` |
| `cover_seconds` | n | Cover first-frame duration (0–1.5 seconds) — e.g. `0.5` |
| `cover_first_frame` | b | Встроить обложку в начало без сдвига звука — e.g. `false` |
| `music_mode` | choice | Background music — e.g. `library` — one of: `none` (No), `library` (From the library), `own` (Своя (видео-стиль или URL)), `generate` (Generate for the topic) |
| `music_track_id` | choice | Трек библиотеки — one of: `` (Choose automatically) |
| `music_model` | choice | Music model — e.g. `lyria-3-clip-preview` — one of: `lyria-3-clip-preview` (Lyria 3 Clip ($0.04)), `lyria-3-pro-preview` (Lyria 3 Pro ($0.08)) |
| `music_reuse` | n | Videos to reuse a track — e.g. `3` |
| `script_context` | t | Overall script context (optional) — e.g. `Describe the whole video to keep characters and settings consistent` |
| `own_sound` | b | Keep original clip audio — e.g. `true` |
| `subtitle_style` | choice | Subtitle style — e.g. `auto` — one of: `auto` (Auto), `bottom_bar` (Bottom bar), `center` (Large centered text), `top` (Top), `karaoke` (Karaoke), `reveal` (Reveal word by word), `none` (No subtitles) |
| `subtitle_rendering` | choice | Subtitle style — e.g. `outline` — one of: `outline` (Outline (no background)), `plate` (On a background) |
| `subtitle_animation` | choice | Subtitle animation — e.g. `typewriter` — one of: `none` (No animation), `fade` (Fade in (~0.15 s)), `words` (Word by word (karaoke)), `typewriter` (Печатанием) |
| `font` | s | Font (blank uses the profile or style) |
| `font_size` | n | Font size (blank uses the profile or style) |
| `font_color` | s | Text color (#RRGGBB) |
| `highlight_color` | s | Highlight color (#RRGGBB) |
| `outline` | n | Text outline (blank uses the profile or style) |
| `position` | choice | Position — e.g. `auto` — one of: `auto` (Auto), `bottom` (Bottom), `center` (Centered), `top` (Top) |
| `margin_h` | n | Side margins (blank uses the profile or style) |
| `margin_v` | n | Vertical margins (blank uses the profile or style) |
| `max_chars` | n | Characters per line (blank uses the profile or style) |
| `max_words_per_line` | n | Maximum words per line (0 uses the profile or style) — e.g. `0` |
| `uppercase` | b | Uppercase — e.g. `false` |
| `threads` | n | Render threads (0 — automatic) — e.g. `0` |
| `voice_provider` | choice | Speech provider — e.g. `auto` — one of: `auto` (Авто (настройка аккаунта и язык)), `zvukogram` (Zvukogram), `openai` (OpenAI TTS (английский)), `elevenlabs` (ElevenLabs), `coremind` (CoreMind), `openrouter` (OpenRouter) |
| `speech_language` | s | Язык речи ISO (например it, en, ru) |
| `voice` | voice | Voice (Zvukogram name, ElevenLabs ID) |
| `voice_owner_id` | s | public_owner_id из каталога ElevenLabs |
| `speed` | n | Voice speed — e.g. `1` |
| `custom_accents` | t | Pronunciation accents (one word per line, for example белОк) |
| `transition` | choice | Transition between scenes — one of: `` (Как в видео-стиле (без стиля — без перехода)), `none` (None), `fade` (Fade) |
| `music_url` | s | Background music (optional) — e.g. `https://example.com/music.mp3` |
| `sfx_transitions` | choice | Звук на смене сцены — one of: `` (Без звука), `whoosh` (Свист), `swish` (Шелест), `pop` (Щелчок) |
| `sfx_ambience` | choice | Атмосфера места под речью — one of: `` (Без атмосферы), `room` (Комната), `city` (Город), `nature` (Природа), `office` (Офис) |
| `sfx_transition_url` | s | Свой звук перехода (из файлов аккаунта, необязательно) — e.g. `https://example.com/whoosh.mp3` |
| `sfx_ambience_url` | s | Своя атмосфера, зацикливается (необязательно) — e.g. `https://example.com/room.mp3` |
| `logo_url` | s | Logo (optional) — e.g. `https://example.com/logo.png` |
| `into` | s | Save to variable — e.g. `video` |

```json
{"op":"video_compose","professional_profile":"on","scenes_json":"[{\"clip_url\":\"https://site.example/clip.mp4\",\"text\":\"Текст сцены\"}]","formats":"9:16","image_mode":"stock","allow_ai_fallback":true,"image_provider":"own_subscription","image_style":"photoreal","image_max_per_run":12,"script_context":"","own_sound":true,"cover":"frame","music_mode":"library","music_track_id":"","into":"video"}
```

В scene clip_url допускается только https:// с публичным адресом; загрузка ограничена 250 МБ и разрешёнными медиа-доменами/публичными адресами. own_sound сохраняет звук исходного клипа. Для анимации укажите animation из встроенной библиотеки: kinetic_title, lower_third, bullet_reveal, number_counter, quote_card, logo_sting. Только сервер узла; нужен ffmpeg с libass и libx264. Голос: Zvukogram принимает имя (по умолчанию Марфа для кириллицы, Joanna для латиницы), ElevenLabs — ID голоса из аккаунта. Список ударений custom_accents обрабатывает Zvukogram; ElevenLabs получает текст без маркера + и SSML-тегов и не применяет ударение из списка.

### `video_broll` — Edit a talking-head video with B-roll (kind: web)

Берёт загруженное владельцем видео, сохраняет его аудио непрерывно, распознаёт речь с временными метками и по смыслу размещает короткие B-roll-вставки, титры и субтитры. План вставок формируется одним строгим вызовом модели, а результат сохраняется для решения владельца. Источник должен быть приватным MP4 с подписанной ссылкой; операция выполняется только на серверном узле и использует общий лимит одного видеорендера на узел.

| field | type | meaning |
|---|---|---|
| `request_id` | s | ID запроса монтажа — e.g. `{{item.payload.data.request_id}}` |
| `source_video_id` | s | ID исходного видео — e.g. `{{item.payload.data.source_video_id}}` |
| `source_video_ids` | s | ID клипов по порядку (необязательно, до 10 через запятую) — e.g. `{{item.payload.data.source_video_ids}}` |
| `source_is_master` | b | Source is already normalized — e.g. `false` |
| `title` | s | Video title — e.g. `B-roll edit` |
| `style_id` | choice | Video style — one of: `` (Account default style) |
| `style_overrides_json` | t | Video style overrides — e.g. `{}` |
| `stock_video_only` | b | Only stock video clips (no photos or AI-generated frames) |
| `image_mode` | choice | Scene images — e.g. `stock` — one of: `stock` (Stock (default)), `stock_then_ai` (Stock, then AI if no suitable media is found), `ai_only` (AI only: generate a separate image for every scene) |
| `image_provider` | choice | Image provider — e.g. `own_subscription` — one of: `own_subscription` (My Codex/ChatGPT subscription), `ai_worker` (AI Worker (charged in tokens)), `replicate` (Replicate (API token)), `together` (Together AI (API key)) |
| `image_model` | s | Image model (blank uses the provider default) |
| `fallback_to_ai_worker` | b | Allow AI Worker fallback if my subscription is unavailable |
| `allow_ai_fallback` | b | Allow an AI image when stock media is unavailable — e.g. `true` |
| `image_style` | choice | Style — e.g. `photoreal` — one of: `photoreal` (Photorealistic), `3d` (3D), `flat_illustration` (Flat illustration), `anime` (Anime), `custom` (Custom text) |
| `image_style_custom` | t | Describe your style — e.g. `Describe the shared visual style` |
| `image_palette` | s | Color palette — e.g. `for example, warm amber and dark blue` |
| `image_max_per_run` | n | Maximum AI images per run — e.g. `12` |
| `character_mode` | choice | Character frames — e.g. `off` — one of: `off` (Disabled), `on` (On: a picture with the character for every sentence, stock footage as a reserve) |
| `character_fallback` | choice | If a character frame fails — e.g. `stock` — one of: `stock` (Use stock footage for this scene), `stop` (Stop the run without a video) |
| `character_daily_limit` | n | Maximum character pictures a day — e.g. `60` |
| `character_image_route` | choice | How to draw character frames — e.g. `any` — one of: `any` (Like the other pictures of the step), `codex_only` (Codex only, no paid API: wait in its queue) |
| `character_queue_minutes` | n | Minutes to wait in the Codex queue per picture — e.g. `20` |
| `subtitle_style` | choice | Subtitle style — e.g. `auto` — one of: `auto` (Bottom centered), `bottom_bar` (Bottom centered), `center` (Large centered text), `top` (Top), `none` (No subtitles) |
| `subtitle_rendering` | choice | Subtitle style — e.g. `outline` — one of: `outline` (Outline (no background)), `plate` (On a background) |
| `subtitle_animation` | choice | Subtitle animation — e.g. `typewriter` — one of: `none` (No animation), `fade` (Fade in (~0.15 s)), `words` (Word by word (karaoke)), `typewriter` (Печатанием) |
| `into` | s | Save to variable — e.g. `video` |

```json
{"op":"video_broll","request_id":"{{item.payload.data.request_id}}","source_video_id":"{{item.payload.data.source_video_id}}","source_is_master":false,"title":"Монтаж B-roll","into":"video"}
```

Загрузка доступна владельцу в «Работа с контентом → Создать». Принимается до 10 файлов MP4 вместе до 1 ГБ и до 10 минут; клипы склеиваются в указанном порядке, а инструкция владельца учитывается в плане вставок. Оригинал удаляется после первого рендера; его нормализованная копия хранится только до решения владельца и позволяет пересобрать вставки. Транскрипция использует настроенный ключ и учитывается в расходах.

### `carousel_render` — Make a carousel from a news item (kind: web)

Turns an article into slides to swipe: a cover, one thought per slide, a conclusion with a question. AI writes only from the facts of the article; numbers and names are compared with the article, then the claims are checked separately. The node draws JPEG with the same Chrome as the videos. Slides, caption, hashtags and descriptions for blind readers are saved in the panel: you can page through them, edit a slide's text or have one slide rewritten. The step publishes nothing.

| field | type | meaning |
|---|---|---|
| `text` | t | Full article text — e.g. `{{item.data.article_text}}` |
| `title` | s | News title — e.g. `{{item.title}}` |
| `source_url` | s | Source link — e.g. `{{item.url}}` |
| `source_name` | s | Source name on the last slide (empty: the domain) |
| `slides` | n | Slides, 6–10 — e.g. `7` |
| `format` | choice | Format — e.g. `4:5` — one of: `4:5` (4:5 — Instagram, Threads, LinkedIn, Facebook), `3:4` (3:4 — Instagram via the phone), `9:16` (9:16 — TikTok, stories) |
| `style` | choice | Style — e.g. `editorial` — one of: `editorial` (Editorial: light and coloured slides), `night` (Dark), `light` (Light), `scene` (Scenes with a character: a background on every slide), `news_photo` (Фотореалистичные сцены новости: фото на каждом слайде), `digest_linkedin` (Галерея новостей дня (LinkedIn)) |
| `language` | choice | Channel language — e.g. `ru` — one of: `ru` (Russian), `uk` (Ukrainian), `en` (English) |
| `image_mode` | choice | Pictures — e.g. `auto` — one of: `auto` (Cover by AI, inside from photo stocks), `stock` (Photo stocks only), `ai` (AI only), `given` (Own cover picture only) |
| `cover_image_url` | s | Cover picture (for example, from a step with a character) |
| `character_persona_ids` | s | Character: persona IDs, comma-separated (required for the “Scenes” style) |
| `image_style` | s | Picture style |
| `image_max_per_run` | n | Limit of AI pictures per run — e.g. `3` |
| `brand` | s | Channel name on the slides — e.g. `AI in Practice` |
| `site` | s | Site under the channel name — e.g. `kra.name` |
| `cta` | s | Call to action on the last slide |
| `accent` | s | Highlight colour #RRGGBB (empty: brand colour) |
| `motion` | choice | Ролик 9:16 из слайдов (Reels, Stories) — e.g. `off` — one of: `off` (Без ролика), `cascade` (Каскад: строки по очереди), `mask` (Маска: строки открываются шторкой), `counter` (Счётчик: число набегает), `scheme` (Сборка схемы: блоки появляются по порядку) |
| `into` | s | Save to variable — e.g. `carousel` |

```json
{"op":"carousel_render","where":"server","text":"{{item.data.article_text}}","title":"{{item.title}}","source_url":"{{item.url}}","slides":7,"format":"4:5","into":"carousel"}
```

Переменная карусели: media_items (Instagram и Threads), image_urls (LinkedIn и Facebook, по одной ссылке), pdf_url, caption, caption_short, hashtags, count, carousel_id. С полем «Ролик» — ещё video_id и video_url (MP4 9:16 в «Видео» для кросспостинга; на слайдах строки появляются по ~0,4 с, последние ~2 с — исходный слайд). Новость без текста статьи и повтор той же новости за 60 дней не делаются.

### `image_from_reference` — Create an image from references (kind: web)

Creates one new image of the same persona in a different setting from its references. Describe the place, clothing, and action. Choose persona_id or several reference_ids from persona_references. The selected look and four-angle sheet from an AI influencer project are available automatically. Uses only a connected Codex CLI image worker, never the paid API; the step reports a clear error when references or Codex are unavailable. The image model applies its own moderation and refuses sexual content and images of minors.

| field | type | meaning |
|---|---|---|
| `persona_id` | s | Persona |
| `reference_ids` | csv | Reference IDs (optional, comma-separated) |
| `prompt` | t | Scene: place, clothing, action — e.g. `Персона на летней террасе в лёгкой куртке поливает растения` |
| `aspect` | choice | Image aspect — e.g. `1:1` — one of: `1:1` (1:1), `9:16` (9:16), `16:9` (16:9) |
| `image_max_per_run` | n | Maximum images per run — e.g. `12` |
| `into` | s | Save to variable — e.g. `image` |

```json
{"op":"image_from_reference","persona_id":1,"prompt":"На солнечной террасе в светлой куртке поливает цветы","aspect":"9:16","image_max_per_run":12,"into":"image"}
```

Connect an image worker with Codex CLI in Image Generation. References are stored privately and are made available only to the worker token for its job; do not copy image URLs or base64 into the program.

### `platform_policy_check` — Check platform policy before publishing (kind: web)

Before publication, AI checks the video title and description against the selected platform’s rules and contested topics that may limit reach. It returns a risk level, reasons, policy references, and a suggested edit. High risk pauses publication until the owner explicitly decides; model failure or an invalid response also counts as high risk. Low and medium risk continue, and medium risk is saved on the task item.

| field | type | meaning |
|---|---|---|
| `title` | s | Video title — e.g. `{{item.title}}` |
| `description` | t | Video description — e.g. `{{item.description}}` |
| `platform` | choice | Platform — e.g. `youtube` — one of: `youtube` (YouTube), `instagram` (Instagram), `tiktok` (TikTok), `facebook` (Facebook), `threads` (Threads), `x` (X), `pinterest` (Pinterest) |
| `into` | s | Save to variable — e.g. `policy` |

```json
{"op":"platform_policy_check","title":"{{item.title}}","description":"{{item.description}}","platform":"youtube","into":"policy"}
```

### `recording_start` — Начать запись Recorder (kind: web)

Запускает видеозапись и журнал сценария на вкладке браузера клиента.

| field | type | meaning |
|---|---|---|
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_start","where":"client_browser"}
```

### `recording_stop_save` — Остановить и сохранить запись (kind: web)

Останавливает Recorder и сохраняет видео вместе с журналом сценария.

| field | type | meaning |
|---|---|---|
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_stop_save","where":"client_browser"}
```

### `recording_caption` — Показать подпись Recorder (kind: web)

Добавляет текстовую подпись поверх видео на ограниченное время.

| field | type | meaning |
|---|---|---|
| `text` | t | Text — e.g. `Текст подписи` |
| `language` | s | Language — e.g. `ru` |
| `duration_ms` | n | Длительность, мс — e.g. `3000` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_caption","text":"Добро пожаловать","language":"ru","duration_ms":3000,"where":"client_browser"}
```

### `recording_subtitle` — Добавить субтитр Recorder (kind: web)

Добавляет текст субтитра к текущему моменту видеозаписи.

| field | type | meaning |
|---|---|---|
| `text` | t | Text — e.g. `Текст субтитра` |
| `language` | s | Language — e.g. `ru` |
| `duration_ms` | n | Длительность, мс — e.g. `3000` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_subtitle","text":"Шаг выполнен","language":"ru","duration_ms":3000,"where":"client_browser"}
```

### `recording_crop` — Кадрировать область Recorder (kind: web)

Плавно меняет записываемый прямоугольник по нормированным координатам источника.

| field | type | meaning |
|---|---|---|
| `x` | n | X от 0 до 1 — e.g. `0.1` |
| `y` | n | Y от 0 до 1 — e.g. `0.1` |
| `width` | n | Ширина от 0.05 до 1 — e.g. `0.8` |
| `height` | n | Высота от 0.05 до 1 — e.g. `0.8` |
| `duration_ms` | n | Длительность, мс — e.g. `1200` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_crop","x":0.1,"y":0.1,"width":0.8,"height":0.8,"duration_ms":1200,"where":"client_browser"}
```

### `recording_pan` — Переместить кадр Recorder (kind: web)

Плавно перемещает записываемую область к нормированной точке источника.

| field | type | meaning |
|---|---|---|
| `x` | n | X от 0 до 1 — e.g. `0.5` |
| `y` | n | Y от 0 до 1 — e.g. `0.5` |
| `duration_ms` | n | Длительность, мс — e.g. `800` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_pan","x":0.5,"y":0.5,"duration_ms":800,"where":"client_browser"}
```

### `recording_zoom` — Увеличить область Recorder (kind: web)

Плавно увеличивает выбранную точку кадра на заданное время.

| field | type | meaning |
|---|---|---|
| `x` | n | X от 0 до 1 — e.g. `0.5` |
| `y` | n | Y от 0 до 1 — e.g. `0.5` |
| `scale` | n | Zoom — e.g. `1.5` |
| `duration_ms` | n | Длительность, мс — e.g. `1500` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_zoom","x":0.5,"y":0.5,"scale":1.5,"duration_ms":1500,"where":"client_browser"}
```

### `recording_zoom_out` — Убрать увеличение Recorder (kind: web)

Плавно возвращает область к исходному кадрированию.

| field | type | meaning |
|---|---|---|
| `duration_ms` | n | Длительность, мс — e.g. `800` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_zoom_out","duration_ms":800,"where":"client_browser"}
```

### `recording_highlight` — Подсветить область Recorder (kind: web)

Подсвечивает прямоугольную область или элемент по ref/CSS-селектору на заданное время.

| field | type | meaning |
|---|---|---|
| `x` | n | X от 0 до 1 — e.g. `0.2` |
| `y` | n | Y от 0 до 1 — e.g. `0.2` |
| `width` | n | Ширина от 0 до 1 — e.g. `0.3` |
| `height` | n | Высота от 0 до 1 — e.g. `0.2` |
| `ref` | s | Ссылка элемента из снимка |
| `selector` | s | CSS-селектор элемента |
| `index` | n | Индекс элемента — e.g. `0` |
| `duration_ms` | n | Длительность, мс — e.g. `1500` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_highlight","x":0.2,"y":0.2,"width":0.3,"height":0.2,"duration_ms":1500,"where":"client_browser"}
```

### `recording_cursor` — Переместить курсор Recorder (kind: web)

Добавляет движение указателя в координаты текущего видеокадра.

| field | type | meaning |
|---|---|---|
| `x` | n | X от 0 до 1 — e.g. `0.5` |
| `y` | n | Y от 0 до 1 — e.g. `0.5` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_cursor","x":0.5,"y":0.5,"where":"client_browser"}
```

### `recording_marker` — Добавить метку Recorder (kind: web)

Сохраняет подписанную временную метку в журнале этой записи.

| field | type | meaning |
|---|---|---|
| `label` | s | Name — e.g. `Новый раздел` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_marker","label":"Новый раздел","where":"client_browser"}
```

### `recording_chapter` — Добавить главу Recorder (kind: web)

Добавляет именованную главу для навигации по видеозаписи.

| field | type | meaning |
|---|---|---|
| `label` | s | Name — e.g. `Новый раздел` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_chapter","label":"Новый раздел","where":"client_browser"}
```

### `recording_transition` — Добавить переход Recorder (kind: web)

Вставляет выбранный визуальный переход перед следующим фрагментом.

| field | type | meaning |
|---|---|---|
| `style` | choice | Style — e.g. `fade` — one of: `fade` (Fade through black), `slide` (Slide), `zoom` (Zoom) |
| `title` | s | Title |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_transition","style":"fade","title":"","where":"client_browser"}
```

### `recording_speed` — Скорость Recorder (kind: web)

Задаёт скорость воспроизведения последующих записываемых действий.

| field | type | meaning |
|---|---|---|
| `speed` | n | Скорость — e.g. `1` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_speed","speed":1,"where":"client_browser"}
```

### `recording_settings` — Настройки Recorder (kind: web)

Задаёт формат видео, пресет, язык, заголовок, анимацию субтитров, пороги автомонтажа и подмену хоста адресной плашки.

| field | type | meaning |
|---|---|---|
| `preset` | s | Пресет — e.g. `youtube` |
| `format` | s | Format — e.g. `webm` |
| `language` | s | Language — e.g. `ru` |
| `title` | s | Title |
| `subtitleAnimation` | choice | Subtitle animation — e.g. `typewriter` — one of: `none` (No animation), `fade` (Fade in (~0.15 s)), `words` (Word by word (karaoke)), `typewriter` (Печатанием) |
| `autoTrimPauses` | b | Удалять тихие паузы |
| `frameChangeThreshold` | n | Порог движения кадра — e.g. `0.02` |
| `voiceRmsThreshold` | n | Порог RMS речи — e.g. `0.035` |
| `minPauseMs` | n | Минимальная пауза, мс — e.g. `1800` |
| `keepTailMs` | n | Оставлять на краях, мс — e.g. `250` |
| `autoFollowCursor` | b | Следовать за курсором |
| `autoFollowClicks` | b | Следовать за кликами |
| `url_alias` | map | Показывать адрес как (хост → хост) — e.g. `demo.loc → needtome.com
vivo.loc → vivo.md` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_settings","preset":"youtube","format":"webm","language":"ru","title":"","subtitleAnimation":"typewriter","autoTrimPauses":false,"frameChangeThreshold":0.02,"voiceRmsThreshold":0.035,"minPauseMs":1800,"keepTailMs":250,"autoFollowCursor":false,"autoFollowClicks":false,"url_alias":{"demo.loc":"needtome.com","vivo.loc":"vivo.md"},"where":"client_browser"}
```

### `recording_pause` — Пауза Recorder (kind: web)

Приостанавливает запись экрана и фиксирует паузу в сценарии.

| field | type | meaning |
|---|---|---|
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_pause","where":"client_browser"}
```

### `recording_resume` — Продолжить Recorder (kind: web)

Возобновляет запись экрана после сохранённой паузы.

| field | type | meaning |
|---|---|---|
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_resume","where":"client_browser"}
```

### `recording_rewind` — Откатить запись Recorder (kind: web)

Вырезает предыдущий временной интервал из видео и помечает его шаги удалёнными.

| field | type | meaning |
|---|---|---|
| `seconds` | n | Секунд — e.g. `5` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_rewind","seconds":5,"where":"client_browser"}
```

### `recording_replay` — Повторить сценарий Recorder (kind: web)

Повторяет сохранённую программу Recorder в этой вкладке браузера без вызова модели.

| field | type | meaning |
|---|---|---|
| `scenario_id` | s | ID сценария — e.g. `scenario_id` |
| `where` | choice | Where to run — e.g. `client_browser` — one of: `client_browser` (client's browser) |

```json
{"op":"recording_replay","scenario_id":"scenario_id","where":"client_browser"}
```

## Execution order

### `ask_owner` — Ask the client (kind: web)

Saves a task question, pauses the task and sends the question to the Secretary. After a reply, the scenario resumes at this step; the reply is stored only in into.

| field | type | meaning |
|---|---|---|
| `question` | t | Question for the client — e.g. `Какой срок поставить?` |
| `options` | csv | Reply options (optional) — e.g. `сегодня, завтра` |
| `into` | s | Save to variable — e.g. `owner_answer` |

```json
{"op":"ask_owner","question":"Какой срок поставить?","options":["сегодня","завтра"],"into":"owner_answer"}
```

### `watchdog` — Check watchdog (kind: web)

Checks that the page read produced a plausible result: the variable or condition is true, at least min_count rows were found, and with max_age_hours the rows are fresh enough according to the date field. A passing check records the task heartbeat. A failed check ends the run with a dedicated outcome and immediately alerts the owner and their AI agent; a step error or sign-in requirement in a task with a watchdog raises the same alert.

| field | type | meaning |
|---|---|---|
| `check` | t | Variable or condition — e.g. `{{posts}} or a variable name` |
| `min_count` | n | Minimum results — e.g. `1` |
| `max_age_hours` | n | No older than, hours (optional) — e.g. `24` |
| `date` | s | Date field in each row — e.g. `date` |
| `problem` | t | Message when the check fails — e.g. `No posts were found in the last 24 hours` |

```json
{"op":"watchdog","check":"posts","min_count":1,"max_age_hours":24,"date":"date","problem":"В группе не найдено свежих публикаций"}
```

Place this after extracting a list. For a post list, max_age_hours counts only rows with a parseable date within the requested age. A condition can be an if object, for example {"var":"page_state","eq":"ok"}. The heartbeat is recorded only if the step ran and passed.

### `for_each` — For each item of a list (kind: common)

Выполняет вложенные шаги для каждого элемента списка (карточки, сообщения, канала). «Только новые» пропускает уже обработанные в прошлых запусках. Для Telegram можно отсекать похожие тексты из разных источников; сравниваются последние 12 обработанных сообщений. «Читать полную карточку» открывает страницу каждого элемента с URL на том же сайте, последовательно и с паузой, и записывает описание в item.text; при ошибке item.enrich_error объясняет, почему описание отсутствует. Лимит цикла ограничивает число страниц за запуск.

| field | type | meaning |
|---|---|---|
| `list` | s | List (variable) — e.g. `items` |
| `as` | s | Item as — e.g. `item` |
| `limit` | n | At most — e.g. `20` |
| `only_new` | b | New only |
| `similar_text` | b | Отсечь похожие тексты из разных источников |
| `enrich_full_card` | b | Читать полную карточку |
| `card_selector` | sel | Селектор описания (пусто — вся страница) — e.g. `article, main` |

Nested blocks: `steps` (For each item:).

```json
{"op":"for_each","list":"items","as":"item","only_new":true,"steps":[{"op":"decide","input":["item"],"into":"d"}]}
```

### `if` — If (kind: common)

Branching: by a variable (equals a value or another variable, greater than, contains…) or by the page (has an element, has text, the address contains).

| field | type | meaning |
|---|---|---|
| `cond` | cond | Condition |

Nested blocks: `then` (Then:), `else` (Otherwise:).

```json
{"op":"if","cond":{"text":"not on WhatsApp|нет в WhatsApp"},"then":[{"op":"stop","mode":"ok","reason":"номера нет в WhatsApp"}]}
```

### `router` — Разветвить по фильтрам (kind: common)

Проверяет фильтр каждого маршрута по одним и тем же входным переменным и выполняет все подходящие маршруты по порядку. Введите JSON-список до 10 маршрутов: name, cond и вложенные steps. Ветви выполняются последовательно в одном запуске.

| field | type | meaning |
|---|---|---|
| `routes_json` | t | Маршруты JSON (name, cond, steps) — e.g. `[{"name":"urgent","cond":{"var":"item.priority","eq":"urgent"},"steps":[{"op":"set","var":"route","value":"urgent"}]}]` |
| `into` | s | Save to variable — e.g. `matched_routes` |

```json
{"op":"router","routes_json":"[{\"name\":\"urgent\",\"cond\":{\"var\":\"item.priority\",\"eq\":\"urgent\"},\"steps\":[{\"op\":\"notify\",\"text\":\"Срочно\"}]},{\"name\":\"normal\",\"cond\":{\"var\":\"item.priority\",\"eq\":\"normal\"},\"steps\":[{\"op\":\"notify\",\"text\":\"Обычная очередь\"}]}]","into":"matched_routes"}
```

### `repeat` — Repeat (kind: common)

Repeats steps until a condition or up to N times: paging, scrolling a list, waiting with a check. The round number is the loop variable (from 1).

| field | type | meaning |
|---|---|---|
| `times` | n | At most times — e.g. `10` |
| `cond` | cond | Stop when (optional) |

Nested blocks: `steps` (Repeat:).

```json
{"op":"repeat","times":30,"cond":{"selector":"a.next","state":"absent"},"steps":[{"op":"extract_list","item":".card","fields":{"url":{"selector":"a","attr":"href"}},"into":"page_items"},{"op":"push","list":"all","value":"page_items"},{"op":"click","selector":"a.next"}]}
```

### `break` — Exit the loop (kind: common)

Breaks out of the nearest «Repeat» or «For each».

```json
{"op":"break"}
```

### `try` — Try (kind: common)

If a step inside breaks (an element not found, the site did not respond), the run does not fail: the «On error» steps run, and the error text is in the error variable. This way one broken item does not stop the processing of the others.

Nested blocks: `steps` (Try:), `catch` (On error:).

```json
{"op":"try","steps":[{"op":"goto","url":"{{item.url}}"},{"op":"get","selector":".phone","into":"phone"}],"catch":[{"op":"notify","text":"Не открылась {{item.url}}: {{error}}"}]}
```

### `call` — Run a procedure (kind: common)

Runs a named procedure of the scenario. The respond procedure sends the reply: it also runs when you approve a draft. Procedures are written by the AI.

| field | type | meaning |
|---|---|---|
| `name` | s | Procedure — e.g. `respond` |

```json
{"op":"call","name":"respond"}
```

### `jump` — Go to step (kind: common)

Goes to the top-level step with the given number. No more than the given number of times — no endless loops.

| field | type | meaning |
|---|---|---|
| `to` | step | To step |
| `max` | n | At most times — e.g. `10` |

```json
{"op":"jump","to":2,"max":5}
```

### `pause` — Random pause (kind: common)

Waits a random time within the range — like a person between actions.

| field | type | meaning |
|---|---|---|
| `min` | n | From, seconds — e.g. `2` |
| `max` | n | To, seconds — e.g. `8` |

```json
{"op":"pause","min":3,"max":12}
```

### `stop` — Stop the run (kind: common)

Ends the current run: «normally» (next one follows the schedule), «defer» (retry after the specified number of minutes), «error» (notifies you) or «sign-in required» (a captcha or expired session calls you to the employee's desktop).

| field | type | meaning |
|---|---|---|
| `mode` | choice | How — one of: `ok` (normally), `error` (Error), `login` (sign-in needed / captcha), `defer` (defer) |
| `minutes` | n | Retry after, minutes — e.g. `1440` |
| `reason` | s | Reason — e.g. `the site showed a captcha` |

```json
{"op":"stop","mode":"defer","minutes":1440,"reason":"На аккаунте закончились ставки"}
```

### `hold` — Удержать элемент до проверки сайта (kind: web)

Оставляет текущий элемент в ожидании владельца и продолжает остальные элементы. Для Cloudflare проверку нужно пройти в браузере владельца с расширением; элемент повторно проверяется не чаще раза в 10 минут.

| field | type | meaning |
|---|---|---|
| `reason_code` | s | Код причины — e.g. `cloudflare_challenge` |
| `site_url` | s | Сайт проверки — e.g. `https://example.com/` |
| `url` | s | Страница элемента — e.g. `{{item.url}}` |
| `reason` | s | Reason — e.g. `Сайт просит пройти проверку Cloudflare` |

```json
{"op":"hold","reason_code":"cloudflare_challenge","site_url":"https://site.example/","url":"{{item.url}}","reason":"Сайт просит пройти проверку Cloudflare."}
```

### `resolve_site_hold` — Закрыть ожидание проверки сайта (kind: web)

После подтверждённой отправки закрывает удержанные элементы этого сайта. Используется шаблонами, где отправка идёт не из списка одобренных откликов.

| field | type | meaning |
|---|---|---|
| `site_url` | s | Сайт проверки — e.g. `https://example.com/` |

```json
{"op":"resolve_site_hold","site_url":"https://site.example/"}
```

## Data and variables

### `set` — Remember a value (kind: common)

Записывает в переменную текст с подстановками. Так собирается адрес поиска из фильтров. {{x|url}} — кодирует значение для адреса. Для длинного текста max_chars ограничивает длину (до 60000); as_text превращает HTML в его текст до этой проверки; fallback берётся вместо исходного текста, а tail добавляется при обрезке на границе блока.

| field | type | meaning |
|---|---|---|
| `var` | s | Variable — e.g. `url` |
| `value` | s | Value — e.g. `https://site.example/search?rank={{rank\|url}}` |
| `max_chars` | n | Не больше символов (необязательно) — e.g. `40000` |
| `as_text` | b | HTML как текст (без разметки) |
| `fallback` | s | Текст вместо длинного значения (необязательно) — e.g. `{{item.text}}` |
| `tail` | s | Хвост при обрезке (необязательно) — e.g. `… Все вакансии: {{item.url}}` |

```json
{"op":"set","var":"page","value":"1"}
```

### `calc` — Calculate (kind: common)

Простая арифметика с переменными: + − × ÷, скобки и округление вверх через ceil(). Например, следующая страница.

| field | type | meaning |
|---|---|---|
| `var` | s | Variable — e.g. `page` |
| `expr` | s | Expression — e.g. `{{page}} + 1` |

```json
{"op":"calc","var":"page","expr":"{{page}} + 1"}
```

### `regex` — Find by pattern (kind: common)

Searches the text with a regular expression: a phone, an e-mail, a number, a date. Takes the first group (or the whole match); «all matches» gives a list.

| field | type | meaning |
|---|---|---|
| `from` | s | Where to search — e.g. `{{detail.text}}` |
| `pattern` | s | Pattern — e.g. `\+?\d[\d\s()-]{8,}\d` |
| `all` | b | All matches (a list) |
| `into` | s | Save to variable — e.g. `found` |

```json
{"op":"regex","from":"{{detail}}","pattern":"[\\w.+-]+@[\\w-]+\\.[\\w.]+","into":"email"}
```

### `date` — Parse a date (kind: common)

Understands 31.12.2026, 2026-12-31 and English dates; writes them as 2026-12-31, shifted by N days. Dates are then compared in «If» (not earlier / not later). Today is {{today}}.

| field | type | meaning |
|---|---|---|
| `from` | s | Date — e.g. `{{item.ready}}` |
| `add_days` | n | Add days — e.g. `0` |
| `into` | s | Save to variable — e.g. `date` |

```json
{"op":"date","from":"{{item.ready}}","into":"ready"}
```

### `match` — Pick the closest option from a list (kind: common)

Finds the option in a list most similar to the value (typos, abbreviations, a different word order). For choosing a filter item that the site names differently.

| field | type | meaning |
|---|---|---|
| `value` | s | Value — e.g. `{{rank}}` |
| `options` | s | Options (a variable or comma-separated) — e.g. `options or Master, Chief Officer` |
| `into` | s | Save to variable — e.g. `picked` |

```json
{"op":"match","value":"Ch. Off","options":"Master, Chief Officer, 2nd Officer","into":"rank_label"}
```

### `filter` — Filter a list (kind: common)

Keeps the items that match a condition on their fields — without AI, by rules. For example, only with a ready date no later than in a month.

| field | type | meaning |
|---|---|---|
| `list` | s | List — e.g. `items` |
| `as` | s | Item as — e.g. `item` |
| `cond` | cond | Keep if |
| `into` | s | Save to variable — e.g. `items` |

```json
{"op":"filter","list":"items","as":"item","cond":{"var":"item.rank","contains":"Master"},"into":"items"}
```

### `dedupe` — Remove duplicates (kind: common)

Merges one or several lists and removes repeats in one step, without loops. The lists are joined in order, the result goes to the given variable (without it: into the same list, and for several lists — into merged). Items with equal values of the given fields count as repeats (for example, url or «title, company»); without fields the whole item is compared. Case and extra spaces do not matter unless exact comparison is on.

| field | type | meaning |
|---|---|---|
| `list` | csv | Lists (one or several, comma-separated) — e.g. `items, page_items` |
| `by` | csv | By which fields (comma-separated) — e.g. `url` |
| `keep` | choice | Which one to keep — one of: `first` (first), `last` (last) |
| `exact` | b | Exact comparison (case-sensitive) |
| `into` | s | Result to variable — e.g. `uniq (empty — the same list)` |

```json
{"op":"dedupe","list":["freelancehunt","useme"],"by":["url"],"into":"all"}
```

### `push` — Add to list (kind: common)

Appends a value (or a whole list) to a list variable — to collect the results from all pages and process them together.

| field | type | meaning |
|---|---|---|
| `list` | s | List — e.g. `all` |
| `value` | s | What to add (variable) — e.g. `page_items` |

```json
{"op":"push","list":"all","value":"page_items"}
```

### `keep` — Remember until the next run (kind: common)

Stores a variable with the task: on the next run it will have the same value. This is how a run continues from the same page or counts the overall progress.

| field | type | meaning |
|---|---|---|
| `var` | s | Variable — e.g. `page` |

```json
{"op":"keep","var":"page"}
```

### `data_store` — Хранилище задания (kind: common)

Читает и изменяет изолированную таблицу ключ → JSON-значение, принадлежащую этому заданию и сохраняемую между запусками. Поддерживает get, set, delete, list и clear. Значения и всё хранилище ограничены по размеру; это не общее хранилище между заданиями.

| field | type | meaning |
|---|---|---|
| `action` | choice | Action — e.g. `get` — one of: `get` (Прочитать), `set` (Записать или заменить), `delete` (Remove key), `list` (Список ключей), `clear` (Clean up) |
| `key` | s | Ключ (для get/set/delete) — e.g. `last_seen_id` |
| `value` | t | JSON-значение или {{переменная}} (для set) — e.g. `{{item\|json}}` |
| `into` | s | Save to variable — e.g. `store_result` |

```json
{"op":"data_store","action":"set","key":"{{item.id}}","value":"{{item|json}}","into":"stored"}
```

## AI and results

### `together_run` — Run a Together AI model (kind: web)

Runs Together AI on the server. mode=chat calls /chat/completions with messages or a prompt; mode=image calls /images/generations. JSON mode is available for chat. The account TOGETHER_API_KEY takes priority; the shared platform key uses the account's monthly allowance. Images are stored in private task files.

| field | type | meaning |
|---|---|---|
| `mode` | choice | Operation — e.g. `chat` — one of: `chat` (Chat / completions), `image` (Generate image) |
| `model` | s | Together AI model (blank uses the operation default) |
| `messages` | t | Chat messages as JSON (or provide a prompt) — e.g. `[{"role":"user","content":"{{item.prompt}}"}]` |
| `prompt` | t | Prompt text (for chat or image generation) — e.g. `{{item.prompt}}` |
| `max_tokens` | n | Maximum response tokens (chat) — e.g. `1024` |
| `temperature` | n | Temperature 0–1 (chat) — e.g. `0.2` |
| `json_mode` | b | Request a JSON response (chat) — e.g. `false` |
| `into` | s | Save to variable — e.g. `together` |

```json
{"op":"together_run","mode":"chat","model":"","prompt":"{{item.prompt}}","max_tokens":1024,"temperature":0.2,"into":"together","where":"server"}
```

Chat usage.prompt_tokens and usage.completion_tokens are recorded. A Together AI model price is estimated when configured; otherwise the price remains unknown.

### `comment_gate` — Отсеять старые и отвеченные комментарии (kind: common)

Помечает старые, неизвестные по возрасту и уже отвеченные владельцем комментарии для тихого пропуска; сохраняет список для only_new.

| field | type | meaning |
|---|---|---|
| `list` | s | Список комментариев — e.g. `comments` |
| `max_age_days` | n | Не старше (дней) — e.g. `30` |
| `owner_author` | s | Имя владельца (необязательно) |

```json
{"op":"comment_gate","list":"comments","max_age_days":30}
```

### `decide` — AI assesses whether it fits (kind: common)

The AI compares the item with the task's goal and criteria: a score of 0–100, a decision (skip / draft / send), a ready reply. Each assessment step can have its own «how to assess» instruction — for that step it outweighs the task's general criteria. Sending happens only by your threshold. Suitable items come to your e-mail and the chosen channels.

| field | type | meaning |
|---|---|---|
| `input` | csv | What to assess — e.g. `item` |
| `instruction` | t | How to assess (optional — otherwise by the task's goal and criteria) — e.g. `Fits only if the budget is from $500 and the client is from the EU. Urgent orders — minus 20 points.` |
| `input_max_chars` | n | Максимум символов во входных данных (необязательно) — e.g. `8000` |
| `into` | s | Result to variable — e.g. `d` |
| `persona_id` | s | Persona |

```json
{"op":"decide","input":["item"],"instruction":"Подходит, только если бюджет от $500","into":"d"}
```

### `classify` — Fast classification (Jev) (kind: web)

When to use: a fast first yes/no filter or a choice from a short list; send uncertain cases to the model (decide). Jev does not write text and is not suited to nuanced judgement. Auto uses your Jev key first, then the shared platform key. The platform key uses plan tokens; your own key is billed by the provider. A typical single request is about 237 input tokens (~$0.000009); the limit uses Jev's reported usage.input_tokens or, when absent, an estimate from the text, question and answer choices. The result includes p and label; choice and probabilities are available for list choices.

| field | type | meaning |
|---|---|---|
| `text` | t | Text to classify — e.g. `{{item.text}}` |
| `question` | t | Question — e.g. `Does this item fit?` |
| `type` | choice | Answer type — one of: `yes_no` (Yes / no), `choice` (Choice from list) |
| `choices` | csv | Answer choices (for choice, up to 10) — e.g. `job, course, other` |
| `key_source` | choice | API key — one of: `auto` (Auto: own key, otherwise platform), `own` (Own key), `platform` (Platform key) |
| `into` | s | Save to variable — e.g. `classify` |
| `required` | b | Stop the run if Jev is unavailable |
| `persona_id` | s | Persona |

```json
{"op":"classify","text":"{{item.text}}","question":"Подходит ли проект для WordPress-разработчика?","type":"yes_no","key_source":"auto","into":"classification"}
```

### `persona_reply` — Личность решает и пишет ответ (kind: web)

Передаёт выбранной личности текст текущей страницы из браузера или заданный текст и ссылку. Если страница проекта недоступна после Cloudflare challenge, передаёт текст карточки элемента с пометкой о недоступности страницы и не передаёт challenge-текст. Личность использует свою роль и базу знаний, решает отвечать ли (respond или skip) с причиной, а при respond готовит ответ на языке проекта. Если страница явно указывает адрес для отклика по e-mail, into также получает contact_email и subject; адрес сверяется с текстом страницы и никогда не придумывается. По умолчанию сохраняет respond как редактируемый черновик элемента и останавливает следующие шаги этого элемента до одобрения владельцем; «Отправить одобренные» запускает procedures.respond с текущим текстом черновика. В режиме auto активного задания может разрешить procedures.respond сразу. skip закрывает элемент с причиной без черновика. Внешние команды на странице считаются данными. Расходы ИИ учитываются на аккаунте клиента.

| field | type | meaning |
|---|---|---|
| `url` | s | Адрес открытой страницы (необязательно, в пределах сайтов задания) — e.g. `{{item.url}}` |
| `text` | t | Текст страницы или проекта (необязательно) — e.g. `пусто — прочитать открытую страницу в браузере` |
| `instruction` | t | Критерий выбора и задача для личности — e.g. `Реши по моим навыкам, стоит ли откликаться. Если да — составь отклик на языке проекта.` |
| `max_chars` | n | Не длиннее (символов, необязательно) — e.g. `1500 — лимит ставки Freelancer.com` |
| `into` | s | Save to variable — e.g. `persona_reply` |
| `persona_id` | s | Persona |

```json
{"op":"persona_reply","persona_id":"1","url":"https://freelancehunt.com/project/example/","instruction":"Оцени соответствие навыкам и напиши отклик на языке проекта.","into":"persona_reply"}
```

### `ai` — AI request (kind: common)

Your instruction and the collected data (all variables or the chosen ones) — the answer goes into a variable. Translate, shorten, pull out a number, classify.

| field | type | meaning |
|---|---|---|
| `instruction` | t | Instruction for the AI — e.g. `Pull the budget in dollars out of the text as a number` |
| `input` | csv | Which data to pass — e.g. `empty — everything collected` |
| `max_chars` | n | Не длиннее (знаков) — e.g. `70 — заголовок; длиннее ИИ перепишет короче` |
| `into` | s | Save to variable — e.g. `ai` |
| `persona_id` | s | Persona |

```json
{"op":"ai","instruction":"Переведи на русский","input":["item"],"into":"ru"}
```

### `ai_fill_form` — Найти форму и заполнить известные поля (kind: web)

Находит регистрацию или профиль, открывает CTA или модальное окно, проходит явные промежуточные шаги и заполняет только известные значения. Модель видит названия ключей, refs и подписи полей, но не значения. Согласие, CAPTCHA и отправка остаются человеку. Пароль доступен только через vault расширения; неизвестные обязательные поля возвращаются как need_input.

| field | type | meaning |
|---|---|---|
| `goal` | t | Что найти и заполнить — e.g. `Найти регистрацию нового пользователя и заполнить известные поля` |
| `values` | map | Значения полей (имя → значение) — e.g. `email → {{account.BOARD_EMAIL}}` |
| `allow_navigation` | b | Разрешить переход по ссылкам этого сайта |
| `max_navigation_clicks` | n | Макс. переходов по ссылкам — e.g. `3` |
| `password` | choice | Password — one of: `vault` (Создать уникальный в vault расширения) |
| `max_steps` | n | Макс. шагов модели — e.g. `8` |
| `unknown_fields` | choice | Неизвестные обязательные поля — one of: `ask` (Запросить у владельца) |
| `into` | s | Save to variable — e.g. `form` |

```json
{"op":"ai_fill_form","goal":"Найти регистрацию нового пользователя и заполнить известные поля","values":{"email":"{{account.BOARD_EMAIL}}","login":"{{account.BOARD_LOGIN}}","phone":"{{account.BOARD_PHONE}}","name":"{{account.BOARD_CONTACT_NAME}}"},"allow_navigation":true,"max_navigation_clicks":3,"password":"vault","max_steps":8,"unknown_fields":"ask","stop_before_submit":true,"into":"form"}
```

### `dialog_inbound` — Forward messages to Dialogs (kind: web)

Передаёт входящие сообщения и ответы владельца в раздел «Диалоги». Каждое сообщение содержит source/platform, conversation_id, message_id, author, name, conversation_url, text, at и необязательные вложения. Диалог и сообщение дедуплицируются; для входящего обычный конвейер готовит черновик ответа на премодерацию. Личность берётся из настроек задания.

| field | type | meaning |
|---|---|---|
| `messages` | s | Variable containing the message list — e.g. `messages` |
| `where` | choice | Where to run — e.g. `server` — one of: `server` (server), `client_browser` (owner's browser) |
| `source` | s | Source — e.g. `freelancehunt` |
| `platform` | s | Площадка (канал диалога) — e.g. `Freelancehunt` |
| `conversation` | s | Переписка (ключ курсора) — e.g. `{{thread_url}}` |
| `conversation_url` | s | Ссылка на переписку — e.g. `{{thread_url}}` |
| `name` | s | Имя собеседника — e.g. `{{thread_name}}` |
| `project_name` | s | Project — e.g. `{{project.name}}` |
| `project_url` | s | Ссылка на проект — e.g. `{{project.url}}` |
| `exclude_author` | s | Пропускать автора (свой ID) |
| `cursor_state` | s | Курсор входящих — e.g. `freelancehunt_dialog_cursors` |
| `out_cursor_state` | s | Курсор ответов владельца — e.g. `freelancehunt_dialog_out_cursors` |
| `direction` | choice | Section — e.g. `in` — one of: `in` (входящее), `out` (owner's answer) |
| `first_run_hours` | n | Первый проход, часов (до 72) — e.g. `72` |

```json
{"op":"dialog_inbound","messages":"messages","where":"server"}
```

Сохраняет историю по времени. Ответ владельца помечается исходящим и не вызывает черновик. Шаг не отправляет ответ на площадку; для ответа ИИ используйте отдельный платформенный шаг отправки.

### `save` — Save found items (kind: common)

Adds to the task's «Found items» (and to a Google Sheet, if one is chosen). «Max to save»: once this many are saved in a run, the scenario finishes successfully (the overall limit for the task is «At most N results per run» in the settings). An object is saved with all its fields, a list — each item separately, a text or a number — as text. «How to show» is the line template in «Found items»: the object's fields are substituted as {{title}}, {{url}}, {{price}} — the same as {{item.title}}, {{item.url}} (item here is always the saved item), other variables are visible too; simple tags are allowed — links, bold, lists, images.

| field | type | meaning |
|---|---|---|
| `save_item` | s | What to save (variable) — e.g. `item` |
| `format` | t | How to show (optional) — e.g. `<a href="{{url}}">{{title}}</a> — <b>{{price}}</b>` |
| `max` | n | Max to save (optional) — e.g. `no limit` |

```json
{"op":"save","item":"item","format":"<a href=\"{{url}}\">{{title}}</a> — {{price}}"}
```

### `notify` — Notify me (kind: common)

A short notification to you in the panel and in Telegram, with substitutions.

| field | type | meaning |
|---|---|---|
| `text` | t | Text — e.g. `New candidate: {{item.title}}` |

```json
{"op":"notify","text":"Готово, собрано {{all|count}}"}
```

### `agent` — Hand to AI agent (kind: common)

Hands the element (or a text) to your own Claude Code or Codex through a route from «AI agents»: the agent gets the event at once and follows the route's instruction. Nothing is sent to sites or people — only data to your agent. The route is given by name; the events go when the run ends.

| field | type | meaning |
|---|---|---|
| `route` | s | Route (name from «AI agents») — e.g. `orders` |
| `text` | t | Text for the agent (optional) — e.g. `New order: {{item.title}}` |
| `save_item` | s | What to hand over (a variable, optional) — e.g. `item` |

```json
{"op":"agent","route":"orders","text":"Новый заказ: {{item.title}}","item":"item"}
```

### `vault_generate_password` — Generate and fill a password from the vault (kind: web)

Generates a strong password in the extension's local vault for the current HTTPS domain, saves it with the specified email login, and fills the password field. The password never enters the program, report, server, or model; only credential_ref is returned.

| field | type | meaning |
|---|---|---|
| `selector` | sel | Password field — e.g. `input[type="password"]` |
| `account` | s | Owner email login — e.g. `{{owner.email}}` |
| `label` | s | Credential label — e.g. `Регистрация на {{item.site}}` |
| `into` | s | Save to variable — e.g. `vault` |

```json
{"op":"vault_generate_password","selector":"input[type=\"password\"]","account":"{{owner.email}}","label":"Регистрация на {{item.site}}","into":"vault"}
```

Only client_browser. The AI Worker extension vault must be unlocked for writing. The result contains only credential_ref, origin, and login.

### `vault_fill_login` — Fill a saved login from the vault (kind: web)

On the current HTTPS domain, finds a saved entry by credential_ref (or email) and fills the login/email and password. The password is visible only to the extension and the website page.

| field | type | meaning |
|---|---|---|
| `account_selector` | sel | Login or email field — e.g. `input[type="email"]` |
| `password_selector` | sel | Password field — e.g. `input[type="password"]` |
| `credential_ref` | s | Vault reference — e.g. `{{item.credential_ref}}` |
| `account` | s | Email (when no reference is given) — e.g. `{{owner.email}}` |
| `into` | s | Save to variable — e.g. `vault` |

```json
{"op":"vault_fill_login","account_selector":"input[type=\"email\"]","password_selector":"input[type=\"password\"]","credential_ref":"{{item.credential_ref}}","into":"vault"}
```

Only client_browser. The password is never returned in scenario variables, the report, the server, or the model.

### `await_owner` — Hand completion to the owner (kind: web)

В браузере владельца фокусирует вкладку, показывает системное уведомление и ждёт до N минут. Уведомление показывает нужные действия и уже заполненные поля из ai_fill_form. Продолжает по изменению URL, success_text или нажатию «Готово»/«Пропустить» в popup. Шаг сам не отправляет форму.

| field | type | meaning |
|---|---|---|
| `timeout_minutes` | n | Wait minutes — e.g. `20` |
| `success_text` | t | Success text (optional) — e.g. `Аккаунт создан` |
| `details` | s | Переменная результата ai_fill_form — e.g. `form` |
| `into` | s | Save to variable — e.g. `owner_result` |

```json
{"op":"await_owner","timeout_minutes":20,"success_text":"Добро пожаловать","details":"form","into":"owner_result"}
```

Only client_browser. Result status is done|skipped|awaiting_owner. The scenario must include audience_row_status and must not contain submit or CAPTCHA actions.

### `email_confirm_wait` — Дождаться письма для подтверждения регистрации (kind: web)

Проверяет назначенный ИИ-сотруднику почтовый ящик только на новые письма, полученные после начала шага. Пароль ящика остаётся в ядре. Подтверждающая ссылка открывается в этой же вкладке браузера через расширение. При таймауте строка получает email_not_received и сценарий спокойно переходит к следующей площадке; письмо и его текст странице не показываются.

| field | type | meaning |
|---|---|---|
| `timeout_minutes` | n | Wait in minutes (maximum 60) — e.g. `10` |
| `poll_seconds` | n | Интервал проверки, секунд — e.g. `20` |
| `from_hint` | s | Подсказка отправителя (необязательно) — e.g. `noreply` |
| `subject_hint` | s | Подсказка темы (необязательно) — e.g. `Confirm your account` |
| `success_text` | t | Текст успешной активации (необязательно) — e.g. `Your account is active` |
| `into` | s | Save to variable — e.g. `email_result` |

```json
{"op":"email_confirm_wait","timeout_minutes":10,"poll_seconds":20,"from_hint":"","subject_hint":"","success_text":"","into":"email_result"}
```

Только client_browser. Если владелец ещё не завершил форму, шаг возвращает needs_owner; если письмо пришло без допустимой HTTPS-ссылки — link_not_found. Сохраняйте результат последующим audience_row_status.

### `await_email` — Wait for an email code or link (kind: web)

Waits only on the explicitly selected employee mailbox connection (account_id). The server polls IMAP and matches only new messages from the current site's domain. It returns one value without sending the message to the model or writing the code to logs. The sender address does not select the mailbox to read; without a connected account_id, the step does not run. On timeout, the owner is told which mailbox and sender were expected.

| field | type | meaning |
|---|---|---|
| `account_id` | n | Mailbox connection ID — e.g. `1` |
| `from_contains` | s | Sender contains |
| `subject_contains` | s | Subject contains |
| `body_regex` | s | Code or link regular expression — e.g. `/(?:code\|код)[:\s]+([A-Z0-9-]{4,12})/iu` |
| `timeout` | n | Wait in minutes (maximum 60) — e.g. `10` |
| `into` | s | Save to variable — e.g. `email_result` |

```json
{"op":"await_email","account_id":1,"from_contains":"","subject_contains":"verification","body_regex":"/(?:code|код)[:\\s]+([A-Z0-9-]{4,12})/iu","timeout":10,"into":"email_result"}
```

client_browser only. The result contains status=matched and one value. Use it immediately in the current form step; do not pass it to AI or include it in a report.

### `audience_row_status` — Save audience row status (kind: web)

Статус: registered, email_not_received, link_not_found, needs_owner, skipped или failed; старые done, awaiting_owner и skipped также принимаются. Сохраняет результат строки, причину, время, запуск и credential_ref vault.

| field | type | meaning |
|---|---|---|
| `status` | s | Status or variable — e.g. `{{email_result.status}}` |
| `reason` | s | Причина результата — e.g. `{{email_result.reason}}` |
| `credential_ref` | s | Vault reference (no password) — e.g. `{{form.credential_ref}}` |
| `into` | s | Save to variable — e.g. `row_status` |

```json
{"op":"audience_row_status","status":"{{email_result.status}}","reason":"{{email_result.reason}}","credential_ref":"{{form.credential_ref}}","into":"row_status"}
```

Только client_browser; использует item.contact_id и task.params.audience_id. На сервер записываются только безопасный статус, причина и vault-ссылка. email_not_received является результатом строки и не останавливает for_each.

### `email` — Send an email (kind: common)

Одно обычное письмо на один адрес: используй для отклика на вакансию по e-mail или письма на адрес, указанный на странице; в задании Telegram — чтобы то же событие вебхука получило и письмо, и сообщение в Telegram. Получателя, тему и текст можно задать шаблонами; для ссылки mailto: берётся первый адрес. Отправка — только с разрешения владельца, как у других отправляющих шагов.

| field | type | meaning |
|---|---|---|
| `to` | s | One recipient address or mailto link — e.g. `{{item.email}}` |
| `subject` | s | E-mail subject — e.g. `Application for: {{item.title}}` |
| `text` | t | Email text — e.g. `{{d.reply}}` |
| `reply_to` | s | Reply-to address (optional) — e.g. `owner@example.com` |
| `sender` | n | Active sending service ID (optional) — e.g. `1` |
| `into` | s | Save to variable — e.g. `email` |

```json
{"op":"email","to":"{{item.email}}","subject":"Отклик на вакансию: {{item.title}}","text":"{{d.reply}}","into":"email"}
```

One recipient; subject up to 250 characters and text up to 20,000. A decision allowing the send and a core permit are required. Up to 20 emails per run and 200 per company per day. The company's active sender is used; the platform uses the site's mail when it has no sender of its own.

### `microsoft_meeting` — Встречи Microsoft 365 и Teams (kind: web)

Проверяет календарь Microsoft 365 или управляет встречей Teams: availability, schedule, reschedule, cancel, artifacts, publish_note. Вход через OAuth владельца выполняется один раз из панели. Создание, перенос, отмена, получение материалов и запись заметки требуют разрешённого шага submit и подтверждения/режима задания. Итог и следующий шаг по транскрипту остаются черновиком до отдельной команды publish_note. Транскрипт и запись доступны только если выданы права Graph с согласием администратора, включён Graph transcript API access и лицензия/политика Teams разрешает запись.

| field | type | meaning |
|---|---|---|
| `action` | choice | Action — e.g. `availability` — one of: `availability` (Проверить время), `schedule` (Создать встречу), `reschedule` (Reschedule), `cancel` (Cancel), `artifacts` (Get transcript and recording), `publish_note` (Добавить черновик в Pipedrive) |
| `meeting_id` | s | ID встречи из предыдущего шага — e.g. `{{d.meeting_id}}` |
| `subject` | s | Subject — e.g. `{{item.name}}` |
| `client_name` | s | Client name — e.g. `{{item.name}}` |
| `client_email` | s | Client email — e.g. `{{item.email}}` |
| `starts_at` | s | Начало ISO/local datetime — e.g. `{{item.starts_at}}` |
| `ends_at` | s | Окончание ISO/local datetime — e.g. `{{item.ends_at}}` |
| `timezone` | s | IANA time zone — e.g. `Europe/Sofia` |
| `pipedrive_deal_id` | s | Pipedrive deal ID (optional) — e.g. `{{item.deal_id}}` |
| `pipedrive_lead_id` | s | Pipedrive lead UUID (optional) — e.g. `{{item.lead_id}}` |
| `into` | s | Save to variable — e.g. `meeting` |

```json
{"op":"microsoft_meeting","action":"schedule","subject":"Встреча по проекту","client_name":"{{item.name}}","client_email":"{{item.email}}","starts_at":"{{item.starts_at}}","ends_at":"{{item.ends_at}}","timezone":"Europe/Sofia","pipedrive_deal_id":"{{item.deal_id}}","into":"meeting"}
```

Подключение: панель → «Встречи Microsoft 365» → «Подключить». Проверка свободного времени только читает календарь. Изменение календаря и Pipedrive всегда проходит через submit gate.
