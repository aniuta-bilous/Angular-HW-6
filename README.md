# Angular HW 6 — Завантаження курсів через HTTP

## Запуск

У **двох окремих терміналах**:

```bash
# 1. Mock API (порт 3000)
npm run json-server

# 2. Angular застосунок
npm start
```

Відкрийте http://localhost:4200 — сторінка `CoursesHttpPage` завантажить курси з `GET http://localhost:3000/courses`.

## Структура

- `db.json` — тестові дані для json-server
- `src/app/models/course.model.ts` — типізація `Course`
- `src/app/services/courses-http.service.ts` — HTTP-сервіс (Observable)
- `src/app/pages/courses-http-page/` — сторінка зі станами loading / error / success
