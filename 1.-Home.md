# VK Bot with GigaChat

## Описание

VK-бот с интеграцией GigaChat для общения с пользователями. Поддерживает админ-команды, антиспам-фильтры, проверку 18+ контента и фоновые задачи.

## Стек

- Python 3.10+
- [vk_api](https://github.com/python-vk/vk-api)
- [GigaChat](https://developers.sber.ru/docs/ru/gigachat/overview)
- SQLite (WAL mode)
- APScheduler / `schedule` для фоновых задач
- pytest для тестов

## Быстрый старт

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python main.py
```

## Структура

| Папка / файл | Назначение |
|---|---|
| `src/server.py` | Long Poll сервер, маршрутизация событий |
| `src/chat.py` | GigaChat клиент, история диалогов |
| `src/db/` | SQLite: пользователи, история, статистика, спам |
| `src/filters/` | 18+, контекстный фильтр, спам-анализ |
| `src/handlers/` | Обработка сообщений и callback-ов |
| `src/keyboards/` | Клавиатуры VK |
| `src/scheduler/` | Рассылка, health-check, очистка |
| `src/services/` | broadcaster, health, GigaChat client |
| `tests/` | Модульные тесты (73 теста) |

## Админ-команды

- `/health` — проверка GigaChat
- `/stats` — статистика бота
- `/admins` — список администраторов
- `/admin_add <id>` — добавить админа
- `/admin_del <id>` — удалить админа
- `/stop` — остановить бота
- `/restart` — перезагрузить бота

## Лицензия

Проект распространяется под лицензией **MIT** (SPDX-License-Identifier: MIT).

Copyright (c) 2026 Friderik_P

Данное программное обеспечение предоставляется "как есть", без каких-либо гарантий, явных или подразумеваемых, включая, но не ограничиваясь, гарантиями товарной пригодности, пригодности для определённой цели и отсутствия нарушений прав. Ни при каких обстоятельствах авторы или правообладатели не несут ответственности по любым требованиям, убыткам или иным обязательствам, возникающим из контракта, деликта или иных оснований, связанным с программным обеспечением или его использованием.

Полный текст лицензии см. в файле [LICENSE](../LICENSE).
