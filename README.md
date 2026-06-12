# Actividad: Observabilidad

### Levantar aplicaciones

```bash
docker compose up -d --build
```

### Destruir aplicaciones y su configuracion guardada

```bash
docker compose down -v
```

### Servicios y URLs

| Servicio      | URL                           | Notas                                  |
| ------------- | ----------------------------- | -------------------------------------- |
| Frontend      | http://localhost:8080         | Hello World + botones de tráfico/carga |
| Backend (API) | http://localhost:3001         | `/api/hello`, `/metrics`, `/load`      |
| Grafana       | http://localhost:3000         | admin / admin                          |
| Prometheus    | http://localhost:9090         | datasource ya provisionado             |
| Loki          | http://localhost:3100         | datasource ya provisionado             |
| Alloy (UI)    | http://localhost:12345        | estado del recolector de logs          |
| cAdvisor      | http://localhost:8081         | métricas por contenedor                |
| node-exporter | http://localhost:9100/metrics | métricas del host                      |

## 1. STACK LEVANTADO Y TODOS LOS SERVICIOS ACCESIBLES

Servicios corriendo en docker:

![docker](/images/01-dockerps.png)

| Servicio   | Evidencia                                |
| ---------- | ---------------------------------------- |
| Frontend   | ![Frontend](/images/02-frontend.png)     |
| Backend    | ![Backend](/images/03-backend.png)       |
| Grafana    | ![Grafana](/images/04-grafana.png)       |
| Prometheus | ![Prometheus](/images/05-prometheus.png) |

## 2. DASHBOARD CON PANEL DE CPU POR CONTENEDOR (UMBRAL EN 50%)

### Configuración usada:

- Fuente de Datos: Prometheus
- Nombre: CPU contenedor backend (%)
- Tipo: Time Series
- Unidad: Percent (0–100)
- Thresholds: 50
- Query:

```
rate(backend_process_cpu_seconds_total{job="backend"}[1m]) * 100
```

![cpu-contener](/images/06-contenedor.png)
![cpu-contener-g](/images/07-grafico-cpu-c.png)

## 3. DASHBOARD CON PANEL DE CPU DEL HOST

### Configuración usada:

- Fuente de Datos: Prometheus
- Nombre: CPU del host (%)
- Tipo: Time Series
- Unidad: Percent (0–100)
- Query:

```
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```

![cpu-contener](/images/08-host.png)
![cpu-contener-g](/images/09-host-g.png)

## 4. PANEL DE LOGS DE APLICACIÓN FUNCIONANDO (FILTRO POR NIVEL)

### Configuración usada:

- Fuente de Datos: Loki
- Nombre: Logs de aplicación (API + frontend)
- Tipo: Logs
- Filtro: ERROR
- Query:

```
{ tier="application"} | json | level = "ERROR"
```

![cpu-contener](/images/10-logs.png)
![cpu-contener-g](/images/11-logs-g.png)

## 5. PANEL DE LOGS DE INFRAESTRUCTURA FUNCIONANDO

### Configuración usada:

- Fuente de Datos: Loki
- Nombre: Logs de infraestructura
- Tipo: Logs
- Query:

```
{ tier="infrastructure"}
```

![cpu-contener](/images/12-logs-i.png)
![cpu-contener-g](/images/13-logs-i-g.png)

## 6. ALARMA DE CPU > 50% CONFIGURADA CORRECTAMENTE

### Configuración usada:

- Nombre: CPU backend > 50%
- Query:

```
rate(backend_process_cpu_seconds_total{job="backend"}[1m]) * 100
```

```
WHEN QUERY IS ABOVE 50
```

- labels: severity:warning
- pending period: 30s
- contact point name: backend-contact-point
- contact point tipo: webhook
- contact point url: http://backend:3001/alerts
- contact point method: POST

![cpu-contener-g](/images/14-alarm.png)
![cpu-contener-g](/images/15-level-behavior.png)
![cpu-contener-g](/images/16-notifications.png)
![cpu-contener-g](/images/17-contact-point.png)
![cpu-contener-g](/images/18-alarma-final.png)

## 7. EVIDENCIA DE LA ALARMA EN ESTADO FIRING TRAS GENERAR CARGA

1. Activacion de alarma en el front

![cpu-contener-g](/images/19-f.png)

2. Panel: CPU contenedor backend (%)

![cpu-contener-g](/images/20-panel-cpu-backend.png)

3. Alerta normal

![cpu-contener-g](/images/21-alerta-a.png)

4. Alerta pending

![cpu-contener-g](/images/22-alerta-p.png)

5. Alerta firing

![cpu-contener-g](/images/23-alerta-f.png)

6. Log disparado por webhook

![cpu-contener-g](/images/24-log.png)
