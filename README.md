# Методичка: Создание Telegram-бота на Python с нуля до деплоя

## 1. Подготовка окружения

### Проверка версии Python
```bash
python --version
# или
python3 --version
```
**Объяснение**: Проверяем, что Python установлен (версия 3.7+)

### Создание структуры проекта
```bash
# Создаем папку проекта
mkdir my-telegram-bot
cd my-telegram-bot

# Создаем основной файл
touch main.py

# Создаем виртуальное окружение
python -m venv .venv
```
**Объяснение**: 
- `mkdir` - создает директорию
- `touch` - создает файл
- `venv` - создает изолированное Python-окружение

### Активация виртуального окружения
```bash
# Для Windows
.venv\Scripts\activate

# Для Linux/Mac
source .venv/bin/activate
```
**Объяснение**: Активируем виртуальное окружение для изоляции зависимостей проекта

## 2. Установка библиотеки

```bash
pip install python-telegram-bot==20.7
```
**Объяснение**: Устанавливаем конкретную версию библиотеки для Telegram Bot API

## 3. Создание бота через BotFather

1. Найти @BotFather в Telegram
2. Отправить команду `/newbot`
3. Выбрать имя бота (отображаемое имя)
4. Выбрать username бота (должен заканчиваться на `bot`)
5. Сохранить полученный токен

## 4. Создание простого бота

### Код в `main.py`:

```python
from telegram import Update
from telegram.ext import (
    Application,
    CommandHandler,
    MessageHandler,
    filters,
    ContextTypes,
)

TOKEN = "BOT_TOKEN"

async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    user = update.effective_user
    await update.message.reply_html(
        rf"Привет, {user.mention_html()}! 👋"
        "\nЯ работаю на python-telegram-bot v20.7"
    )

async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    help_text = (
        "<b>Доступные команды:</b>\n"
        "/start - начать взаимодействие\n"
        "/help - показать эту справку\n\n"
        "<i>Пишите текст - я повторю!</i>"
    )
    await update.message.reply_text(
        help_text,
        parse_mode="HTML"
    )

async def echo(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    message_text = update.message.text[:100]
    await update.message.reply_text(
        f"🔹 <b>Эхо-сообщение:</b>\n<i>{message_text}</i>",
        parse_mode="HTML"
    )

def main() -> None:
    application = (
        Application.builder()
        .token(TOKEN)
        .read_timeout(30)
        .write_timeout(30)
        .build()
    )

    application.add_handler(CommandHandler("start", start_command))
    application.add_handler(CommandHandler("help", help_command))
    application.add_handler(
        MessageHandler(
            filters.TEXT & ~filters.COMMAND,
            echo
        )
    )

    print("🚀 Бот запущен в режиме polling...")
    application.run_polling(allowed_updates=Update.ALL_TYPES)

if __name__ == "__main__":
    main()
```

### Объяснение кода:

**1.** `from telegram import Update` — импортируем объект Update (данные о событии)

**2-8.** `from telegram.ext import (...)` — импортируем инструменты для бота: Application, обработчики, фильтры

**9.** `TOKEN = "BOT_TOKEN"` — токен бота (в реальности из переменной окружения)

**11.** `async def start_command(...)` — обработчик команды /start

**12.** `user = update.effective_user` — получаем данные пользователя

**13-15.** `await update.message.reply_html(...)` — отправляем приветствие с упоминанием

**17.** `async def help_command(...)` — обработчик команды /help

**18-23.** `help_text = (...)` — формируем текст справки с HTML

**24-26.** `await update.message.reply_text(...)` — отправляем справку

**28.** `async def echo(...)` — обработчик обычных сообщений

**29.** `message_text = update.message.text[:100]` — ограничиваем длину текста

**30-32.** `await update.message.reply_text(...)` — отправляем эхо-ответ

**34.** `def main() -> None:` — основная функция запуска бота

**35-40.** `application = (...)` — создаём приложение с токеном и таймаутами

**42.** `application.add_handler(CommandHandler("start", start_command))` — добавляем обработчик /start

**44.** `application.add_handler(CommandHandler("help", help_command))` — добавляем обработчик /help

**45-49.** `application.add_handler(MessageHandler(...))` — добавляем обработчик текста (не команды)

**51-52.** `print("🚀 Бот запущен...")` — сообщение в консоль

**53.** `application.run_polling(...)` — запускаем бота в режиме опроса

**55-56.** `if __name__ == "__main__": main()` — точка входа при запуске файла

---

### Подробные объяснения:

