# ai-api-testing

API-регресія для публічного [Swagger Petstore](https://petstore3.swagger.io/) (OpenAPI 3.0):

- API: `https://petstore3.swagger.io/api/v3`
- OpenAPI: `https://petstore3.swagger.io/api/v3/openapi.json`

## Що тут є

```
collections/petstore-collection.json   Postman-колекція v2.1
results/                               JSON-результати прогонів (не комітяться)
reports/                               HTML-звіти (не комітяться)
.github/workflows/newman.yml           CI: запуск колекції в GitHub Actions
```

## Сценарій колекції

| # | Запит | Очікування (за OpenAPI) |
|---|-------|-------------------------|
| 1 | `POST /pet` — створити | 200, схема `Pet`, дані збігаються із запитом |
| 2 | `GET /pet/{petId}` | 200, схема `Pet`, дані збігаються зі створеними |
| 3 | `PUT /pet` — оновити name, status, tags | 200, схема `Pet`, оновлені значення |
| 4 | `GET /pet/{petId}` | 200, оновлення збережені, інші поля не втрачені |
| 5 | `DELETE /pet/{petId}` | 200 (Pet deleted) |
| 6 | `GET /pet/{petId}` — перевірка видалення | 404 (Pet not found) |
| 7 | `DELETE /pet/{petId}` — страхувальне прибирання | 200; виконується лише якщо крок 1–5 впав |

Особливості:

- `baseUrl` — змінна колекції (за замовчуванням публічний Petstore).
- `petId` генерується у pre-request кроку 1 (`Date.now() * 1000 + random`), тож фіксованих даних немає і паралельні прогони не конфліктують.
- На успішному шляху крок 7 пропускається (`setNextRequest(null)` на кроці 6). Якщо будь-який із кроків 1–5 повертає не 200, колекція одразу переходить до кроку 7 і видаляє створений запис.

## Як запустити

### Postman

`Import` → `collections/petstore-collection.json` → `Run collection`.

### Newman (CLI)

```bash
npm install -g newman newman-reporter-htmlextra

newman run collections/petstore-collection.json \
  --reporters cli,json,htmlextra \
  --reporter-json-export results/result.json \
  --reporter-htmlextra-export reports/index.html
```

Інший стенд:

```bash
newman run collections/petstore-collection.json --env-var "baseUrl=https://your-host/api/v3"
```

Код виходу newman не нульовий, якщо хоч одна перевірка впала, тому команду можна використовувати в CI.

## CI, розклад і звіт у GitHub Pages

Workflow **API regression (Newman)** (`.github/workflows/newman.yml`) має три job-и:
`jira-gate` -> `newman` -> `publish-report`.

| Запуск | jira-gate | newman | publish-report |
|--------|-----------|--------|----------------|
| `push` у `main` (змінено колекцію або workflow) | пропущено | так | так |
| Ручний запуск, `jira_gate = false` (за замовчуванням) | пропущено | так | так (на `main`) |
| За розкладом: щопонеділка о **07:00 UTC** | так | лише якщо є тікети | лише якщо newman відпрацював |
| Ручний запуск, `jira_gate = true` | так | лише якщо є тікети | лише якщо newman відпрацював |

- Падіння assertions не блокує публікацію звіту: `publish-report` виконується, якщо `newman` відпрацював (success або failure) і створив звіт. Якщо `newman` пропущено або скасовано, звіт не публікується.
- Звіт: https://viktorlukashchuk.github.io/ai-api-testing/ (оновлюється після кожного прогону на `main`).
- Артефакти запуску: `newman-report` (`result.json`) і `newman-html-report` (`index.html`). Підсумки assertions і знайдені тікети видно в Summary запуску.

### Jira-gate

Перед регресією за розкладом job `jira-gate`:

1. Перевіряє, що секрети `JIRA_EMAIL` і `JIRA_API_TOKEN` задані. Якщо ні, запуск **падає** з явною помилкою (не пропускається).
2. Перевіряє вхід через `GET /rest/api/3/myself`. Якщо відповідь не 200 або в ній немає дійсного акаунта (Jira може відповісти анонімно: 200 і 0 тікетів), job падає. Нуль тікетів без підтвердженого входу не вважається результатом.
3. Шукає тікети через `POST /rest/api/3/search/jql` за JQL:

   ```
   labels = "api-testing" AND status = "Ready for QA" ORDER BY key ASC
   ```

   Лейбл пишеться малими літерами через дефіс (як решта лейблів у проєкті, наприклад `international-payments`). Статус має точну назву `Ready for QA`. Змінити критерій можна в `JIRA_JQL` у `newman.yml`.
4. Виводить знайдені тікети з посиланнями в Summary запуску. Якщо тікетів немає, `newman` пропускається, а запуск лишається зеленим.

Адреса Jira (`JIRA_BASE_URL`) задана в `newman.yml`; це не секрет.

### Налаштування секретів (одноразово)

1. Створіть API-токен: https://id.atlassian.com/manage-profile/security/api-tokens -> **Create API token** (звичайний, не «with scopes»). Токен має належати акаунту, чий email ви вкажете в `JIRA_EMAIL`, і цей акаунт повинен бачити потрібні проєкти.
2. Збережіть секрети (PowerShell):

   ```
   gh secret set JIRA_EMAIL --repo ViktorLukashchuk/ai-api-testing --body "<email акаунта Atlassian>"
   gh secret set JIRA_API_TOKEN --repo ViktorLukashchuk/ai-api-testing
   ```

   Друга команда сама попросить значення: вставте токен у запит (його не буде видно в історії команд).

### Ручна перевірка gate

`Actions -> API regression (Newman) -> Run workflow`, прапорець **jira_gate** увімкнено:

- секретів немає: job `jira-gate` червоний, `newman` не запускається;
- секрети є, але тікетів немає: `jira-gate` зелений, `newman` пропущено;
- є тікет із лейблом `api-testing` у статусі `Ready for QA`: `jira-gate` зелений, `newman` і `publish-report` виконуються.

Запуск за розкладом працює лише з гілки за замовчуванням (`main`) і може запускатися з запізненням. У публічних репозиторіях GitHub вимикає schedule після 60 днів без активності; тоді його можна ввімкнути заново у вкладці Actions.

### Одноразове налаштування Pages

`Settings -> Pages -> Build and deployment -> Source: GitHub Actions`.
Без цього job публікації впаде з помилкою 404.

## Примітка

Petstore — спільний публічний демо-сервіс: дані можуть скидатися, а доступність не гарантується.
