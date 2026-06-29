# Microproyecto 2 - Servicios Telematicos

Despliegue de una aplicacion web Flask + MySQL detras de un proxy Apache con SSL,
empaquetada con Docker y Docker Compose, mas monitoreo con Prometheus, Node Exporter y Grafana.

## Estructura del repositorio

```
docker/
  Dockerfile          -> imagen de la app Flask
  docker-compose.yml  -> orquestacion de los 3 contenedores (db, app, apache)
  init.sql            -> script de inicializacion de la base de datos MySQL
  webapp/             -> codigo fuente de la aplicacion Flask
  apache/
    Dockerfile        -> imagen de Apache con mod_ssl y mod_proxy
    httpd.conf         -> configuracion de Apache (reverse proxy + redirect HTTP->HTTPS)

monitoring/
  prometheus.yml          -> configuracion de scrape jobs (prometheus + node_exporter)
  prometheus.service      -> unidad systemd para Prometheus
  node_exporter.service   -> unidad systemd para Node Exporter
```

## Despliegue de la aplicacion (Docker Compose)

```bash
cd docker/
sudo docker-compose up -d --build
```

La app queda disponible en `https://<IP_DEL_SERVIDOR>` (HTTP redirige automaticamente a HTTPS).

## Generacion del certificado SSL autofirmado

Los certificados no se incluyen en este repositorio por seguridad. Para generarlos:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout apache/certs/server.key \
  -out apache/certs/server.crt \
  -subj "/C=CO/ST=Valle/L=Cali/O=UAO/OU=Telematica/CN=<IP_DEL_SERVIDOR>"
```

## Monitoreo (Prometheus + Node Exporter + Grafana)

1. Prometheus corre como servicio systemd en el puerto 9090, con scrape jobs hacia si mismo
   y hacia Node Exporter (puerto 9100).
2. Node Exporter expone metricas del sistema (CPU, memoria, disco, red) en el puerto 9100.
3. Grafana (puerto 3000) se conecta a Prometheus como data source y usa el dashboard
   comunitario "Node Exporter Full" (ID 1860) para visualizar las metricas.

## Autor

Lizeth Londono Marin - Servicios Telematicos - UAO