**Импорты:**
- **`Update`** — объект с данными о событии (сообщение, команда, пользователь)
- **`Application`** — центральный класс для управления ботом
- **`CommandHandler`** — обработчик команд (`/start`, `/help`)
- **`MessageHandler`** — обработчик обычных сообщений
- **`filters`** — фильтры для выбора типов сообщений (текст, фото, команды)
- **`ContextTypes`** — типизация для передачи данных между обработчиками

**Параметры функций:**
- **`update: Update`** — содержит всю информацию о событии (что произошло)
- **`context: ContextTypes.DEFAULT_TYPE`** — инструмент управления ботом (как отреагировать)

**`update` используется для:**
- Получения текста сообщения: `update.message.text`
- Идентификатора пользователя: `update.effective_user.id`
- Данных чата: `update.effective_chat.type`
- Даты сообщения: `update.message.date`

**`context` используется для:**
- Отправки сообщений: `context.bot.send_message(...)`
- Хранения данных: `context.user_data`, `context.chat_data`
- Планирования задач: `context.job_queue`
- Доступа к аргументам команд: `context.args`

**Суть простыми словами:**
- **`update`** — говорит **ЧТО** произошло
- **`context`** — помогает решить **КАК** на это отреагировать

## 5. Создание репозитория в GitHub

### Зачем нужен GitHub:
- Хранение истории изменений
- Резервное копирование кода
- Совместная работа
- Деплой проектов

### Создание репозитория:
1. Зайти на github.com
2. Нажать "+" → "New repository"
3. Ввести имя репозитория
4. Выбрать "Public" или "Private"
5. Не добавлять README, .gitignore, license (создадим вручную)

## 6. Инициализация Git и первый пуш (с ошибкой!)

```bash
# Инициализируем Git
git init

# Добавляем все файлы
git add .

# Создаем первый коммит
git commit -m "First commit: Simple Telegram bot"

# Добавляем удаленный репозиторий
git remote add origin https://github.com/ваш-username/ваш-репозиторий.git

# Пушим код
git push -u origin main
```

### ПРОБЛЕМА: Мы залили токен в открытый доступ!

**Что скажет тимлид**: "Вы раскрыли секретные ключи! Любой может получить доступ к вашему боту!"

## 7. Исправление: Использование .env файла

### Устанавливаем python-dotenv
```bash
pip install python-dotenv
```

### Создаем файл `.env`:
```
BOT_TOKEN=ВАШ_ТОКЕН_ЗДЕСЬ
```

### Обновляем `main.py`:

```python
import os
import logging
from dotenv import load_dotenv
from telegram import Update
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes

load_dotenv()

logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    level=logging.INFO
)
logger = logging.getLogger(__name__)

TOKEN = os.getenv('BOT_TOKEN')

if not TOKEN:
    raise ValueError("Токен бота не найден! Проверьте файл .env")

async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    await update.message.reply_html(
        f"Привет {user.mention_html()}! Я простой бот. Напиши мне что-нибудь!"
    )

async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    help_text = """
    Доступные команды:
    /start - начать работу
    /help - получить помощь
    
    Просто напиши сообщение, и я его повторю!
    """
    await update.message.reply_text(help_text)

async def echo(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_message = update.message.text
    await update.message.reply_text(f"Вы сказали: {user_message}")

def main():
    application = Application.builder().token(TOKEN).build()
    application.add_handler(CommandHandler("start", start_command))
    application.add_handler(CommandHandler("help", help_command))
    application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, echo))
    
    print("Бот запущен...")
    application.run_polling()

if __name__ == "__main__":
    main()
```

### Объяснение кода:

**1.** `import os` — для работы с переменными окружения

**2.** `import logging` — для логирования работы бота

**3.** `from dotenv import load_dotenv` — для загрузки переменных из .env файла

**4-5.** `from telegram import Update` и `from telegram.ext import (...)` — импорты библиотеки

**7.** `load_dotenv()` — загружает переменные из .env файла

**9-12.** `logging.basicConfig(...)` — настраивает формат логов

**13.** `logger = logging.getLogger(__name__)` — создает логгер для текущего файла

**15.** `TOKEN = os.getenv('BOT_TOKEN')` — получает токен из переменных окружения

**17-18.** `if not TOKEN:` — проверяет, что токен существует

**20-23.** `start_command` — обработчик команды /start

**25-30.** `help_command` — обработчик команды /help

**32-35.** `echo` — обработчик обычных сообщений

**37-43.** `main()` — основная функция: создает бота, добавляет обработчики, запускает

**45-46.** `if __name__ == "__main__":` — точка входа при запуске файла
## 8. Настройка .gitignore и повторный пуш

### Создаем файл `.gitignore`:
```
# Виртуальное окружение
.venv/
venv/

# Файл с environment variables
.env

# Файлы Python
__pycache__/
*.pyc
*.pyo
*.pyd

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

### Исправляем ошибку:

```bash
# Удаляем файл с токеном из истории Git
git rm --cached .env

