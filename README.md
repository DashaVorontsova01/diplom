# Проект автотестов для Кинопоиска

Описание проекта

Автоматизированные тесты для веб-сайта Кинопоиск и его API. Проект включает UI и API тесты для проверки функциональности платформы.
Предварительные требования

⦁	Установить Python 3.8+

⦁	Установить Chrome браузер (последняя версия)

⦁	Получить API ключ Кинопоиска (на api.kinopoisk.dev)
Установка

1.	Установить зависимости:

pip install -r requirements.txt

Режимы запуска тестов

1 Запустить только UI тесты

pytest -v -m ui

2 Запустить только API тесты

pytest -v -m api

3 Запустить все тесты

pytest -v

Запустить тесты с генерацией Allure отчета

pytest --alluredir=allure-results

allure generate allure-results -o allure-report --clean

allure open allure-report

Структура проекта

Diplom/

├── config.py

├── conftest.py

├── test_api.py

├── test_ui.py

├── requirements.txt

└── README.md

Ссылки

API документация Кинопоиска: https://api.kinopoisk.dev

Официальный сайт Кинопоиска: https://www.kinopoisk.ru