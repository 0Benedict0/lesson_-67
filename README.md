# Express + MongoDB + Docker Compose

1.  ```bash
    cd express-docker-mongo
    ```

2.  Поднимите контейнеры:

    ```bash
    docker-compose up --build
    ```

3.  Перейдите в браузере:
    👉 http://localhost:3000

Вы увидите сообщение:

```
Привет! Express работает в Docker с MongoDB 🚀
```

- Код синхронизирован через `volumes`, изменения в `app.js` применяются сразу.
- MongoDB доступна локально на порту `27017`.
