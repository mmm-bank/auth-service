---

### 2. `auth-service/README.md`

```markdown
# auth-service

Сервис регистрации, аутентификации пользователей и выпуска JWT-токенов.

## Стек

Go, `chi/v5`, PostgreSQL (`pgx/v5`), Redis (`go-redis/v8`), `bcrypt`, `jwt-go` (HS256).

## Эндпоинты (`:8080`)

- `POST /auth/register` — регистрация пользователя (`username`, `password`), хеширование пароля через `bcrypt` и сохранение в PostgreSQL.
- `POST /auth/login` — проверка учётных данных, генерация JWT (TTL 15 минут), сохранение сессии в Redis и возврат `{"token": "<jwt>"}`.

## Переменные окружения

| Переменная | Описание | Пример |
|---|---|---|
| `POSTGRES_URL` | Строка подключения к PostgreSQL (`user_db`) | `postgresql://user:password@postgres-auth:5432/user_db` |
| `REDIS_ADDR` | Адрес Redis для хранения сессий | `redis:6379` |
| `JWT_SECRET` | Секрет для подписи JWT (HS256) | `secret` |

## Запуск

```bash
docker build -t auth-service .
docker run -p 8081:8080 \
  -e POSTGRES_URL=... -e REDIS_ADDR=... -e JWT_SECRET=... \
  auth-service
```
