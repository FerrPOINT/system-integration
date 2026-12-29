<p align="center">
  <img src="docs/assets/project-mark.svg" width="92" height="92" alt="Логотип обмена с внешней системой" />
</p>

<h1 align="center">Обмен с внешней системой</h1>

**Проект демонстрирует отказоустойчивый асинхронный обмен заданиями между
независимыми системами по REST.** Реализован Transactional Outbox с хранением
очереди в PostgreSQL, идемпотентной доставкой, ограниченными повторами,
восстановлением после перезапуска и сверкой результата.

Архитектура состоит из модульного Spring Boot backend, независимого Spring Boot
эмулятора внешней системы и React frontend. У каждого Java-приложения своя БД
в PostgreSQL. REST-контракты описаны в OpenAPI, интерфейсы и API-клиент
генерируются при сборке.

<p align="center">
  <img src="https://img.shields.io/badge/Java-25-3B6C8E?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4.1" />
  <img src="https://img.shields.io/badge/PostgreSQL-18-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 18" />
  <img src="https://img.shields.io/badge/React-19-087EA4?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-7-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 7" />
  <img src="https://img.shields.io/badge/OpenAPI-3.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white" alt="OpenAPI 3.1" />
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
</p>

<p align="center">
  <a href="#локальный-запуск">Быстрый старт</a> ·
  <a href="#архитектура">Архитектура</a> ·
  <a href="#проверка-основного-сценария">Демонстрация</a> ·
  <a href="#результаты-тестирования">Тестирование</a> ·
  <a href="docs/original-specification.md">Исходное ТЗ</a>
</p>

## Результаты тестирования

### Нагрузочный тест NF08

**5 000 исходных записей · 20 параллельных клиентов · 2 CPU / 4 ГиБ RAM** —
общий лимит для backend, PostgreSQL, эмулятора и frontend. Генератор нагрузки
запущен на Firebat1 вне лимита контейнеров и обращался к локальному HTTP API.

После 30 секунд прогрева — 120 секунд измерения. В равных долях выполнялись
четыре реальные операции API: чтение списка с фильтром и пагинацией,
чтение карточки, создание задания и изменение его названия. Эмулятор работал
в штатном режиме, сценарии сбоев проверялись отдельно.

| Показатель | Требование ТЗ | Результат |
| --- | ---: | ---: |
| p95 чтения | ≤ 2 с | **98,26 мс** |
| p95 изменения | ≤ 3 с | **98,68 мс** |
| Запросы / ошибки | — | **52 893 / 0** |

p95 от создания до внешнего исполнения — 68,81 с в этом же прогоне.
После окончания нагрузки очередь полностью опустела, сверка подтвердила
отсутствие потерь и повторного исполнения.
[Методика и команды NF08](tests/load/README.md).

### Функциональные и аварийные проверки

Зафиксированный релиз `15c4bda` прошёл 287 Java-тестов (140 с PostgreSQL),
88 сквозных браузерных сценариев и 10 сценариев восстановления.
Проверены права доступа, повторы, конкурентные команды и целостность данных.
[Полный отчёт приёмки](docs/current-stage.md).

### Оптимизация

- SQL-планы и индексы проверены через EXPLAIN.
- Очередь захватывается через SKIP LOCKED с ограничением параллелизма.
- Приём и публикация результатов выполняются ограниченными пачками.
- Включены виртуальные потоки Java и настроены пулы соединений.
- Кэш чтений изолирован по сессии, JS/CSS сжимаются при сборке.

[Решения по производительности](docs/exchange-performance-plan.md) ·
[Общий аудит](docs/general-audit.md)

## Архитектура

```mermaid
flowchart LR
    UI["Frontend · React / Nginx<br/>Инициатор и оператор"] -->|"REST"| B["Backend · Spring Boot<br/>API и фоновые задачи"]
    B -->|"PUT / GET"| E["Эмулятор · Spring Boot<br/>API и исполнение"]
    B -->|"SQL"| D[("PostgreSQL<br/>si_app")]
    E -->|"SQL"| ED[("PostgreSQL<br/>si_emulator")]
```

| Компонент | Ответственность |
| --- | --- |
| [frontend/](frontend/) | React, пользовательские экраны, клиент API и изолированный кэш React Query. |
| [backend/](backend/) | Бизнес-правила, авторизация, транзакции, очередь доставки и сверка. |
| [emulator/](emulator/) | Независимое исполнение, публикация результатов и имитация сбоев. |
| [contracts/](contracts/) | Два OpenAPI-контракта для внутреннего и внешнего REST. |
| [seed/](seed/) · [tests/](tests/) | Демоданные, автотесты и нагрузочные сценарии. |

Две прикладные базы работают на одном PostgreSQL с отдельными ролями.
`si_app` хранит задания, outbox, историю и разборы,
`si_emulator` — внешние операции и ленту результатов.