# Добавляем .gitignore
git add .gitignore

# Создаем новый коммит
git commit -m "fix: Remove token and add .gitignore"

# Пушим исправления
git push
```

## 9. Итоги урока

### Что мы сделали:
1. ✅ Настроили Python-окружение с виртуальным окружением
2. ✅ Установили необходимые библиотеки
3. ✅ Создали Telegram-бота через BotFather
4. ✅ Написали простого эхо-бота с объяснением кода
5. ✅ Создали GitHub репозиторий
6. ✅ Осознали опасность публикации токенов
7. ✅ Научились использовать .env файлы для конфиденциальных данных
8. ✅ Настроили .gitignore для защиты секретов
9. ✅ Запушили безопасную версию кода

### Чему научились:
- Работать с виртуальными окружениями Python
- Использовать библиотеку python-telegram-bot
- Создавать базовых Telegram-ботов
- Работать с Git и GitHub
- Безопасно хранить конфиденциальные данные
- Правильно настраивать .gitignore

### Дальнейшие шаги:
- Изучить больше обработчиков и фильтров
- Добавить базу данных для бота
- Настроить вебхуки для production
- Изучить развертывание на сервере

Теперь у вас есть надежная основа для разработки Telegram-ботов! 🚀

## Анализ времени (60 минут):

**✅ Базовый план - ~45-50 минут:**

1. Подготовка (5-7 мин)
    
2. Установка библиотек (3-5 мин)
    
3. BotFather (3-5 мин)
    
4. Кодинг (15-20 мин)
    
5. GitHub (5-7 мин)
    
6. Ошибка с токеном (3 мин)
    
7. Исправление через .env (5 мин)
    
8. Gitignore + пуш (3 мин)
    
9. Итоги (3 мин)
    

**Остается 10-15 минут - можно добавить!**

## Что добавить для полноты:

### 🔥 Критически важно (5-7 минут):

**Демонстрация "что пошло не так" - найти токен на GitHub:**

bash

# Показать как кто-то может найти наш токен
git log --oneline
# Показать что токен остался в истории коммитов даже после удаления

**Решение - перегенерация токена:**

- Вернуться в @BotFather
    
- `/mybots` → выбрать бота → `API Token` → `Revoke current token` → `Generate new token`
    
- Обновить `.env` файл
    

### 💡 Полезные дополнения (выбрать 1-2):

**1. Добавить обработку ошибок (3 минуты):**

python

try:
    application.run_polling()
except Exception as e:
    logger.error(f"Ошибка запуска бота: {e}")

**2. Простой деплой на бесплатный хостинг (7 минут):**

python

# Добавить в конец main.py
if __name__ == "__main__":
    # Для локальной разработки
    main()
    
    # Для продакшена можно добавить:
    # keep_alive()  # если используем сервис типа pythonanywhere

**3. Создать requirements.txt (2 минуты):**

bash

pip freeze > requirements.txt

txt

python-telegram-bot==20.7
python-dotenv==1.0.0

**4. Добавить одну "фичу" в бота (5 минут):**

python

# Обработчик для команды /info
async def info_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    await update.message.reply_text(
        f"ID: {user.id}\n"
        f"Username: @{user.username}\n"
        f"First Name: {user.first_name}"
    )
# Добавить в main()
application.add_handler(CommandHandler("info", info_command))

### 🎯 Рекомендую добавить вот это:

**Приоритет 1 - Безопасность (7 минут):**

- Показать как найти старый токен в истории Git
    
- Показать процесс перегенерации токена в BotFather
    
- Объяснить почему это КРИТИЧЕСКИ важно
    

**Приоритет 2 - Практическое применение (5 минут):**

- `requirements.txt` - для воспроизводимости
    
- Обработка ошибок - для стабильности
    

## Оптимизированный план на 60 минут:

|Время|Этап|Действие|
|---|---|---|
|0-5|🚀|Введение + проверка Python + создание структуры|
|5-10|⚙️|Виртуальное окружение + установка библиотек|
|10-15|🤖|BotFather + получение токена|
|15-30|💻|Написание кода с подробным объяснением|
|30-32|🎯|**Тестирование бота** (отправка сообщений)|
|32-37|📚|GitHub + первый коммит|
|37-40|⚠️|**Демонстрация утечки токена**|
|40-45|🔧|Исправление через .env|
|45-48|🛡️|Gitignore + безопасный пуш|
|48-53|🔄|**Перегенерация токена + requirements.txt**|
|53-55|❌|Добавляем обработку ошибок|
|55-60|📝|Итоги + Q&A|