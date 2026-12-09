# Мониторинг VM (ПР №14)

Стек: Prometheus v3.13.5, Grafana 13.2.4-ubuntu, Node Exporter v1.10.2,
cAdvisor v0.60.4, учебный контейнер demo (python:3.12-slim).

## Файлы
- `compose.yml` — описание стека (network_mode: host, тома prometheus-data/grafana-data).
- `prometheus.yml` — конфигурация scrape (jobs: prometheus, node, cadvisor).
- `datasources.yml` — provisioning источника Prometheus в Grafana (uid: prometheus-lab).
- `dashboard.json` — экспорт дашборда «DevOps VM — Chuvaev» (5 панелей).

## Запуск (на VM, в каталоге ~/monitoring)
    sudo docker compose up -d
    sudo docker compose ps

## Доступ с управляющего узла (WSL) — SSH-туннель
    ssh -N -o ExitOnForwardFailure=yes \
      -L 127.0.0.1:19090:127.0.0.1:9090 \
      -L 127.0.0.1:3000:127.0.0.1:3000 devops

Затем в браузере: http://127.0.0.1:19090 (Prometheus),
http://127.0.0.1:3000 (Grafana).

Пароль Grafana изменён и в репозиторий не попадает.
Данные хранятся в именованных томах; `down` их сохраняет, `down -v` — удаляет.
