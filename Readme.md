# 🔑 Главные изменения в коде (для справки):

 - cluster.name унифицирован в opensearch-cluster (в оригинале у es-master-1 было elk-stage, а у остальных elk-demo — это не дало бы им объединиться в кластер).
- ES_JAVA_OPTS → OPENSEARCH_JAVA_OPTS.
- Пути томов: /usr/share/elasticsearch/data → /usr/share/opensearch/data.
- xpack.security.enabled=false → DISABLE_SECURITY_DASHBOARDS_PLUGIN=true + DISABLE_INSTALL_DEMO_CONFIG=true.
- Kibana заменена на opensearch-dashboards, а переменная ELASTICSEARCH_HOSTS на OPENSEARCH_HOSTS.
- Образ Logstash заменен на версию с нативным плагином вывода в OpenSearch.