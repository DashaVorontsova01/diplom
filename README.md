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

## Работу выполнила: Дарья Воронцова поток:107.2

#                                Тест-план

## **Продукт**: Сайт: https://www.kinopoisk.ru/

## Раздел: Главная страница

## **Элементы:** 

- **Основные функции плеера**
- **Авторизация и регистрация**
- **Поиск и каталог**

## Виды тестирования: 

\-Smoke тестирование

\-Функциональное тестирование

\-Нефункциональное тестирование

\-Api-тестирование

\-Приёмочное тестирование

\-Окружение тестируемой среды: Operating System: Windows 10 Pro 64-bit, браузер Яндекс.

\-Отчёт о тестировании готового продукта

###   Инструменты для тестирования:

- Test IT
- Sitechko
- Postman
- ёжка

##                                                       Smoke - тестирование

<https://team-3es9.testit.software/projects/1/tests/52>

Логин - darya_work@inbox.ru

Пароль - Masterit@2025


[Test IT - 12_13_2025 18_06_19.xlsx 10474](attachment:/api/attachments.redirect?id=e76ca909-23f1-40c1-ba6b-994770bd5e38)


##                                                           Чек-листы

   **низкоуровневый функциональный**: 

## **Низкоуровневый функциональный**:  


[Sitechco.ru.pdf.docx 18724](attachment:/api/attachments.redirect?id=4fa26f7b-836c-4d72-a68f-db4d7d1dd7c2)

## Тест-ран

[Sitechco.ru (1) (2).docx 21796](attachment:/api/attachments.redirect?id=5bbcd12b-8bbd-4663-9f99-ad9248c5f0fe)


## **Высокоуровневый нефункциональный:**

[Sitechco.ru.docx 17861](attachment:/api/attachments.redirect?id=b57fc793-674b-4427-92d5-54ba02f456e8)

## Тест-ран

[Sitechco.ru(2).docx 20411](attachment:/api/attachments.redirect?id=1e21fdd0-0be7-45c1-aadc-2830d1c29549)


##                                          API-тест кейсы:

<https://docs.google.com/spreadsheets/d/10THbxEZhCwvP4WDRLODwINwv5Rg3ACKdcTqKv8gnmkI/edit?gid=0#gid=0>


[Курсовая №3.postman_collection.json 26233](attachment:/api/attachments.redirect?id=43cd3513-c49c-44da-a191-72f56e28bcd2)


 ![](/api/attachments.redirect?id=e417cc48-82a8-4bb0-88fd-167c8d546a38 "aspect=1")

## **Тест-ран:**


[Курсовая №3.postman_test_run(1) 14684](attachment:/api/attachments.redirect?id=fa221600-ca91-4725-85d5-90c3681ceb4b)

 ![](/api/attachments.redirect?id=05839c04-3ca2-4079-bde8-95c8b0c9182b "aspect=1")

##                                    Отчет о тестировании:

Проведено тестирование сайта https://www.kinopoisk.ru, в ходе которого были разработаны и проведены различные виды тестирования основного функционала. 

С помощью **Smoke-тестирования** проверена работа главных функций сайта:

1. Авторизация на сайте 
2. Поиск фильмов
3. Просмотр фильма через встроенный плеер.

   Составлены: 

   1\. тест-кейсы в Testit, выгрузки приложены; 

   2\. **низкоуровневый функциональный** чек-лист и **высокоуровневый нефункциональный** чек-лист ( UI/UX, доступности и кросс-браузерное) в Sitechco, выгрузки приложены; 

   3\. коллекция запросов в Postman (позитивные и негативные), выгрузки приложены.

   Проведены тестовые прогоны.

В ходе тестирования разного функционала  дефекты не обнаружены.

### Вывод о релизе:

**Kinopoisk.ru готов к релизу и коммерческому использованию: основные функции работают корректно, поиск и регистрация без проблем, а плеер обеспечивает базовый комфорт.**

**Платформа стабильна, функциональна и соответствует ожиданиям аудитории.**

  


