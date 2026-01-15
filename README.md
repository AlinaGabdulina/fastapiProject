# FastAPI: Современный Backend с Развертыванием

FastAPI с асинхронной базой данных и готовой конфигурацией для продакшена.
Возможности проекта

✅ Готовый каркас для REST API на FastAPI

✅ Асинхронная работа с SQLite через SQLAlchemy

✅ Автоматическая документация OpenAPI (Swagger UI)

✅ Валидация данных с помощью Pydantic v2

✅ Конфигурация для разработки и продакшена

✅ Легкое развертывание на любом хостинге

# Быстрый старт
1. Настройка окружения
# Создание виртуального окружения
python -m venv venv

# Активация (Windows)
venv\Scripts\activate

# Активация (Linux/Mac)
source venv/bin/activate

2. Установка зависимостей
# Базовые зависимости
pip install fastapi uvicorn pydantic aiosqlite sqlalchemy

# Или с фиксированными версиями для стабильности
pip install -r requirements.txt

# Технологический стек
FastAPI (ASGI-фреймворк) - Высокая производительность, автоматическая документация
Pydantic v2 (Валидация данных) - Скорость, поддержка аннотаций типов, удобные схемы
SQLAlchemy 2.0 (ORM для работы с БД) - Асинхронность, гибкость, мощные запросы
aiosqlite (Драйвер SQLite) - Асинхронные операции с БД, не требует внешнего сервера
Uvicorn	(ASGI-сервер) - Производительность, поддержка HTTP/2, WebSockets

# Запуск приложения
Режим разработки (с авто-перезагрузкой)
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

Продакшен-режим
# С использованием Gunicorn (для Linux/Mac)
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker

# Или напрямую через Uvicorn
uvicorn app.main:app --host 0.0.0.0 --port 8000

