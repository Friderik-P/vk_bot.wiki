# Установка

## Требования

- Python 3.10+
- pip
- Windows / Linux / macOS

## Шаги

```bash
git clone https://github.com/<user>/<repo>.git
cd vk_bot
python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate # Linux / macOS
pip install -r requirements.txt
copy .env.example .env   # Windows
cp .env.example .env     # Linux / macOS
```

## Настройка `.env`

Откройте `.env` и заполните обязательные поля:

- `VK_API_TOKEN` — токен сообщества VK
- `VK_GROUP_ID` — ID сообщества (без минуса)
- `GIGACHAT_AUTH_KEY` — ключ авторизации GigaChat (опционально, если хотите включать LLM)
- `ADMIN_IDS` — список ID администраторов через запятую

## Запуск

```bash
python main.py
```

Бот подключается к Long Poll VK и начинает слушать сообщения.

## Проверка

```bash
python -m pytest tests/ -v
```

Должно пройти 73 теста.
