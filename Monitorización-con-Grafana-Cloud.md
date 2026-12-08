# Práctica 5 · Monitorización con Grafana Cloud

Dashboard de salud del backend de **Lost&Found UEx** con OpenTelemetry y Grafana Cloud.

- **Dashboard público (sin iniciar sesión):** https://slimsandpiper2491.grafana.net/public-dashboards/8522e4872fa141038c318a5d19997193
- **JSON del Dashboard:** [`monitoring/dashboard.json`](https://github.com/UniExtremadura/Proyecto_GC05/blob/feature/Practica-5-Monitorizacion-Grafana/monitoring/dashboard.json). Está en la rama `feature/Practica-5-Monitorizacion-Grafana`; al integrarla quedará en `develop`.
- **Stack de Grafana Cloud:** `slimsandpiper2491` (región `eu-west-3`). El servicio se identifica como `service.name = lostfound-gc05-backend`.

![Dashboard con tráfico real](images/grafana-dashboard-gc05.png)

*Captura del 08/12/2026 a las 14:40, rango de los últimos 30 minutos y tráfico generado con `npm run trafico`.*

---

## 1. Arquitectura

```
Navegador / script de tráfico
          │ HTTP
          ▼
Monolito Express 5 + React (Node.js 22)  ──SQL──►  PostgreSQL
  └─ OpenTelemetry (monitoring/otel.mjs)
          │ OTLP http/protobuf, cada 10 s
          ▼
Grafana Cloud (gateway OTLP)
  ├─ Métricas → Mimir/Prometheus  (grafanacloud-slimsandpiper2491-prom)
  ├─ Logs     → Loki              (grafanacloud-slimsandpiper2491-logs)
  └─ Trazas   → Tempo
          ▼
Dashboard «GPS · GC05 · Lost&Found · Salud del backend»
```

- **No se ha cambiado el código de la aplicación.** La instrumentación se carga al arrancar Node, con `npm run start:otel`:

  ```
  node --env-file=.env --import ./monitoring/otel.mjs server/src/index.js
  ```

- **`monitoring/otel.mjs` hace tres cosas:**
  1. Registra el hook de ESM de OpenTelemetry. El proyecto usa `import`, y sin ese hook Express y `pg` no se instrumentan (ver [problemas](#6-problemas-encontrados)).
  2. Arranca `@opentelemetry/auto-instrumentations-node`, que instrumenta HTTP, Express, `pg` y el runtime de Node.
  3. Emite un log por cada petición a `/api/…` con el método, la ruta, el código de estado y la duración. El nivel es `INFO` si va bien, `WARN` con 4xx y `ERROR` con 5xx. Se engancha al canal de diagnóstico de `node:http`.
- **Dependencias nuevas:** `@opentelemetry/api` y `@opentelemetry/auto-instrumentations-node`.

## 2. Configuración

Las variables van en el `.env` de cada persona, que **no se sube al repositorio**. El token de Grafana **no se publica nunca**: aquí aparece como `<TOKEN>`.

```dotenv
OTEL_SERVICE_NAME=lostfound-gc05-backend
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=practica,service.version=1.0.0
OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic%20<TOKEN>
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_METRICS_EXPORTER=otlp
OTEL_TRACES_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_METRIC_EXPORT_INTERVAL=10000
OTEL_SEMCONV_STABILITY_OPT_IN=http
OTEL_NODE_DISABLED_INSTRUMENTATIONS=fs,dns,net
OTEL_NODE_RESOURCE_DETECTORS=env,host,os,process
```

| Variable | Para qué sirve |
|---|---|
| `OTEL_EXPORTER_OTLP_HEADERS` | `<TOKEN>` es `base64(<ID de instancia>:<token de acceso>)`. Se genera en *Grafana Cloud → Connections → OpenTelemetry (OTLP)*. El espacio tras `Basic` se escribe `%20` |
| `OTEL_METRIC_EXPORT_INTERVAL` | Envía las métricas cada 10 s en lugar de cada 60 s, para que el Dashboard se mueva con fluidez |
| `OTEL_SEMCONV_STABILITY_OPT_IN=http` | Usa los nombres estables de métricas HTTP: `http_server_request_duration_seconds`, con las etiquetas `http_route` y `http_response_status_code` |
| `OTEL_NODE_DISABLED_INSTRUMENTATIONS` | Desactiva las instrumentaciones de sistema de archivos, DNS y sockets, que solo generan ruido |
| `OTEL_NODE_RESOURCE_DETECTORS` | Evita los detectores de nube (AWS, GCP, Azure), que en local fallan y llenan la consola de avisos |

## 3. Cómo generar tráfico

El Dashboard solo muestra datos si la aplicación recibe peticiones. Para la práctica se usa un script con una **cuenta ficticia** (`trafico.grafana@example.com`), que cumple la regla R-03 de no usar datos reales.

```bash
# Terminal 1: base de datos en marcha (Docker o local) y aplicación instrumentada
npm run start:otel

# Terminal 2: tráfico durante N minutos (10 por defecto)
TRAFICO_MINUTOS=30 npm run trafico
```

**Qué hace [`monitoring/trafico.mjs`](https://github.com/UniExtremadura/Proyecto_GC05/blob/feature/Practica-5-Monitorizacion-Grafana/monitoring/trafico.mjs):**
- Registra la cuenta ficticia, o inicia sesión si ya existe.
- Lanza entre 2 y 3 peticiones por segundo, elegidas al azar con distinto peso, como haría un usuario real: hallazgos, avisos, opciones de los formularios, perfil, «mis solicitudes», «mis hallazgos», «mis avisos» y la portada.
- **Provoca errores a propósito** para que los paneles de errores tengan datos:
  - 401 al pedir el perfil sin sesión.
  - 404 al pedir hallazgos y solicitudes con identificadores aleatorios.
  - Una vez por minuto, un inicio de sesión con contraseña incorrecta (401, y 429 cuando se alcanza el límite de intentos) y un aviso sin descripción (400).
- Cada 30 s escribe en la consola cuántas respuestas ha recibido de cada código.

**Por eso la tasa de errores ronda el 15–18 % y el panel sale en rojo.** No es un fallo de la aplicación, sino errores provocados por el script.

> **Retención:** Grafana Cloud gratuito guarda los datos **14 días**. Antes de la corrección hay que volver a generar tráfico; si no, el Dashboard público aparecerá vacío.

## 4. Paneles del Dashboard

Todos filtran por `job="lostfound-gc05-backend"`. Grafana Cloud forma el `job` a partir de `service.name`.

| # | Panel | Tipo | Consulta | Qué responde |
|---|---|---|---|---|
| 1 | Peticiones por segundo por endpoint | Time series | `sum by (http_route) (rate(http_server_request_duration_seconds_count{job="lostfound-gc05-backend"}[$__rate_interval]))` | Carga de cada endpoint en el tiempo |
| 2 | Latencia p95 | Gauge (verde < 200 ms, amarillo < 500 ms, rojo ≥ 500 ms) | `histogram_quantile(0.95, sum by (le) (rate(http_server_request_duration_seconds_bucket{job="lostfound-gc05-backend"}[$__rate_interval])))` | Tiempo por debajo del cual se responde el 95 % de las peticiones |
| 3 | Tasa de errores (4xx + 5xx) | Stat (rojo ≥ 5 %) | `100 * sum(rate(…_count{…,http_response_status_code=~"4..\|5.."}[5m])) / sum(rate(…_count{…}[5m]))` | Porcentaje de respuestas con error en los últimos 5 min |
| 4 | Peticiones por código de estado | Pie chart | `sum by (http_response_status_code) (increase(http_server_request_duration_seconds_count{job="lostfound-gc05-backend"}[$__range]))` | Reparto 200 / 404 / 401 / 400 / 429… en el rango elegido |
| 5 | Total de peticiones por endpoint | Bar gauge | `sort_desc(sum by (http_route) (increase(http_server_request_duration_seconds_count{job="lostfound-gc05-backend"}[$__range])))` | Ranking de los endpoints más usados |
| 6 | Retardo del event loop de Node.js (p90) | Time series | `avg(nodejs_eventloop_delay_p90_seconds{job="lostfound-gc05-backend"})` | Si el proceso de Node se está saturando |
| 7 | Logs del componente | Logs (Loki) | `{service_name="lostfound-gc05-backend"}` | Una línea por petición, con nivel, ruta, estado y duración |

Además hay un panel de texto con la descripción del servicio.

**Valores observados con el tráfico de la captura:**
- Unas 2,6 peticiones por segundo en total.
- Latencia p95 de unos 30 ms.
- Retardo del event loop estable, entre 16 y 17,5 ms.
- Los endpoints más usados son `/api/hallazgos`, `/api/avisos` y `/api/profile/me`, como corresponde a los pesos del script.
- La bajada hacia las 14:24 es el minuto que pasó entre dos tandas de tráfico.

## 5. Publicación y gestión de usuarios

- **Dashboard público:** *Share → Share externally → Anyone with the link*, con el selector de rango de tiempo activado. Se ha comprobado en una ventana de incógnito que todos los paneles cargan sin iniciar sesión. El enlace público es de **solo lectura**: no da acceso al stack ni a las fuentes de datos.
- **Usuarios del stack:** el propietario (Raúl Rosado) invita al resto del grupo desde *Administration → Users and access → Users → Invite*.
  - Rol **Viewer** a quien solo tenga que consultar.
  - Rol **Editor** a quien tenga que modificar paneles.
  - El rol **Admin** queda solo para el propietario.
- **Token de acceso:** es personal y está limitado a escribir telemetría (métricas, logs y trazas). Cada miembro que quiera enviar datos desde su equipo genera el suyo y lo pone en su propio `.env`.

## 6. Problemas encontrados

| Problema | Causa | Solución |
|---|---|---|
| Grafana rechazaba los datos (401) | En la cabecera faltaba el `%20` entre `Basic` y el token | `OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic%20<TOKEN>` |
| `--require @opentelemetry/…/register` no funcionaba | El proyecto es ESM (`"type": "module"`) | Cargar la instrumentación con `--import` |
| Avisos de detectores de nube en la consola | Al arrancar, el SDK intenta detectar AWS, GCP y Azure | `OTEL_NODE_RESOURCE_DETECTORS=env,host,os,process` |
| Dos variables del `.env` quedaron en la misma línea | El archivo no terminaba en salto de línea al añadir otra variable | Separarlas en líneas distintas |
| Los paneles por endpoint salían con una sola serie «Value» | Con ESM, `register` no instrumenta los módulos cargados con `import`. Express no quedaba instrumentado y las métricas llegaban sin `http_route` | `monitoring/otel.mjs` registra antes el hook `@opentelemetry/instrumentation/hook.mjs` |
| El panel de Logs salía vacío («No data») | La aplicación no genera logs propios que se envíen a Grafana | `monitoring/otel.mjs` emite un log por petición |
| La tasa de errores sale en rojo | Errores provocados a propósito por el script de tráfico | Se deja así y se documenta (apartado 3) |

## 7. Reparto de tareas

| Tarea | Responsable |
|---|---|
| Cuenta y stack de Grafana Cloud, token y configuración del `.env` | Raúl Rosado |
| Instrumentación (`start:otel`, `monitoring/otel.mjs`) y script de tráfico | Raúl Rosado con Claude AI |
| Diseño del Dashboard, consultas y exportación del JSON | Todo el grupo durante la práctica |
| Publicación del Dashboard, capturas y página de la wiki | Raúl Rosado |
| Invitación del grupo al stack | Raúl Rosado |
| Regenerar tráfico antes de la corrección | Cualquier miembro, con `npm run start:otel` y `npm run trafico` |
