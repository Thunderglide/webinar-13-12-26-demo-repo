# Агентские инструкции

Репозиторий содержит спецификации сервиса записи клиники «Пульс». Текст — на русском, имена файлов — латиница, kebab-case.

## Перед записью

1. Прочитай [`context/business.md`](context/business.md) — продукт, роли, правила BR-001…BR-007.
2. Прочитай [`context/system.md`](context/system.md) — контейнеры, владение данными, интеграции.
3. Прочитай [`conventions.md`](conventions.md) — статусы, коды, формат ссылок.
4. Открой шаблон нужного типа из [`templates/`](templates/).
5. Открой спецификацию, которую меняешь, и её связи — не весь проект.

## Маршрутизация

| Запрос | Процедура | Выход |
|--------|-----------|-------|
| Любой процесс или сценарий | [`.cursor/skills/process/SKILL.md`](.cursor/skills/process/SKILL.md) | `specs/<process>.md` |
| Любой API-метод | [`.cursor/skills/api/SKILL.md`](.cursor/skills/api/SKILL.md) | `specs/api/<method>.md` |
| Данные сервиса | [`templates/erd.md`](templates/erd.md) + [`conventions.md`](conventions.md) | `data/<service>.dbml` |
| Проверка согласованности | [`.cursor/skills/review/SKILL.md`](.cursor/skills/review/SKILL.md) | `review/critic.md` |
| Изменение | правило ниже | `changelog/YYYY-MM-DD-<topic>.md` |

**Демо-промпты:** [`prompts/demo-prompts.md`](prompts/demo-prompts.md).

## Правила

- `process` и `api` — процедуры по типу артефакта, а не по конкретной задаче. Примеры в skill не сужают его область.
- Не вводить статусы, коды и поля, которых нет в `conventions.md` или контексте.
- Каждая спецификация содержит ссылки на процесс, API, ERD и источник.
- Перед сдачей — `review`. `critical` и `major` блокируют; `minor` — рекомендация.
- `review` — read-only: не меняет файлы, отчёт пишется в `review/critic.md`.
- Каждое изменение поведения — в `changelog/`, таблица «Было / Стало».
- Не читать и не цитировать `../before/` — это учебный контраст, не источник.
- Не использовать реальные персональные данные; пациенты и врачи — синтетические.
- Если правило не подтверждено источником — `[assumption]` или `Q-xxx`, не выдумывать.

## Ревью

Отдельный skill [`review`](.cursor/skills/review/SKILL.md). Запускается по явному запросу, а не после каждой правки. Возвращает отчёт в `review/critic.md`; файлы не меняет. `critical` и `major` блокируют переход.

## Changelog

Один диалог — один файл `changelog/YYYY-MM-DD-<topic>.md`. Внутри: что изменилось, файлы, открытые вопросы, чек-лист.
