# Учебный проект «Клиника Пульс»

Это синтетический проект к вебинару «Один проект вместо десяти папок». Он показывает, как выглядит рабочее пространство аналитика, в котором артефакты связаны: контекст, конвенции, шаблоны, skills, спецификации, ревью и changelog.

**Кейс:** отмена записи в клинике «Пульс» — правило 24 часов, поздняя отмена, сбор, лист ожидания.
**Все данные вымышлены.** Пациенты, врачи и адреса — синтетические.

---

## Как открыть

Откройте в Cursor **только эту папку** `webinar/demo-repo`, не родительский `webinar/`. В `../before/` лежит учебный контраст «до», его не нужно читать агенту.

## 8 элементов

| # | Элемент | Файл |
|---|---------|------|
| 1 | Инструкции агента | [`AGENTS.md`](AGENTS.md) |
| 2 | Контекст | [`context/business.md`](context/business.md), [`context/system.md`](context/system.md) |
| 3 | Конвенции | [`conventions.md`](conventions.md) |
| 4 | Шаблоны | [`templates/`](templates/) |
| 5 | Skills | [`.cursor/skills/`](.cursor/skills/): `process`, `api`, `review` |
| 6 | Спецификации | [`specs/`](specs/) |
| 7 | Ревью | [`review/critic.md`](review/critic.md) — отчёт skill `review` |
| 8 | Changelog | [`changelog/`](changelog/) |

## Одна нить

```
context/business.md
  → specs/cancel-appointment.md
    → specs/api/cancel-appointment.md
      → data/scheduling.dbml
        → review/critic.md
          → changelog/2026-12-04-cancel-policy.md
```

## Демо-промпты

[`prompts/demo-prompts.md`](prompts/demo-prompts.md) — пять промптов: маршрутизация, review, исправление critical, ветка `no_show`, changelog. Это то, что вставляется в Cursor на вебинаре.

## Что проверять

1. Откройте `specs/cancel-appointment.md` и пройдите по ссылкам до API и ERD.
2. Откройте [`review/critic.md`](review/critic.md): в шапке указано, что отчёт получен skill `review`; сам skill — [`.cursor/skills/review/SKILL.md`](.cursor/skills/review/SKILL.md).
3. Откройте `changelog/` — что изменилось и какие файлы затронуты.
4. Запустите промпт 1 из [`prompts/demo-prompts.md`](prompts/demo-prompts.md) и сравните ответ агента с отчётом.
5. Спросите агента: «Добавь ветку "пациент не пришёл"». Посмотрите, какие файлы он читает и какие меняет.

## Чего здесь нет

- Медицинских данных, диагнозов и назначений.
- Реальных интеграций и платёжного провайдера.
- BPMN-исходника: процесс показан в Mermaid, чтобы открываться без инструментов. В рабочем проекте процесс может быть BPMN — принцип связей тот же.
