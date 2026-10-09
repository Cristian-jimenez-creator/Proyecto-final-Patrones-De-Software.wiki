# Arquitectura y estado

## Implementación actual

```mermaid
flowchart TB
  Browser[Interfaz web HTML CSS JavaScript]
  Security[Spring Security: sesión y CSRF]
  Controllers[Controladores REST]
  Services[Servicios de negocio]
  Analyzer[Interfaz AiAnalyzer]
  Simulator[SimulatedAiAnalyzer]
  Repositories[Repositorios Spring Data JPA]
  Database[(PostgreSQL en Render / H2 local)]
  Stream[AlertStreamService SSE]

  Browser --> Security
  Security --> Controllers
  Controllers --> Services
  Controllers --> Repositories
  Services --> Repositories
  Services --> Analyzer
  Analyzer -. implementación actual .-> Simulator
  Repositories --> Database
  Services --> Stream
  Stream -->|alertas críticas| Browser
```

El código está separado en controladores HTTP, servicios, repositorios y entidades. `AiAnalyzer` permite sustituir el analizador y `SimulatedAiAnalyzer` genera resultados ficticios. Las alertas críticas se envían a clientes conectados mediante SSE.

## Diseño previsto

El archivo `Mermaid.vpp` muestra cuatro capas: un cliente JavaFX, una API Spring Boot, PostgreSQL y un servicio de inteligencia artificial. También propone comunicación HTTPS/JSON y secretos de proveedores en variables de entorno. Es la arquitectura objetivo; no todo está integrado en la demo publicada.

## Diferencias entre el diseño y el código

| Diseño/documentación | Implementación actual |
| --- | --- |
| Cliente JavaFX | No está incluido en la rama actual. El cliente disponible es la página web incluida en Spring Boot. |
| Java 21 en el diagrama | Backend construido con Java 17, según Maven y Dockerfile. |
| Servicio de IA | Analizador determinista simulado; no consume un modelo externo. |
| Cámaras | No hay streaming ni conexión a cámaras reales. |
| Autenticación | En Render se usa inicio de sesión por formulario, sesión HTTP y CSRF. La cuenta del sitio está en variables de entorno. |
| Roles | Los roles de los usuarios mostrados en el panel son datos de demostración; no se aplica autorización distinta por rol. |
| ERD completo | El SQL es modelo de referencia; el esquema JPA actual tiene menos entidades. |

## Patrones y mecanismos visibles

- **Capas:** controladores, servicios y repositorios separan responsabilidades.
- **Repository:** Spring Data JPA abstrae las operaciones de persistencia.
- **Strategy:** `AiAnalyzer` admite distintas implementaciones; hoy se usa la simulada.
- **Eventos y suscriptores:** las alertas críticas se difunden a clientes SSE conectados.

## Flujo de una alerta simulada

```mermaid
sequenceDiagram
  participant U as Usuario
  participant C as AlertController
  participant S as AlertService
  participant DB as PostgreSQL o H2
  participant E as AlertStreamService
  U->>C: POST /api/alerts/simulate-critical
  C->>S: Crear alerta crítica de prueba
  S->>DB: Guardar alerta
  S-->>E: Publicar evento crítico
  E-->>U: Evento SSE critical-alert
  C-->>U: Devolver alerta creada
```

La alerta simulada no usa vídeo ni confirma una emergencia real.