## OpenClaw Subagents & Gateway Troubleshooting Runbook

**Коротко:** это публичный skill/runbook про то, как:

- безопасно запускать сабагентов в OpenClaw (CTO/QA/UI tester, код-ревью, ресёрч и т.п.);
- диагностировать проблемы с gateway и инструментами (whisper, doctor, browser, exec) с опорой на официальный `gateway/troubleshooting` из документации.

Основная логика и инструкции находятся в `SKILL.md`.

### Как использовать этот skill в Cursor / Codex

1. Скопируйте папку `openclaw-subagents-gateway-runbook` в:
   - либо в личные скилы: `~/.cursor/skills/openclaw-subagents-gateway-runbook/`,
   - либо в проект: `.cursor/skills/openclaw-subagents-gateway-runbook/` в корне репозитория.
2. Убедитесь, что внутри директории есть `SKILL.md` с YAML‑фронтматтером (`name`, `description`) и текстом с инструкциями.
3. Перезапустите Cursor / Codex (или просто продолжайте работу — большинство клиентов подхватывают skill автоматически).
4. Агент будет использовать этот skill, когда в запросах появляются темы:
   - OpenClaw sub-agents, background задачи;
   - зависания/проблемы с инструментами (`whisper`, `openclaw doctor`, `browser`, `exec`);
   - диагностика gateway по официальному `gateway/troubleshooting`.

### Как использовать содержимое скилла вне Cursor

Даже без Cursor это по сути подробный runbook:

- разделы про:
  - безопасный запуск сабагентов;
  - ограничения по параллелизму;
  - типовые проблемы (невалидный конфиг, битые fallbacks, «обещает, но не делает»);
  - приоритизацию **официального** troubleshooting из `https://docs.openclaw.ai/gateway/troubleshooting`;
- пример базового **command ladder**:

```bash
openclaw status
openclaw gateway status
openclaw logs --follow
openclaw doctor
openclaw channels status --probe
```

Можно просто открыть `SKILL.md` и использовать как чек‑лист при траблшутинге OpenClaw‑gateway и сабагентов.

### Как вынести в отдельный GitHub‑репозиторий

Если вы читаете это внутри другого репозитория:

1. Скопируйте папку `openclaw-subagents-gateway-runbook` в отдельную директорию.
2. В этой директории выполните:

```bash
git init -b main
git add .
git commit -m "Add OpenClaw subagents & gateway troubleshooting runbook"
gh repo create <your-username>/openclaw-subagents-gateway-runbook --public --source=. --remote=origin --push
```

3. Поделитесь ссылкой на репозиторий с коллегами — им будет достаточно взять `SKILL.md` и/или подключить папку как skill.

