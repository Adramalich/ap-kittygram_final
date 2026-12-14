# Kittygram

Kittygram — приложение для публикации фотографий и достижений питомцев.
Nginx обслуживает React, статику и медиа, а запросы к API и админке
проксирует в Django/Gunicorn. Данные хранятся в PostgreSQL.

## Настройка

Скопируйте `.env.example` в `.env` и заполните
`POSTGRES_PASSWORD` и `SECRET_KEY` своими значениями. Для запуска готовых
образов также укажите `DOCKERHUB_USERNAME`. `.env` исключён из Git.

| Переменная | Назначение |
| --- | --- |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Имя базы, пользователь и пароль |
| `DB_HOST`, `DB_PORT` | Адрес PostgreSQL внутри Compose, по умолчанию `db:5432` |
| `SECRET_KEY` | Секретный ключ Django |
| `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS` | Режим отладки и разрешённые хосты через запятую |
| `DOCKERHUB_USERNAME` | Владелец образов на Docker Hub |

## Запуск из исходников

```bash
docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
docker compose ps -a
```

Приложение доступно на http://localhost:8001/, админка —
на http://localhost:8001/admin/. Сервис `frontend` копирует React-сборку
в общий том и завершается с кодом 0. Для создания администратора выполните
`docker compose exec backend python manage.py createsuperuser`.

## Публикация и запуск готовых образов

Добавьте в Secrets репозитория `DOCKERHUB_USERNAME` и `DOCKERHUB_TOKEN`.
Workflow запускает тесты Django и React. При пуше в `main` после успешных
тестов он публикует три образа для AMD64 и ARM64.

```bash
docker compose stop
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
docker compose -f docker-compose.production.yml exec backend python manage.py migrate
docker compose -f docker-compose.production.yml exec backend python manage.py collectstatic --noinput
docker compose -f docker-compose.production.yml ps -a
```

После запуска проверьте главную страницу, вход в админку и загрузку
изображения. Для проверок из папки `tests/` создайте `tests.yml` из
`tests.yml.example` с адресами и именами аккаунтов. Проверка структуры
сравнивает имя образа буквально. Перед её запуском укажите свой логин
Docker Hub в трёх значениях `image` production Compose либо прогоняйте
проверку на конфигурации, полученной через `docker compose config`.
