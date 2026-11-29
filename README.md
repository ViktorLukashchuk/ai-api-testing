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

## CI та звіт у GitHub Pages

Workflow **API regression (Newman)** (`.github/workflows/newman.yml`) запускається на push у `main`
(коли змінюється колекція або сам workflow) і вручну через **Actions → Run workflow**.

Що він робить:

1. Запускає колекцію через Newman 6 (Node 20) з репортерами `cli`, `json`, `htmlextra`.
2. Завантажує артефакти: `newman-report` (`result.json`) і `newman-html-report` (`index.html`).
3. На `main` окремим job публікує HTML-звіт у GitHub Pages через `actions/deploy-pages`, **навіть якщо assertions впали** (job Newman у такому разі лишається червоним).

Звіт: https://viktorlukashchuk.github.io/ai-api-testing/ (оновлюється після кожного прогону на `main`).
Короткі підсумки (assertions total/failed) також видно у Job summary запуску.

### Одноразове налаштування Pages

`Settings → Pages → Build and deployment → Source: GitHub Actions`.
Без цього job публікації впаде з помилкою 404.

## Примітка

Petstore — спільний публічний демо-сервіс: дані можуть скидатися, а доступність не гарантується.
