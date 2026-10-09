# Despliegue en Render

## Servicio publicado

- Aplicación: [https://smart-pool-security.onrender.com](https://smart-pool-security.onrender.com)
- Comprobación de salud: [https://smart-pool-security.onrender.com/health](https://smart-pool-security.onrender.com/health)

El endpoint de salud debe devolver JSON con estado `ok`. La página raíz muestra el inicio de sesión del backend; no es un sitio web separado ni una app JavaFX.

## Configuración del servicio

El repositorio contiene un Dockerfile en la raíz que construye el backend ubicado en `smart-pool-security (2)/backend`. El contenedor usa Java 17 y escucha en el puerto indicado por Render mediante `PORT`.

La configuración de PostgreSQL se entrega como variables de entorno, sin poner secretos en el repositorio:

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`

Para exigir inicio de sesión se habilita `SMARTPOOL_AUTH_ENABLED=true` y se configuran `SMARTPOOL_AUTH_USERNAME` y `SMARTPOOL_AUTH_PASSWORD`. Usa una contraseña larga y única, y guárdala solo en el panel de Render. La app usa sesión web y protección CSRF para formularios y rutas protegidas.

## Actualizar el despliegue

Cuando Render está conectado al repositorio, los cambios publicados en la rama configurada pueden iniciar un nuevo despliegue automático. Revisa los eventos y registros de **Deploys** si el servicio no queda en estado **Live**. Después comprueba `/health` y la pantalla de inicio de sesión.

## Límites del plan gratuito

Los servicios gratuitos pueden suspenderse después de un periodo sin tráfico y tardar en responder mientras despiertan. La base de datos gratuita tiene límites y vencimiento propios; consulta [la documentación actual de Render](https://render.com/docs/free). No uses el plan gratuito como almacenamiento permanente ni para un sistema de seguridad de producción.

[Volver a la Wiki](Home) · [Desarrollo local](Desarrollo-local) · [API REST](API-REST)