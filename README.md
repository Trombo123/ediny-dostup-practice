# Единый доступ

## Описание проекта

Проект разработан в рамках производственной практики.
Цель — организация единого входа в локальные
веб-приложения с разграничением прав доступа.

## Используемые технологии

- Docker
- Docker Compose
- authentik
- PostgreSQL
- Grafana
- IT-Tools
- OAuth 2.0
- OpenID Connect
- Proxy Outpost

## Локальные адреса

- authentik: http://localhost:9000
- Grafana: http://grafana.test:3000
- IT-Tools: http://it-tools.test:9000

## Права доступа

| Группа | Grafana | IT-Tools |
| --- | --- | --- |
| Administrators | Да | Да |
| Employees | Нет | Да |

## Порядок запуска и настройки

1. Установить Docker Desktop и WSL 2.
2. Создать .env на основе .env.example.
3. Указать собственные секретные ключи.
4. Выполнить docker compose up -d.
5. Настроить локальные имена в файле hosts.
6. Выполнить первоначальную настройку authentik.
7. Создать группы Administrators и Employees.
8. Создать тестовых пользователей.
9. Подключить Grafana через OAuth 2.0 и OIDC.
10. Создать Proxy Provider для IT-Tools.
11. Подключить встроенный Proxy Outpost.
12. Настроить права доступа к приложениям.
13. Указать данные OAuth-клиента в .env.
14. Перезапустить Grafana и проверить вход.

## Проверка контейнеров

docker compose ps

## Остановка проекта

docker compose stop

## Безопасность

IT-Tools не имеет опубликованного порта.
Доступ осуществляется через Proxy Outpost.
Секретные ключи хранятся в локальном файле .env.
Файл .env исключён из Git-репозитория.

## Автор

Манойлин Максим Михайлович
Группа: 3ИСП-124по-об
