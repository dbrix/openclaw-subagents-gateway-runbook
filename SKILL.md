---
name: openclaw-subagents-gateway-runbook
description: Describes how to safely spawn and manage OpenClaw sub-agents (CTO/QA/UI-tester, coding, research) and how to troubleshoot gateway/tools issues using the official OpenClaw gateway troubleshooting guide. Use when working with OpenClaw sub-agents, background tasks, or when tools like whisper, doctor, browser, or exec are hanging or not responding.
---

# OpenClaw Subagents & Gateway Troubleshooting Runbook

Этот skill описывает, как безопасно запускать сабагентов в OpenClaw и как диагностировать проблемы с gateway и инструментами (whisper, doctor, browser, exec и др.), опираясь на официальный runbook:

- Официальный deep runbook по gateway: https://docs.openclaw.ai/gateway/troubleshooting
- Быстрый триаж: https://docs.openclaw.ai/help/troubleshooting

## Когда использовать этот skill

- Пользователь просит запустить CTO/QA/UI-тестера или поднять несколько агентов параллельно.
- Нужно запустить долгую фоновую задачу (аудит кода, ресёрч), не блокируя основной диалог.
- Нужно получить полный отчёт от сабагента, а не только короткое уведомление.
- Пользователь жалуется, что exec, process log или browser молчат или падают без явной ошибки.
- Есть подозрение на проблемы с gateway или конфигом (тулы «обещают, но не делают»).

Всегда используй этот skill вместо ручного комбинирования exec с background true для сложных сабагентов.

## Базовые правила безопасного запуска сабагентов

1. **Не придумывай новые ключи в конфиге.**  
   Нельзя добавлять произвольные секции `agents.*` в `openclaw.json` (например, `agents.codex`).  
   Модели и fallbacks настраиваются только через `agents.defaults.*` и per-agent файлы в `~/.openclaw/agents/*/agent/`.

2. **Сабагенты — через subagent-механику, а не голый exec.**  
   Предпочитай `sessions_spawn` и готовые skills (например, coding-agent, codex-sub-agents) вместо прямого `exec` с `background: true`.  
   Не запускай подпроцессы напрямую через exec только ради параллельности.

3. **Ограничивай параллелизм.**  
   Не больше 3–5 активных тяжёлых сабагентов одновременно.  
   Не увеличивай лимиты `maxChildrenPerAgent`, `maxSpawnDepth`, `maxConcurrent` выше дефолта без явной просьбы пользователя.

4. **Всегда проси итоговый отчёт.**  
   В `onComplete` (или эквиваленте) явно требуй структурированную сводку: шаги, выводы, рекомендации.  
   Не полагайся только на краткие уведомления в чате.

5. **Новые сессии вместо реанимации сломанных.**  
   Если `process log` или `browser` перестали отвечать в конкретной сессии, предложи создать новый диалог / thread и перенести задачу туда.

## Типовые проблемы и как их не допускать

### Проблема 1: Невалидный конфиг — тулы начинают подвисать

- **Причина.** В `openclaw.json` добавлены ключи, не поддерживаемые схемой (например, произвольные `agents.*`). Gateway переходит в режим best-effort, валидация падает, вызовы инструментов (`doctor`, `whisper`, `browser`, `exec`) могут зависать или не возвращать ответ.
- **Решение и недопущение.**
  - Никогда не добавлять в `openclaw.json` произвольные ключи внутри `agents`.
  - Менять только `agents.defaults.*` и файлы в `~/.openclaw/agents/<id>/agent/`.
  - После любых ручных правок конфига выполнять `openclaw doctor` и `openclaw status`.
  - При появлении `Unknown config keys` или `Config invalid` — откатить правки и не продолжать работу до исправления.

### Проблема 2: Слишком много тяжёлых сабагентов — перегруз

- **Причина.** Одновременный запуск многих сабагентов (например, нескольких CTO/QA/UI) через `exec` или без ограничения concurrency перегружает gateway; ответы перестают приходить, пользователь видит «берёт в работу и ничего не делает».
- **Решение и недопущение.**
  - Запускать не более 3–5 тяжёлых сабагентов параллельно.
  - Использовать `sessions_spawn` или готовые skills вместо сырого `exec` c `background: true`.
  - В `instruction` и `onComplete` явно задавать объём и формат отчёта, чтобы не плодить лишние вызовы.