В backend и эмуляторе выделены controller, service, repository и mapper.
Предметная модель независима от Spring. Spring Data JDBC используется для
обычных чтений, явный SQL через JdbcTemplate — для транзакционных команд,
захвата очереди и сложных выборок.

### Как проходит задание

```mermaid
sequenceDiagram
    actor U as Инициатор
    participant B as Backend
    participant D as БД приложения
    participant E as Эмулятор

    U->>B: Создать задание
    B->>D: Задание, outbox,<br/>история и квитанция
    D-->>B: COMMIT
    B-->>U: 201 Created · номер задания
    B->>D: Захват операции и фиксация попытки
    D-->>B: operationId · COMMIT
    B->>E: PUT /operations/{operationId}
    E-->>B: 202 Accepted
    B->>D: Доставка подтверждена
    Note over E: Одно исполнение<br/>Результат в БД
    B->>E: GET /result-events
    E-->>B: Результат с версией
    B->>D: Статус + история + курсор · COMMIT
    U->>B: Открыть карточку
    B-->>U: Доставка и результат исполнения
```

При недоступности исполнителя очередь сохраняется. Повтор с тем же
`operationId` подтверждает уже принятую внешнюю операцию. После
исчерпания попыток оператор выполняет сверку и принимает решение.
[Подробные схемы и модель данных](docs/architecture.md).

## Что демонстрирует решение

| Сценарий | Механизм |
| --- | --- |
| Надёжная доставка | Transactional Outbox — задание и обязательство отправки сохраняются одной транзакцией. |
| Потеря ответа и повтор | Идемпотентность команд и внешний идентификатор операции защищают от повторного исполнения. |
| Запоздалые результаты | Версии снимков и проверка переходов защищают актуальное состояние от отката. |
| Недоступность и рестарт | Сохранённая очередь, захваты с ограниченным сроком и пять автоматических попыток на серию. |
| Расхождение | Сверка сохраняет оба снимка, причину решения, автора и историю действий. |
| Разграничение доступа | Spring Security, серверные проверки владельца и роли, сессионные cookie и CSRF-защита. |

## Технологии и контракты

| Уровень | Технологии |
| --- | --- |
| Backend и эмулятор | Java 25, Spring Boot 4.1.2, Spring Web, Security, Data JDBC, Actuator, виртуальные потоки |
| Данные | PostgreSQL 18.7, Flyway, JdbcTemplate, HikariCP |
| Frontend | React 19, TypeScript 7, Vite 8, TanStack Query, React Router, Radix UI |
| Сборка | Gradle 9.9.1, MapStruct 1.6.3, Lombok 1.18.48, Node.js 26, pnpm 12.19 |
| API | OpenAPI 3.1, OpenAPI Generator, Orval |
| Проверки и запуск | JUnit, ArchUnit, Playwright, Spotless, Prettier, ESLint, Nginx, Docker Compose |

Контракты — источник истины для HTTP. Из схем при сборке генерируются
Spring MVC-интерфейсы и DTO для Java, типы и Fetch-клиент для frontend.
Результаты генерации находятся в `build/`.

- [Внутренний API приложения](contracts/internal-api.openapi.yaml)
- [Внешний API эмулятора](contracts/external-exchange.openapi.yaml)

## Локальный запуск

Понадобятся Docker с Compose plugin и Node.js 26 с Corepack для демоданных
и тестового runner. JDK 25 нужен при сборке Java вне Docker.

1. В корне клонированного репозитория скопируйте `.env.example` в `.env` и задайте шесть разных локальных
   паролей. `SI_DEMO_PASSWORD` должен содержать минимум 12 символов.
2. Из корня репозитория запустите приложения:

   ```sh
   docker compose --profile app build backend
   docker compose --profile app build emulator
   docker compose --profile app build frontend
   docker compose --profile app up -d --wait
   ```

