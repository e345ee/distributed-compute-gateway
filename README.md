# Распределенные вычисления

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=111111)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-1.27-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-2.54-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-11.2-F46800?style=for-the-badge&logo=grafana&logoColor=white)

Это небольшой стенд распределенной системы. Пользователь работает только с gateway: создает задачу через HTTP API, получает TCP-порт и подключается к нему. Сама задача запускается не на gateway, а в отдельном контейнере на одном из worker-узлов.

Проще говоря: gateway принимает запрос, выбирает свободный worker, worker поднимает контейнер с вычислителем, а gateway прокидывает TCP-трафик от пользователя до этого контейнера.

## Архитектура

![Схема архитектуры](./media/00_uml_scheme.png)

В системе есть несколько частей:

- `gateway` - единая точка входа. Хранит список workers и jobs, выбирает worker, выделяет порт и запускает TCP proxy.
- `worker` - внутренний сервис, который запускает и удаляет контейнеры с задачами через Docker.
- `job-runner` - контейнер с простой TCP-программой. Он отвечает на команды `ping`, `stats`, `load`, `stop`, `help`.
- `frontend` - простой веб-интерфейс для просмотра состояния системы.
- `Prometheus` и `Grafana` - мониторинг gateway, workers и активных jobs.

Пользователь не ходит напрямую в worker и job-runner. Снаружи видны только gateway API, frontend, мониторинг и диапазон TCP-портов для jobs.

## Как это работает

1. Пользователь отправляет `POST /api/jobs` на gateway.
2. Gateway смотрит зарегистрированные workers.
3. Выбирается worker с наименьшей загрузкой.
4. Gateway резервирует свободный порт из диапазона `5000-5099`.
5. Worker запускает отдельный контейнер `job-runner`.
6. Gateway запускает TCP proxy с выделенного порта на контейнер задачи.
7. Пользователь подключается к этому порту через `nc` или другой TCP-клиент.

Пример пути для одной задачи:

```text
client -> gateway:5000 -> TCP proxy -> job-runner:7001
```

На уровне TCP это два отдельных соединения: клиент соединяется с gateway, а gateway отдельно соединяется с job-runner.

![TCP-соединения через gateway](./media/04_tcpdump_overview.jpg)

Проверка сокетов показывает ту же картину:

![Активные TCP-сокеты](./media/09_tcp_sockets.jpg)

## Service discovery

Workers сами регистрируются на gateway после запуска:

```text
POST /internal/workers/register
```

Потом они регулярно отправляют heartbeat:

```text
POST /internal/workers/heartbeat
```

В heartbeat worker передает свой `worker_id`, capacity и текущее количество активных jobs. Если heartbeat долго не приходит, gateway считает worker недоступным и больше не отправляет на него новые задачи.

## API

Основные пользовательские endpoints:

```text
POST   /api/jobs
GET    /api/jobs
GET    /api/jobs/{job_id}
DELETE /api/jobs/{job_id}
GET    /api/workers
GET    /api/system/status
GET    /health
GET    /ready
GET    /metrics
```

После создания job gateway возвращает примерно такой ответ:

```json
{
  "job_id": "job-8f34f05916",
  "status": "running",
  "worker_id": "worker-2",
  "port": 5001,
  "protocol": "tcp",
  "connect": "tcp://localhost:5001"
}
```

Команды внутри TCP-сессии:

```text
ping
stats
load 1
help
stop
```

## Структура проекта

```text
.
├── docker-compose.yml
├── Makefile
├── gateway/
├── worker/
├── job-runner/
├── frontend/
├── monitoring/
├── load-tests/
├── media/
└── report/
```

## Как запустить

Нужны Docker, Docker Compose и Python 3.

Собрать образы:

```bash
docker compose build
```

Запустить проект:

```bash
docker compose up -d
```

Проверить контейнеры:

```bash
docker compose ps
```

Локальные адреса:

```text
Gateway API: http://localhost:18080
Frontend:    http://localhost:8081
Prometheus:  http://localhost:9090
Grafana:     http://localhost:3000
Job ports:   localhost:5000-5099
```

Проверить gateway:

```bash
curl http://localhost:18080/health
curl http://localhost:18080/ready
curl http://localhost:18080/api/workers
```

Создать задачу:

```bash
curl -X POST http://localhost:18080/api/jobs
```

Подключиться к задаче по TCP. Порт нужно взять из ответа gateway:

```bash
nc localhost 5000
```

Внутри соединения можно отправить:

```text
ping
stats
load 1
help
```

Удалить задачу:

```bash
curl -X DELETE http://localhost:18080/api/jobs/JOB_ID
```

## Тесты

Поставить зависимости для тестовых скриптов:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r load-tests/requirements.txt
```

Создать много jobs и посмотреть распределение по workers:

```bash
python3 load-tests/create_jobs.py --gateway http://localhost:18080 --count 30 --concurrency 5 --delete
```

Создать одну job и проверить TCP-команды:

```bash
python3 load-tests/tcp_test.py --gateway http://localhost:18080 --host localhost
```

То же самое можно запустить через Makefile:

```bash
make test-load
make tcp-test
```

## Остановка

Остановить сервисы:

```bash
docker compose down --remove-orphans
```

Остановить сервисы и удалить сохраненное состояние gateway:

```bash
docker compose down -v --remove-orphans
```

Если после ручных проверок остались контейнеры jobs:

```bash
docker rm -f $(docker ps -aq --filter label=distributed-computing-platform.job=true)
```
