# Архитектура

## Общая схема

```
main.py
  └─ Server (src/server.py)
        ├─ VkApi + VkBotLongPoll
        ├─ GigaChatService (src/chat.py)
        ├─ AdminCommandHandler
        ├─ MessageRouter
        └─ Scheduler (src/scheduler/)
```

## Основные модули

### `src/server.py`
- `Server` — фасад, запускает Long Poll, диспатчит события
- `Bot` Protocol — интерфейс для хендлеров
- `AdminCommandHandler` — админ-команды
- `MessageRouter` — префильтры перед LLM

### `src/chat.py`
- `GigaChatService` — thread-safe клиент GigaChat
- Автоматическая история диалогов
- Пост-фильтрация ответов (чувствительные темы, создатель)

### `src/db/`
- `connection.py` — пул SQLite соединений с WAL
- `schema.py` — создание таблиц
- `users.py` — пользователи и блокировки
- `chat_history.py` — история сообщений
- `stats.py` — счётчики
- `spam.py` — антиспам и баны
- `admin_audit.py` — аудит админ-действий

### `src/filters/`
- `adult.py` — 18+ контент (жёсткий фильтр)
- `context.py` — чувствительные темы (без банов)
- `spam.py` — капс и эмодзи-спам

### `src/scheduler/`
- `runner.py` — фоновый поток с `schedule`
- `jobs.py` — рассылка, health-check, очистка истории
- `constants.py` — интервалы и текст рассылки

## Поток сообщения

```
MESSAGE_NEW
  ├─ _handle_admin_request()
  ├─ AdminCommandHandler.handle()
  └─ MessageRouter.route()
        ├─ SpamTracker (ban / rate limit)
        ├─ analyze_message_for_spam()
        └─ handle_message()
              ├─ команды
              ├─ is_adult_banned()
              ├─ простые триггеры
              ├─ is_adult_content()
              ├─ is_context_blocked()
              └─ get_chat_response() → GigaChat
```
