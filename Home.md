# Smart Pool Security

Prototipo académico que explora cómo apoyar la supervisión de piscinas con cámaras, análisis de riesgo y alertas. El repositorio contiene un backend Spring Boot y una interfaz web de demostración que el backend sirve.

## Estado actual

- El backend está desplegado en Render: [abrir Smart Pool](https://smart-pool-security.onrender.com).
- El chequeo de salud responde en [/health](https://smart-pool-security.onrender.com/health).
- El sitio requiere inicio de sesión; las credenciales se configuran como secretos en Render.
- El análisis de cámaras es simulado: no hay conexión a cámaras ni proveedor de IA real.
- El diseño adjunto contempla una app JavaFX, pero ese código no está en la rama actual del repositorio.
- El ERD y `modelo_piscina.sql` representan un modelo de referencia más amplio que las entidades JPA de la demo.

## Documentación

- [Arquitectura y estado](Arquitectura)
- [Modelo de datos](Modelo-de-datos)
- [API REST](API-REST)
- [Desarrollo local](Desarrollo-local)
- [Despliegue en Render](Despliegue-en-Render)
- [Alcance y requisitos](Alcance-y-requisitos)

## Advertencia

Esta aplicación es una demo y no debe usarse como sistema autónomo de prevención de ahogamientos ni reemplazar vigilancia humana o protocolos de emergencia.