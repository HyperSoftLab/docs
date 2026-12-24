# Мониторинг MongoDB с использованием OpenTelemetry

В примере используется OpenTelemetry Collector Contrib 0.167.0 и MongoDB 4.4 или выше с TLS.

### Шаг 1. Настройка доступа к MongoDB

1. Убедитесь, что из контейнера OpenTelemetry Collector доступны MongoDB (по умолчанию порт 27017) и коллектор GMONIT.
2. Для сбора метрик нужен пользователь MongoDB с ролью `clusterMonitor` в базе `admin`.
3. Сохраните сертификат центра сертификации MongoDB в файле `otelcollector/mongo-ca.pem`.

### Шаг 2. Настройка OpenTelemetry Collector

Создайте файл `otelcollector/otelcol-config.yml`. Укажите адрес MongoDB, уникальное имя сервера в `service.name` и адрес коллектора GMONIT с путём `/otlp`.

```yaml
receivers:
  mongodb/orders:
    hosts:
      - endpoint: mongo.example.org:27017
    username: ${env:MONGO_USER}
    password: ${env:MONGO_PASSWORD}
    collection_interval: 30s
    tls:
      ca_file: /etc/otelcol-contrib/mongo-ca.pem

processors:
  attributes/orders:
    actions:
      - key: service.name
        action: upsert
        value: orders-mongodb
      - key: db.type
        action: upsert
        value: mongodb
  cumulativetodelta: {}

exporters:
  otlphttp/gmonit:
    endpoint: https://collector.example.org/otlp
    encoding: json

service:
  pipelines:
    metrics/orders:
      receivers: [mongodb/orders]
      processors: [attributes/orders, cumulativetodelta]
      exporters: [otlphttp/gmonit]
```

### Шаг 3. Запуск OpenTelemetry Collector

Добавьте сервис в `compose.yml`. В `MONGO_USER` укажите пользователя из шага 1. Передайте пароль через переменную окружения `MONGO_PASSWORD` из хранилища секретов.

```yaml
services:
  otelcollector:
    image: otel/opentelemetry-collector-contrib:0.167.0
    restart: unless-stopped
    command: ["--config=/etc/otelcol-contrib/config.yaml"]
    environment:
      MONGO_USER: gmonit_monitor
      MONGO_PASSWORD: ${MONGO_PASSWORD:?Set MONGO_PASSWORD}
    volumes:
      - ./otelcollector/otelcol-config.yml:/etc/otelcol-contrib/config.yaml:ro
      - ./otelcollector/mongo-ca.pem:/etc/otelcol-contrib/mongo-ca.pem:ro
```

В каталоге с `compose.yml` проверьте конфигурацию и запустите сервис.

```bash
docker compose run --rm otelcollector validate --config=/etc/otelcol-contrib/config.yaml
docker compose up -d otelcollector
docker compose logs --tail=100 otelcollector
```

### Шаг 4. Проверка данных в GMONIT

1. Через несколько циклов сбора откройте **СУБД** за последние 15 минут и нажмите на имя сервера в таблице **MongoDB**.
2. На вкладке **Обзор** проверьте соединения и операции, на вкладке **База данных** — имена и размеры баз.

### Дополнительно

- [Поддержка OpenTelemetry в GMONIT](/extra_features/otel.md)
- [Документация приёмника MongoDB](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/receiver/mongodbreceiver/README.md)