### Проблема 3: Fallback-модель отдаёт 401 или rate limit

- **Причина.** В `agents.defaults.model.fallbacks` указана модель, у которой истёк OAuth или сработал rate limit. При каждом запросе gateway пытается failover, получает ошибку и зависает или долго ретраит.
- **Решение и недопущение.**
  - Следить по логам (`openclaw status --all`, `openclaw logs --follow`) за сообщениями вида `OAuth token refresh failed`, `API rate limit reached`.
  - При таких ошибках временно убрать проблемную модель из `fallbacks` в `openclaw.json`, оставить только рабочие.
  - Перезапустить gateway.
  - Не возвращать модель в `fallbacks` до повторной авторизации или снятия лимита.

### Проблема 4: Агент обещает действие, но не вызывает инструмент

- **Причина.** Агент пишет «сейчас запущу whisper» или «запускаю doctor», но не выполняет реальный вызов инструмента (`whisper`, `openclaw doctor` и т.д.). Пользователь видит, что «ничего не происходит».
- **Решение и недопущение.**
  - Если принято решение выполнить действие (расшифровка голоса, диагностика, поиск) — обязательно вызвать соответствующий инструмент в том же ходе.
  - Если вызов недоступен или завершился ошибкой — сразу сообщить пользователю конкретную причину, а не повторять обещание.
  - Не обещать «сейчас сделаю» без немедленного вызова тула.

## Паттерн запуска сабагентов

1. Сформулировать задачу и желаемый выход: что именно должен сделать сабагент, в каком формате отчёт.
2. Вызвать subagent-инструмент (`sessions_spawn` или skill):
   - `instruction` — подробное ТЗ, контекст и ограничения;
   - `onComplete` — требования к финальной сводке (структура, разделы);
   - `model` — по умолчанию пусто (использовать дефолтную цепочку), либо явно указанная модель;
   - `timeout` — разумный лимит (обычно 300–900 секунд в зависимости от объёма).
3. Сообщить пользователю, как следить за прогрессом и где будет итоговый отчёт.

Не нужно вручную управлять PID’ами и дёргать internal process, если это не часть явного сценария от пользователя.

## Готовые шаблоны задач (CTO, QA, UI-тестер)

- **CTO-агент.**
  - `instruction`: анализ контекста и кода, предложение архитектурного решения, оценка рисков.
  - `onComplete`: executive summary, раздел «Архитектура», раздел «Риски», план поэтапного внедрения.

- **QA-агент.**
  - `instruction`: формализация требований и сценариев, выделение критических путей.
  - `onComplete`: таблица/список сценариев, приоритеты, рекомендации по автоматизации.

- **UI-тестер.**
  - `instruction`: оценка макетов/скринов, UX, доступности, потенциальных проблем юзабилити.
  - `onComplete`: список проблем с серьёзностью и рекомендуемые правки.

## Browser / Chromium

Если используется отдельный skill для Chromium / browser-инструмента:

- Следовать инструкции из соответствующего `chromium` / `browser` skill.
- Гарантировать один профиль и один `remote-debugging-port`.
- Доступ к браузеру — только через настройки browser-skill, не подставлять произвольные CDP URL.
- Если browser зависает:
  - проверить, что browser-server слушает ожидаемый `host:port` (обычно `http://127.0.0.1:<port>`);
  - при необходимости перезапустить Chromium/браузер по инструкции skill.

## Приоритет диагностики: сначала официальный gateway runbook

При любых проблемах с gateway, каналами или тулами в первую очередь использовать официальный troubleshooting:

1. **Быстрый триаж.**  
   - Страница: https://docs.openclaw.ai/help/troubleshooting
   - Использовать, когда нужна краткая проверка состояния перед глубокой диагностикой.

2. **Глубокий runbook по gateway.**  
   - Страница: https://docs.openclaw.ai/gateway/troubleshooting
   - Использовать для системной диагностики и разбора конкретных симптомов.

