# Разработка

Запуск и зависимости описаны в [README](README.md#локальный-запуск).
Правила доступа и поведения — в [аналитике](docs/analysis.md),
границы кода — в [архитектуре](docs/architecture.md).
Для каждого модуля есть AGENTS.md с его владельцами и проверками.

- Начинайте с причины и владельца правила. Сохраняйте один актуальный контракт;
  не добавляйте слои, fallback или инфраструктуру без подтверждённой необходимости.
- При изменении REST обновляйте OpenAPI и потребителей согласованно.
  Сгенерированные интерфейсы, DTO и клиент появляются только в build.
- Используйте существующие компоненты и helpers. Новый экспорт, вариант или
  зависимость должны иметь реального потребителя.
- Изменяйте предметное правило вместе с проверкой на его публичной границе.
  Для SQL, транзакций и конкурентности используйте PostgreSQL; для интерфейса —
  существующие component/UI сценарии.
- Применённые миграции не переписывайте. Не меняйте схемы и хранимые форматы
  ради перестановки классов.
- Проверяйте ссылки, якоря и команды документации. Исторические планы находятся
  в [истории](docs/history.md); актуальное поведение задают владельческие документы.
- Включайте в commit только свои изменения. Секреты, зависимости, generated,
  build outputs и результаты прогонов оставляйте вне Git.
- Перед передачей укажите commit, выполненные проверки и границу публикации
  в [текущей стадии](docs/current-stage.md). Сборка и проверка публичной
  установки подтверждаются отдельно.

Проверка форматирования входит в build и не переписывает файлы автоматически.
Команды приведены в разделе «Проверки и форматирование».

## Локальная разработка

Из корня, после подготовки `.env` по [README](README.md#локальный-запуск):

```sh
docker compose -p system-integration-load -f compose.yml -f compose.load.yml --profile app build backend
docker compose -p system-integration-load -f compose.yml -f compose.load.yml --profile app build emulator
docker compose -p system-integration-load -f compose.yml -f compose.load.yml --profile app up -d --no-build --wait postgres backend emulator
corepack pnpm --dir frontend install --frozen-lockfile
corepack pnpm --dir frontend dev
```

Vite использует 127.0.0.1:19673 и проксирует API на 19680. Эмулятор —
19681, PostgreSQL — 19632. Если 19673 занят frontend-контейнером этого
тестового проекта, остановите его до запуска Vite. Для полного E2E верните
контейнерный frontend на этот порт.

Обычный Compose использует отдельные БД и порты 195xx. Проверки готовности —
`http://127.0.0.1:19580/actuator/health/readiness` и
`http://127.0.0.1:19581/actuator/health/readiness`.
`docker compose --profile app stop` останавливает сервисы.
`docker compose --profile app down` сохраняет том базы данных.

Для отдельной генерации контрактов:

```sh
sh ./gradlew :backend:openApiGenerate :backend:generateExchangeApi :emulator:openApiGenerate
corepack pnpm --dir frontend generate:api
```

## Проверки и форматирование

Для запуска PostgreSQL integrationTest по [инструкции](README.md#сборка-и-проверки)
в PowerShell загрузите только нужные переменные из Compose:

```powershell
$settings = docker compose --profile app config --format json | ConvertFrom-Json
foreach ($name in 'SI_TEST_DB_PASSWORD', 'SI_EMULATOR_TEST_DB_PASSWORD') {
    [Environment]::SetEnvironmentVariable($name,
        [string]$settings.services.postgres.environment.$name, 'Process')
}
```

Java проверяется Spotless/google-java-format, frontend — Prettier, ESLint
и TypeScript. Проверки стиля входят в сборку. Применение форматирования
запускается явно:

```sh
sh ./gradlew spotlessCheck
sh ./gradlew spotlessApply
corepack pnpm --dir frontend format:check
corepack pnpm --dir frontend format
```

В PowerShell вместо `sh ./gradlew` используйте `.\gradlew.bat`.
Настройки находятся в `.editorconfig`, `build.gradle`,
`.prettierrc.json`, `.prettierignore` и `.vscode/`.
