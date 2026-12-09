# Kittygram: Docker и CI/CD

Kittygram — приложение для публикации фотографий котиков. Пользователи могут
регистрироваться, входить по токену, добавлять и редактировать карточки котиков
с фотографией, годом рождения, цветом и достижениями. Django REST API,
React, PostgreSQL 13 и Nginx запускаются четырьмя сервисами Docker Compose.

## Запуск на localhost

Нужны Git, Docker Engine и Docker Compose v2.

```bash
git clone https://github.com/devoloperDima/kittygram_final.git
cd kittygram_final
cp .env.example .env
```

Замените `POSTGRES_PASSWORD` и `SECRET_KEY` в `.env` на случайные значения.
Файл `.env` исключён из Git и Docker build context.

```bash
docker compose up -d --build
docker compose exec backend python manage.py createsuperuser
```

Приложение: http://localhost:9000/; админка: http://localhost:9000/admin/.
Порт можно изменить переменной `GATEWAY_PORT`. Бэкенд автоматически выполняет
миграции и collectstatic перед запуском Gunicorn. Фронтенд копирует собранные
файлы в общий volume, Nginx раздаёт их и проксирует `/api/` и `/admin/`.

Три именованных volume сохраняют данные после пересоздания контейнеров:
`pg_data` — PostgreSQL, `static` — фронтенд и статика админки,
`media` — пользовательские фотографии. `docker compose down` сохраняет их;
добавление `-v` удалит данные. Каталоги со статикой и медиа доступны gateway
только для чтения. PostgreSQL и backend не публикуют порты на хост.

## Проверка

```bash
docker compose exec backend python manage.py check
docker compose exec backend python manage.py test cats
```

CI дополнительно выполняет `ruff==0.8.0 check backend/`, штатный React-тест
(`npm ci && CI=true npm test -- --watchAll=false`) и сборку всех трёх образов.
В workflow для ветки `main` образы собираются
только после успешного завершения тестов бэкенда и фронтенда.

## GitHub Actions и Docker Hub

Workflow хранится в `.github/workflows/main.yml`, его копия для проверки —
`kittygram_workflow.yml` в корне. Тесты запускаются при push в любую ветку, pull request в `main` или вручную
через Run workflow. Сборка и публикация образов разрешены только для `main`.
В pull request выполняются только тесты.

В **Settings → Secrets and variables → Actions** добавьте repository secrets:

| Секрет | Значение |
| --- | --- |
| `DOCKER_USERNAME` | Имя аккаунта Docker Hub |
| `DOCKER_PASSWORD` | Токен Docker Hub с правом записи образов |
| `TELEGRAM_TO` | ID личного чата с вашим ботом |
| `TELEGRAM_TOKEN` | Токен вашего Telegram-бота |

После добавления секретов перезапустите workflow. Он опубликует
`<DOCKER_USERNAME>/kittygram_backend`, `kittygram_frontend`, `kittygram_gateway`
с тегами `latest` и SHA коммита. Без Docker Hub secrets выполняется только
проверка сборки; отсутствие публикации явно показано в summary задания.

Для разрешения уведомлений установите repository variable
`ENABLE_TELEGRAM_NOTIFICATIONS=true` и предварительно начните диалог с ботом.
Уведомление отправляется после сборки и публикации всех трёх образов.
Без этой переменной отправка выключена.

## Запуск опубликованных образов

Укажите `DOCKER_USERNAME` и `IMAGE_TAG` в `.env`, затем:

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Этот Compose использует готовые образы без инструкций build. Для возврата
к предыдущей версии задайте её SHA в `IMAGE_TAG` и повторите команды.
Не запускайте обе конфигурации одновременно в одном каталоге.

## Объём учебного задания

Актуальный чек-лист курса требует работу на localhost, GitHub Actions и образы
в Docker Hub. Автоматический SSH-деплой на удалённый сервер не требуется.
В каталоге `tests/` шаблон также содержит старые проверки публичных HTTPS-доменов
Taski/Kittygram и Docker Hub. Для них нужны реальные внешние адреса и аккаунт;
они не заменяются фиктивными значениями localhost. Для локального backend
используйте команду `manage.py test cats`, указанную выше.