3. Flyway применит миграции, приложение создаст отсутствующие демоучётки.
   Откройте [http://localhost:19573](http://127.0.0.1:19573/).

| Логин | Роль |
| --- | --- |
| `initiator.one` | Инициатор |
| `initiator.two` | Инициатор |
| `operator` | Оператор |

Пароль для локальных учёток — значение `SI_DEMO_PASSWORD` при первом
создании. Для входа нужен современный браузер с Web Locks.

### Демонстрационные данные

Большой набор содержит 1 240 заданий, 150 разборов, 1 360 сверок и 6 813
событий истории. Он загружается в настоящие БД приложения и эмулятора.

После запуска обычного локального Compose:

```sh
SI_SEED_TARGET=demo node --env-file=.env tests/demo.mjs seed
SI_SEED_TARGET=demo node --env-file=.env tests/demo.mjs verify-seed
```

В PowerShell сначала задайте `$env:SI_SEED_TARGET = 'demo'`, затем запустите
те же команды `node` без префикса. Подробности — в [инструкции seed](seed/README.md).

### Проверка основного сценария

Интерфейс поддерживает три темы, адаптивные карточки, фильтры и пагинацию.
Права инициаторов и операторов проверяются на сервере.

1. Войдите под `initiator.one`, создайте задание на 25 единиц. Убедитесь,
   что номер присвоился автоматически, а доставка и исполнение видны отдельно.
2. Переименуйте задание и проверьте историю. Под `initiator.two` чужое
   задание должно быть недоступно и в реестре, и по прямому адресу.
3. Под `operator` откройте разбор и сохранённую сверку. Проверьте снимки
   и доступные решения с указанием причины.
4. Для проверки реальных сбоев запустите шесть живых сценариев на
   [отдельном QA-стенде](tests/README.md#демосценарии-на-qa).

Публичная выкладка проекта была проверена 18 ноября 2026 года. Прежний
демонстрационный адрес сейчас используется другим приложением.
Для самостоятельной проверки предусмотрен локальный запуск.

## Сборка и проверки

Команды из корня репозитория. В PowerShell используйте `.\gradlew.bat`
вместо `sh ./gradlew`.

```sh
corepack pnpm --dir frontend install --frozen-lockfile
corepack pnpm --dir tests install --frozen-lockfile
corepack pnpm --dir tests typecheck
sh ./gradlew --no-daemon --max-workers=1 :backend:check :emulator:check :backend:bootJar :emulator:bootJar
corepack pnpm --dir frontend build
corepack pnpm --dir frontend test:api
corepack pnpm --dir frontend test:assets
corepack pnpm --dir tests test:seed
```

Для PostgreSQL integrationTest запускайте только тестовую БД на 19632,
с остановленными backend и emulator тестового стенда:

```sh
docker compose -p system-integration-load -f compose.yml -f compose.load.yml --profile app stop backend emulator
docker compose -p system-integration-load -f compose.yml -f compose.load.yml --profile app up -d --wait postgres
```

Передайте `SI_TEST_DB_PASSWORD` и `SI_EMULATOR_TEST_DB_PASSWORD` из локального
`.env` в окружение процесса Gradle. Для POSIX shell используйте
`set -a; . ./.env; set +a`. В PowerShell воспользуйтесь
[инструкцией разработки](CONTRIBUTING.md#проверки-и-форматирование).

```sh
sh ./gradlew --no-daemon --max-workers=1 :backend:integrationTest :emulator:integrationTest
```

[Полная последовательность тестов](tests/README.md) включает API, UI,
восстановление, SQL и нагрузку. Форматирование и Vite dev-режим описаны
в [CONTRIBUTING.md](CONTRIBUTING.md).

## Допущения

- Номер задания формируется PostgreSQL, пропуски в последовательности допустимы.
  Создатель остаётся владельцем, название можно менять независимо от отправки.
- Количество — 1–1 000. Демонстрационное бизнес-правило эмулятора — успех до
  100 включительно, свыше 100 возвращается бизнес-отказ.
- Все даты в UTC, период задаётся включительным началом и исключительным концом.
  Дедлайна у задания нет. Формат внешнего времени — RFC 3339 с секундами и UTC.
- Ответственного за разбор можно изменить через передачу ответственности.
  Каждая передача сохраняется в истории.
- Пять автоматических вызовов на серию, включая PUT, GET и прерванные захваты.
  Интервалы — 2/5/15/60 с. Новую серию разрешает оператор после свежей сверки
  с тем же ID операции.
- Название и причина ограничены 160 и 500 Unicode code points. Правила
  валидации изложены в [документе архитектуры](docs/architecture.md#валидация-на-границах).
- Общий разбор ленты закрывается с причиной и автором. После исправления
  источника чтение возобновляется перезапуском backend с сохранённого курсора.

Проверена одиночная установка. Сессии находятся в памяти backend, поэтому после
его перезапуска нужен повторный вход. Результаты нагрузочных тестов относятся
к заданному профилю. [Границы проверки](docs/current-stage.md#ограничения).

## Документация

| Документ | Назначение |
| --- | --- |
| [Исходное ТЗ](docs/original-specification.md) · [Требования](docs/requirements.md) | Задание и соответствие реализации |
| [Аналитика](docs/analysis.md) · [Архитектура](docs/architecture.md) | Бизнес-правила, модель и потоки данных |
| [Тесты](docs/test-cases.md) · [Результаты](docs/current-stage.md) | Критерии приёмки, тесты, версия и ограничения |
| [Роадмап](docs/roadmap.md) · [История решений](docs/history.md) | Этапы работ и принятые решения |
| [Разработка](CONTRIBUTING.md) · [Развёртывание](deploy/README.md) · [Безопасность](SECURITY.md) | Инструкции для разработчика и эксплуатации |
