# API REST

La API usa el mismo origen que el backend. En Render, las rutas requieren una sesión iniciada y los cambios usan protección CSRF. La autenticación del sitio está separada de los registros de usuario mostrados en el panel.

Base desplegada: [https://smart-pool-security.onrender.com](https://smart-pool-security.onrender.com).

## Salud y sesión

| Método | Ruta | Uso |
| --- | --- | --- |
| GET | `/health` | Comprueba que el servicio responde; no requiere inicio de sesión. |
| GET | `/api/csrf` | Obtiene el token CSRF para solicitudes protegidas. |

## Piscinas

| Método | Ruta | Uso |
| --- | --- | --- |
| GET | `/api/pools` | Lista piscinas. |
| GET | `/api/pools/{id}` | Consulta una piscina por ID. |

La API actual no incluye operaciones de escritura para piscinas.

## Cámaras

| Método | Ruta | Uso |
| --- | --- | --- |
| GET | `/api/cameras` | Lista cámaras; filtro opcional `?pool=...`. |
| GET | `/api/cameras/{id}` | Consulta una cámara. |
| GET | `/api/cameras/{id}/analysis` | Devuelve un análisis simulado. |
| PATCH | `/api/cameras/{id}/status?value=ONLINE` | Cambia estado: `ONLINE`, `OFFLINE`, `MAINTENANCE` o `ERROR`. |

## Alertas

| Método | Ruta | Uso |
| --- | --- | --- |
| GET | `/api/alerts` | Lista alertas; filtros opcionales: `pool`, `camera`, `risk`, `status`, `date`. |
| GET | `/api/alerts/{id}` | Consulta una alerta. |
| POST | `/api/alerts/{id}/confirm` | Confirma una alerta. |
| POST | `/api/alerts/{id}/attend` | La marca como atendida. |
| POST | `/api/alerts/{id}/close` | Cierra una alerta. |
| POST | `/api/alerts/{id}/observations` | Añade una observación JSON. |
| POST | `/api/alerts/simulate-critical` | Crea una alerta crítica ficticia para probar el flujo. |
| GET | `/api/alerts/stream` | Flujo Server-Sent Events (SSE), evento `critical-alert`. |

Ejemplo del cuerpo para añadir una observación:

```json
{"text":"Revisada por el operador"}
```

Estados de alerta: `NEW`, `CONFIRMED`, `ATTENDED`, `CLOSED`. Riesgos: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.

## Estadísticas y usuarios

| Método | Ruta | Uso |
| --- | --- | --- |
| GET | `/api/statistics` | Devuelve estadísticas de la demo. |
| GET | `/api/users` | Lista registros del panel. |
| POST | `/api/users` | Crea un registro. |
| PUT | `/api/users/{id}` | Actualiza nombre, correo y rol del registro. |
| PATCH | `/api/users/{id}/active?value=true` | Activa o desactiva el registro. |
| DELETE | `/api/users/{id}` | Elimina el registro. |

## Errores y límites

Los errores conocidos devuelven JSON con estado y mensaje. Las rutas representan las operaciones implementadas hoy; no equivalen a todos los requisitos descritos en el documento del proyecto. El análisis de cámara y la creación de alertas críticas son simulados.