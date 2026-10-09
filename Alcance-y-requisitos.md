# Alcance y requisitos

## Propósito

El documento de requisitos plantea un sistema de apoyo para vigilar piscinas, detectar situaciones de posible ahogamiento, generar alertas y ayudar al personal responsable a responder. La tecnología debe apoyar la supervisión humana y los protocolos de emergencia, no sustituirlos.

## Organización de requisitos recibidos

El documento de especificación enumera RF01–RF64 y RNF01–RNF45. En términos generales, los requisitos funcionales cubren:

- RF01–RF05: usuarios y acceso.
- RF06–RF10: piscinas.
- RF11–RF16: cámaras y zonas.
- RF17–RF24: análisis de IA y detecciones.
- RF25–RF32: alertas.
- RF33–RF39: incidentes y seguimiento.
- RF40–RF45: panel de control.
- RF46–RF53: API e integraciones.
- RF54–RF60: almacenamiento de datos.
- RF61–RF64: informes.

Los requisitos no funcionales RNF01–RNF45 describen expectativas de rendimiento, seguridad y privacidad, disponibilidad, escalabilidad, facilidad de mantenimiento y uso, calidad del análisis y servicios en la nube.

## Lo que implementa la rama actual

El código presente en este repositorio ofrece un prototipo con:

- Listado de piscinas y cámaras, y actualización del estado de una cámara.
- Análisis de cámara simulado, sin recibir video real ni ejecutar un modelo de IA.
- Consulta y filtrado de alertas, cambios de estado, observaciones y generación de una alerta crítica simulada.
- Notificación de alertas a la interfaz mediante SSE.
- Estadísticas básicas y una pantalla para administrar usuarios de la aplicación.
- Interfaz web servida desde Spring Boot, autenticación web opcional y persistencia local H2 o PostgreSQL configurado para Render.

## Diferencias respecto al alcance propuesto

No se debe asumir que los requisitos enumerados ya están implementados. En la rama actual no está el cliente JavaFX del diagrama, ni integración con cámaras reales, IA de detección real, notificaciones externas/escalamiento, gestión completa de incidentes y evidencias, historial/auditoría completo, informes, migraciones de base de datos o pruebas de retención. La lista de usuarios de la aplicación no equivale por sí sola a autorización de roles.

Consulta [Modelo de datos](Modelo-de-datos), [Arquitectura](Arquitectura) y [API REST](API-REST) para ver el estado técnico detallado.

## Seguridad y uso

Este repositorio es un prototipo académico y no debe usarse para vigilancia o respuesta de emergencia en producción sin ingeniería, validación y supervisión adecuadas. Mantén personas responsables observando la piscina y aplica siempre los protocolos locales de emergencia.

[Volver a la Wiki](Home) · [Desarrollo local](Desarrollo-local) · [Despliegue en Render](Despliegue-en-Render)