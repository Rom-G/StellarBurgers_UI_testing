# Stellar Burgers — UI-тестирование

Автотесты пользовательского интерфейса сервиса [Stellar Burgers](https://stellarburgers.education-services.ru/):
регистрация, авторизация и навигация по конструктору. Проверки выполняются на UI-уровне, а тестовые
пользователи создаются и удаляются через API — прогоны не зависят от ручной подготовки данных.

Смежный проект: [юнит-тестирование сервиса](https://github.com/Rom-G/StellarBurgers_unit_testing) —
логика класса Burger в изоляции от зависимостей. Вместе проекты закрывают два уровня тестирования
одного приложения: изолированную логику и работу интерфейса в браузере.

## Технологии

![Java](https://img.shields.io/badge/Java-11-orange)
![Maven](https://img.shields.io/badge/Maven-3.8-blue)
![JUnit](https://img.shields.io/badge/JUnit-4.13.2-red)
![Selenium](https://img.shields.io/badge/Selenium-3.141.59-yellow)
![WebDriverManager](https://img.shields.io/badge/WebDriverManager-6.x-teal)
![RestAssured](https://img.shields.io/badge/RestAssured-5.x-green)
![Allure](https://img.shields.io/badge/Allure-2.35.3-green)

## Что покрыто

9 кейсов из 4 тестовых методов (за счёт параметризации):

- **Регистрация** — успешное создание пользователя и валидация пароля (минимум 6 символов);
- **Авторизация** — параметризованный тест покрывает 4 пути входа: через кнопку
  «Войти в аккаунт» на главной, через «Личный кабинет», из формы регистрации
  и из формы восстановления пароля;
- **Конструктор** — переход по вкладкам «Булки / Соусы / Начинки» с проверкой прокрутки.

API используется только в фикстурах `@Before` / `@After`: подготовка тестового
пользователя и очистка данных после прогона. API не является объектом тестирования.

## Ключевые решения

- **Page Object Model** — каждый экран описан отдельным классом (`BasePage`, `MainPage`, `LoginPage`, `RegistrationPage`, `AccountPage`, `RecoveryPage`);
- **DriverFactory** — создание драйвера и выбор браузера (Chrome / Firefox / Yandex Browser) инкапсулированы в одном классе, браузер задаётся параметром `-Dbrowser=`;
- **Steps-слой** — API-вызовы вынесены в `UserSteps` и переиспользуются в фикстурах;
- **Параметризация** — `@RunWith(Parameterized.class)`: один тестовый метод покрывает несколько путей сценария без дублирования кода;
- **WebDriverManager** — драйверы Chrome и Firefox скачиваются автоматически; драйвер Yandex Browser подключается по абсолютному пути (см. «Запуск»).

## Структура проекта

    src/test/java/ru.stellarburgers
    ├── api
    │   ├── client        — ApiClient: HTTP-клиент для фикстур
    │   ├── models        — модели запросов и ответов
    │   └── steps         — UserSteps: подготовка и очистка тестовых данных
    ├── data
    │   ├── LoginFlowType — enum точек входа в авторизацию
    │   └── UserData      — тестовые данные пользователя
    ├── factory
    │   └── DriverFactory — фабрика веб-драйверов
    ├── pageobjects       — Page Object'ы всех страниц
    └── tests
        ├── RegistrationTest
        ├── LoginFlowTest
        └── IngredientTransitionTest

## Как запустить

1. Требования: JDK 11, Maven 3.6+, установленный Chrome / Firefox / Yandex Browser.
2. Клонировать и запустить все тесты:

        git clone https://github.com/Rom-G/StellarBurgers_UI_testing.git
        cd StellarBurgers_UI_testing
        mvn -Dbrowser=chrome clean test

   Вместо `chrome` можно передать `firefox` или `yandex`.

3. Для Yandex Browser драйвер должен лежать в `C:/WebDriver/bin/yandexdriver.exe`
   (Windows); путь выносится в конфигурационный файл — см. «Планы».
4. Открыть отчёт Allure локально:

        mvn allure:serve

## Отчётность

Готовый отчёт последнего прогона — в папке `docs/allure-screenshots/`: дашборд с итогами
и детальный разбор теста с шагами, таймингами и API-вызовами.

![Дашборд Allure](docs/allure-screenshots/dashboard.png)

![Шаги теста в Allure](docs/allure-screenshots/test-steps.png)

## Результаты прогона

**9 из 9 кейсов пройдено (100%)** — Allure, 17.11.2026. Полная детализация по шагам
и таймингам — в [RUN_REPORT.md](docs/RUN_REPORT.md).

## Тест-документация

- [TEST_PLAN.md](TEST_PLAN.md) — сценарии, риски, ограничения;
- [RUN_REPORT.md](docs/RUN_REPORT.md) — результаты прогона.

## Планы

- [ ] Миграция на Selenium 4 (текущая 3.141.59 — EOL) и JUnit 5;
- [ ] Вынос пути к драйверу Yandex Browser в конфигурационный файл;
- [ ] CI (GitHub Actions) с автопрогоном и публикацией отчёта Allure.

## Контакты

Роман Данилов — [Telegram: @RVDanilov](https://t.me/RVDanilov) — rom-goldberg@ya.ru
