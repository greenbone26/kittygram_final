# Kittygram

Kittygram хранит карточки котов с фотографиями и достижениями. React обслуживает интерфейс, Django REST Framework предоставляет API, PostgreSQL хранит данные, Nginx принимает запросы.

## Локальный запуск

Скопируйте `.env.example` в `.env` и задайте собственные значения `POSTGRES_PASSWORD` и `DJANGO_SECRET_KEY`. Запустите из корня проекта:

```sh
docker compose up -d --build --wait
docker compose ps -a
```

Сайт откроется на http://localhost:9000/. Админка доступна на http://localhost:9000/admin/. Для создания администратора выполните:

```sh
docker compose exec backend python manage.py createsuperuser
```

Бэкенд применяет миграции и собирает статику перед запуском Gunicorn. Контейнер `frontend` копирует сборку в общий том `static` и завершается с кодом 0. Том `media` хранит загруженные фото, `pg_data` хранит данные PostgreSQL. Команда `docker compose down` сохраняет эти тома.

## GitHub Actions

При pull request и пуше в `main` workflow запускает Ruff, тесты Django и React и проверяет запуск контейнеров. После успешных проверок пуш в `main` публикует три публичных образа в Docker Hub с тегами `latest` и SHA коммита. После публикации workflow отправляет сообщение в Telegram. Если включён деплой, сообщение отправляется после успешного обновления сервера.

В настройках GitHub Actions задайте переменную `DOCKERHUB_USERNAME` и секреты `DOCKERHUB_TOKEN`, `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`. Для деплоя дополнительно задайте:

| Параметр | Тип | Значение |
| --- | --- | --- |
| `KITTYGRAM_DEPLOY_ENABLED` | Variable | `true` |
| `DEPLOY_HOST` | Variable | Публичный IP или имя сервера |
| `DEPLOY_USER` | Variable | SSH-пользователь с доступом к Docker |
| `DEPLOY_SSH_KEY` | Secret | Закрытый ключ автоматизации |
| `DEPLOY_KNOWN_HOSTS` | Secret | Проверенная запись ключа SSH-сервера в формате known_hosts |

Рабочий workflow находится в `.github/workflows/main.yml`. Его копия для сдачи находится в `kittygram_workflow.yml`.

## Сервер с Taski

1. Создайте `~/kittygram/.env` для пользователя деплоя на сервере. Возьмите за основу `.env.example`, задайте пароль и ключ, добавьте домен Kittygram в `DJANGO_ALLOWED_HOSTS` и его HTTPS-адрес в `DJANGO_CSRF_TRUSTED_ORIGINS`. Для HTTPS установите `DJANGO_SECURE_COOKIES=true`.
2. Направьте домены Kittygram и Taski на один IP. В установленном на сервере Nginx добавьте отдельный виртуальный хост Kittygram и выпустите для него TLS-сертификат. Используйте `nginx/host.conf.example` как пример проксирования на порт 9000. В виртуальном хосте, обслуживающем внешний IP, добавьте указанные в примере маршруты для `/kittygram` и `/kittygram/`.
3. После проверки конфигурации командой `sudo nginx -t` перезагрузите конфигурацию Nginx командой `sudo systemctl reload nginx`. GitHub Actions разместит `docker-compose.production.yml` в `~/kittygram`, загрузит образы по SHA нужного коммита и обновит контейнеры.

Для ручного запуска уже опубликованных образов скопируйте на сервер `docker-compose.production.yml` и выполните из `~/kittygram`:

```sh
export DOCKERHUB_USERNAME=your-dockerhub-user
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d --wait
```

## Автопроверка задания

Скопируйте `tests.yml.example` в `tests.yml` и заполните настоящее имя владельца репозитория, HTTPS-адреса проектов, имя Docker Hub и выданный `EDU_PROVISIONING_ID`. Установите зависимости в виртуальном окружении и выполните из корня:

```sh
python -m pip install -r backend/requirements.txt
python -m pytest
```

Тесты в `tests/` проверяют файлы проекта, публичные образы Docker Hub и доступность Kittygram и Taski.
