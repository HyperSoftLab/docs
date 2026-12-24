# Мониторинг Elasticsearch с использованием New Relic

Для мониторинга Elasticsearch 7.x и 8.x используйте инфраструктурный агент New Relic с интеграцией `nri-elasticsearch`.

### Шаг 1. Установка агента и интеграции

1. Настройте [инфраструктурный агент New Relic](/agent_installation_guide/Infra/infra_install.md) на отправку данных в GMONIT. В файле `/etc/newrelic-infra.yml` укажите адрес своего коллектора вместо `collector.example.org`.

```yaml
collector_url: https://collector.example.org/infra2/infra-api
identity_url: https://collector.example.org/infra2/identity-api
command_channel_url: https://collector.example.org/infra2/command-api
```

2. Установите интеграцию. В Debian или Ubuntu с подключённым репозиторием New Relic выполните следующие команды.

```bash
sudo apt-get update
sudo apt-get install nri-elasticsearch
```

### Шаг 2. Настройка доступа к Elasticsearch

1. Разрешите агенту доступ к HTTP API одного узла кластера (по умолчанию порт 9200).
2. Для сбора метрик нужен пользователь Elasticsearch с привилегией `monitor` на уровне кластера и всех индексов.
3. Передайте службе `newrelic-infra` имя пользователя и пароль из хранилища секретов. Добавьте переменные в раздел `passthrough_environment` файла `/etc/newrelic-infra.yml`.

```yaml
passthrough_environment:
  - ELASTIC_USER
  - ELASTIC_PASSWORD
```

### Шаг 3. Настройка интеграции

Создайте файл `/etc/newrelic-infra/integrations.d/elasticsearch-config.yml`. Укажите адрес и порт узла, окружение и путь к сертификату центра сертификации Elasticsearch.

```yaml
integrations:
  - name: nri-elasticsearch
    env:
      METRICS: true
      HOSTNAME: es.example.org
      PORT: 9200
      USERNAME: "{{ELASTIC_USER}}"
      PASSWORD: "{{ELASTIC_PASSWORD}}"
      USE_SSL: true
      CA_BUNDLE_FILE: /etc/newrelic-infra/es-ca.pem
      CLUSTER_ENVIRONMENT: production
    interval: 15s
    labels:
      role: elasticsearch
```

### Шаг 4. Перезапуск агента и проверка данных

Перезапустите агент и проверьте журнал.

```bash
sudo systemctl restart newrelic-infra
sudo journalctl -u newrelic-infra -n 100 --no-pager
```

Через несколько циклов сбора откройте **СУБД** за последние 15 минут.

- В таблице **Elasticsearch: кластеры** проверьте статус кластера и число узлов.
- В таблице **Elasticsearch: узлы** нажмите на имя узла и проверьте [графики](/modules/infra/es.md).

### Дополнительно

- [Документация New Relic по интеграции Elasticsearch](https://docs.newrelic.com/docs/infrastructure/host-integrations/host-integrations-list/elasticsearch/elasticsearch-integration/)
- [Передача переменных окружения в интеграции New Relic](https://docs.newrelic.com/docs/infrastructure/host-integrations/troubleshooting/pass-infrastructure-agent-parameters-host-integration/)
