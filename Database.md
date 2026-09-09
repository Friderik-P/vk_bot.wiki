# Схема базы данных

## Таблицы

### `users`
| Поле | Тип | Описание |
|---|---|---|
| `user_id` | INTEGER PK | ID пользователя VK |
| `first_seen` | TEXT | Дата первого сообщения |
| `last_seen` | TEXT | Дата последней активности |

### `blocked_users`
| Поле | Тип | Описание |
|---|---|---|
| `user_id` | INTEGER PK | ID пользователя |
| `reason` | TEXT | Причина блокировки |
| `blocked_at` | TEXT | Время блокировки |

### `chat_history`
| Поле | Тип | Описание |
|---|---|---|
| `id` | INTEGER PK | Автоинкремент |
| `user_id` | INTEGER | ID пользователя |
| `role` | TEXT | `user` или `assistant` |
| `content` | TEXT | Текст сообщения |
| `created_at` | TEXT | Время создания |

Индекс: `idx_chat_history_user` по `user_id`

### `stats`
| Поле | Тип | Описание |
|---|---|---|
| `id` | INTEGER PK | Всегда `1` |
| `total_messages` | INTEGER | Всего сообщений |
| `llm_messages` | INTEGER | Через LLM |
| `errors` | INTEGER | Ошибки |

### `admin_audit`
| Поле | Тип | Описание |
|---|---|---|
| `id` | INTEGER PK | Автоинкремент |
| `admin_id` | INTEGER | ID админа |
| `command` | TEXT | Команда |
| `peer_id` | INTEGER | Peer ID |
| `created_at` | TEXT | Время |

Индекс: `idx_admin_audit_admin` по `admin_id`
