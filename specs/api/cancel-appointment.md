# `POST /appointments/{appointmentId}/cancel`

| Поле | Значение |
|------|----------|
| Назначение | Отменить запись пациента с расчётом поздней отмены, сбора и предложения листу ожидания |
| Аутентификация | Токен пациента или администратора; пациент может отменить только свою запись |
| Идемпотентность | Тот же `Idempotency-Key` → `200` и прежнее тело, сбор не дублируется. Новый ключ на уже отменённую или перенесённую запись → `409` |
| Связи | [Процесс отмены](../cancel-appointment.md), [ERD](../../data/scheduling.dbml) |
| Источник | [`SRC-001`](../../context/sources/2026-11-28-admin-interview.md) |

## Запрос

### Path и query

| Параметр | Расположение | Тип | Обязательность | Описание |
|----------|--------------|-----|----------------|----------|
| `appointmentId` | path | uuid | да | Идентификатор записи |

### Headers

| Заголовок | Тип | Обязательность | Описание |
|-----------|-----|----------------|----------|
| `Authorization` | string | да | `Bearer <token>` пациента или администратора |
| `Idempotency-Key` | string | да | UUID или строка до 64 символов; окно 24 часа |

### Body

| Поле | Тип | Обязательность | Описание | Ограничения |
|------|-----|----------------|----------|-------------|
| `reason` | string | нет | Причина отмены | до 500 символов; для администратора обязательна |

## Ответ

### 200

| Поле | Тип | Описание |
|------|-----|----------|
| `appointmentId` | uuid | Идентификатор записи |
| `status` | string | `cancelled` или `late_cancelled` |
| `lateCancel` | boolean | `true`, если до старта 24 часа или меньше |
| `feeAmount` | number | Сумма сбора; `0`, если сбора нет |
| `currency` | string | Константа ответа `RUB`; в ERD не хранится |
| `feeStatus` | string | `not_required`, `pending`, `charged`, `failed` |
| `waitlistOfferId` | string \| null | Идентификатор предложения листу ожидания |
| `slotReleased` | boolean | `true`, если слот освобождён |
| `cancelledAt` | string | ISO 8601, Europe/Moscow |

```json
{
  "appointmentId": "6f1c2a9e-4b7d-4f1a-9c2e-1a2b3c4d5e6f",
  "status": "late_cancelled",
  "lateCancel": true,
  "feeAmount": 1250,
  "currency": "RUB",
  "feeStatus": "pending",
  "waitlistOfferId": "b1a2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "slotReleased": true,
  "cancelledAt": "2026-01-15T15:30:00+03:00"
}
```

### Ошибки

| Код | `code` | Когда | Пример |
|-----|--------|-------|--------|
| 400 | `VALIDATION_ERROR` | Некорректный `appointmentId` или `reason` длиннее 500 | `{"type":"...","title":"Некорректный запрос","status":400,"code":"VALIDATION_ERROR"}` |
| 401 | `UNAUTHORIZED` | Нет или истёк токен | `{"type":"...","title":"Требуется авторизация","status":401,"code":"UNAUTHORIZED"}` |
| 403 | `FORBIDDEN` | Пациент отменяет чужую запись | `{"type":"...","title":"Нет доступа","status":403,"code":"FORBIDDEN"}` |
| 404 | `APPOINTMENT_NOT_FOUND` | Запись не найдена | `{"type":"...","title":"Запись не найдена","status":404,"code":"APPOINTMENT_NOT_FOUND"}` |
| 409 | `APPOINTMENT_ALREADY_CANCELLED` | Новый `Idempotency-Key`, статус уже `cancelled` или `late_cancelled` | `{"type":"...","title":"Запись уже отменена","status":409,"code":"APPOINTMENT_ALREADY_CANCELLED"}` |
| 409 | `APPOINTMENT_RESCHEDULED` | Новый `Idempotency-Key`, статус `rescheduled` | `{"type":"...","title":"Запись перенесена","status":409,"code":"APPOINTMENT_RESCHEDULED"}` |
| 422 | `APPOINTMENT_STARTED` | Приём уже начался | `{"type":"...","title":"Приём уже начался","status":422,"code":"APPOINTMENT_STARTED"}` |
| 500 | `INTERNAL_ERROR` | Внутренняя ошибка | `{"type":"...","title":"Внутренняя ошибка","status":500,"code":"INTERNAL_ERROR"}` |

## Sequence

```mermaid
sequenceDiagram
    actor C as Пациент
    participant API as Сервис записи
    participant DB as PostgreSQL
    participant Pay as Платёжный провайдер
    participant N as Уведомления

    C->>API: POST /appointments/{id}/cancel
    API->>DB: прочитать appointment и slot
    API->>API: проверить 24 часа
    API->>DB: status = cancelled / late_cancelled
    API->>DB: slot.status = free
    alt поздняя отмена и была предоплата
        API->>Pay: списать 50%
        alt провайдер ответил
            Pay-->>API: charged
        else провайдер недоступен
            Pay-->>API: нет ответа, feeStatus = pending
        end
    end
    API->>DB: создать waitlist offer, если есть очередь
    API->>N: событие «запись отменена»
    API-->>C: 200 + lateCancel, feeAmount, waitlistOfferId
```

## Открытые вопросы

- `Q-003`: закрыт. Провайдер недоступен — `200` и `feeStatus = pending`. Код `503` на этой отмене не используется.
- `Q-005`: нужен ли отдельный метод для предложения листа ожидания? Пока — в ответе на отмену.

## Чек-лист

- [x] Путь называет сущность.
- [x] Есть `Authorization` и `Idempotency-Key`.
- [x] Ответ различает `cancelled` и `late_cancelled`.
- [x] Есть `lateCancel`, `feeAmount`, `feeStatus`, `waitlistOfferId`.
- [x] `409`, `422`, `403` описаны.
- [x] Ошибки — `application/problem+json`.
- [x] Есть ссылка на процесс и ERD.
- [x] Нет полей, которых нет в контексте или конвенциях.
