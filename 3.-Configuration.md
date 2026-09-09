# Конфигурация

## Переменные окружения

| Переменная | Обязательная | По умолчанию | Описание |
|---|---|---|---|
| `VK_API_TOKEN` | да | — | Токен доступа VK сообщества |
| `VK_GROUP_ID` | да | — | ID сообщества VK |
| `GIGACHAT_AUTH_KEY` | нет | — | Ключ авторизации GigaChat |
| `ADMIN_IDS` | нет | — | ID администраторов через запятую |
| `DB_FILE` | нет | `bot.db` | Путь к файлу SQLite |
| `MAX_MESSAGE_LENGTH` | нет | `2000` | Лимит длины сообщения |
| `RATE_LIMIT_COUNT` | нет | `20` | Лимит сообщений в окне |
| `RATE_LIMIT_MINUTES` | нет | `5` | Размер окна лимита (минуты) |
| `SPAM_BAN_MINUTES` | нет | `5` | Длительность бана за спам |
| `ADULT_VIOLATION_LIMIT` | нет | `3` | Лимит нарушений 18+ перед баном |
| `ADULT_BAN_MINUTES` | нет | `5` | Длительность бана за 18+ |
| `SCHEDULER_DELAY_SECONDS` | нет | `1.0` | Задержка между сообщениями в рассылке |
| `SCHEDULER_HEALTH_INTERVAL_MINUTES` | нет | `10` | Интервал health-check |

## Конфигурационные файлы

- `src/filters/adult_config.yaml` — ключевые слова, фразы, regex для 18+ фильтра
- `src/filters/context_config.yaml` — фразы для контекстного фильтра (наркотики, война и т.д.)
- `src/prompts.py` — системный промпт GigaChat и шаблоны ответов
- `src/scheduler/constants.py` — текст рассылки и интервалы задач

## Логи

- `logs/bot.info.log` — информационные сообщения
- `logs/bot.error.log` — ошибки