На странице `gateway/troubleshooting` описаны:

- **Command ladder** (последовательность базовых команд).
- Разделы по симптомам:
  - *No replies*;
  - *Dashboard control UI connectivity*;
  - *Gateway service not running*;
  - *Channel connected messages not flowing*;
  - *Cron and heartbeat delivery*;
  - *Node paired tool fails*;
  - *Browser tool fails*;
  - *If you upgraded and something suddenly broke*.

Открывай эту ссылку при диагностике и следуй соответствующему разделу по фактическому симптому.

## Command ladder (обязательная базовая проверка)

При любых непонятных проблемах с gateway или инструментами сначала выполнить **command ladder** в указанном порядке:

```bash
openclaw status
openclaw gateway status
openclaw logs --follow
openclaw doctor
openclaw channels status --probe
```

Ожидаемые «здоровые» сигналы:

- `openclaw gateway status` показывает `Runtime: running` и `RPC probe: ok`.
- `openclaw doctor` не сообщает блокирующих проблем (ошибки уровня warning — отдельно оценивать по контексту).
- `openclaw channels status --probe` показывает connected/ready каналы.

Если command ladder не проходит (runtime stopped, RPC probe failed, doctor ругается на конфиг):

1. Зафиксировать конкретные сообщения об ошибке (особенно `Config invalid`, `Unknown config keys`, `refusing to bind gateway`, `gateway start blocked` и т.п.).
2. Сопоставить их с соответствующим разделом на https://docs.openclaw.ai/gateway/troubleshooting.
3. Только после этого применять дополнительные эвристики и опыт по сабагентам (лимиты, fallbacks и т.д.).

## Диагностика при зависании тулов

Когда пользователь жалуется, что тулы «висят» или «обещают, но не делают»:

1. **Выполнить command ladder.**  
   - `openclaw status`, `openclaw gateway status`, `openclaw logs --follow`, `openclaw doctor`, `openclaw channels status --probe`.  
   - Проверить, что runtime действительно запущен, RPC-про́бы успешны, doctor не показывает блокирующих ошибок, каналы в состоянии connected/ready.

2. **Дополнительно выполнить `openclaw health --json`.**  
   - В логах обращать внимание на:
     - `Invalid config`, `Unknown config keys`;
     - `OAuth token refresh failed`;
     - `API rate limit` / `429`;
     - ошибки по конкретным инструментам (whisper, browser, exec и др.).

3. **Если конфиг повреждён.**
   - Использовать `openclaw doctor --fix`, если это рекомендовано.
   - При необходимости откатить конфиг к известной рабочей версии.
   - Перезапустить gateway и начать новую сессию.

4. **Если проблема локализована в одной сессии.**
   - Предложить пользователю новый диалог / thread.
   - Кратко резюмировать в новом диалоге, что предыдущая сессия могла быть в некорректном состоянии.

5. **Для симптом-специфичных случаев** (нет ответов, dashboard не подключается, browser tool fails, cron/heartbeat не доставляются и т.д.) — использовать соответствующие разделы на https://docs.openclaw.ai/gateway/troubleshooting.

## Полезные ссылки по сабагентам и окружению

- **Gateway troubleshooting (глубокий runbook, command ladder, разделы по симптомам).**  
  https://docs.openclaw.ai/gateway/troubleshooting

- **Быстрый триаж.**  
  https://docs.openclaw.ai/help/troubleshooting

- **Gateway и конфигурация.**  
  https://docs.openclaw.ai/gateway/index

- **Sub-agents — концепция и использование.**  
  https://openclawlab.com/en/docs/tools/subagents/  
  https://docs.clawd.bot/tools/subagents

- **Продвинутые паттерны по сабагентам.**  
  https://learnopenclaw.com/advanced/sub-agents

- **Готовые skills для сабагентов.**  
  https://playbooks.com/skills/openclaw/openclaw/coding-agent  
  https://playbooks.com/skills/openclaw/skills/codex-sub-agents

- **OpenClaw — официальный сайт и документация.**  
  https://openclaw.ai/  
  https://docs.openclaw.ai/

