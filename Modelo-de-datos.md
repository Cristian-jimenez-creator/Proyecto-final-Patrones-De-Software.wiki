# Modelo de datos

## Entidades que persiste la demo

| Entidad JPA | Propósito |
| --- | --- |
| `Pool` | Piscina, ubicación, conteos y estados resumidos. |
| `Camera` | Cámara de demostración, piscina asociada, ubicación y estado. |
| `SecurityAlert` | Alerta, nivel de riesgo, estado y observaciones. |
| `AppUser` | Registro de usuario mostrado en el panel. Sus roles son datos de la demo. |

`AiSnapshot` es el resultado calculado por el analizador; no es una entidad persistida. `DataSeeder` inserta datos ficticios cuando la base está vacía.

## ERD de referencia

El archivo [`modelo_piscina.sql`](https://github.com/Cristian-jimenez-creator/Proyecto-final-Patrones-De-Software/blob/main/modelo_piscina.sql) define el modelo relacional del diseño. La siguiente vista resume sus relaciones:

```mermaid
erDiagram
  PISCINA ||--o{ ZONA : contiene
  PISCINA ||--o{ CAMARA : tiene
  ZONA ||--o{ CAMARA : monitorea
  CAMARA ||--o{ DETECCION_IA : produce
  DETECCION_IA ||--o{ ALERTA : genera
  DETECCION_IA ||--o{ EVIDENCIA : adjunta
  DETECCION_IA ||--o{ INCIDENTE : registra
  ROL ||--o{ USUARIO : asigna
  USUARIO ||--o{ REGISTRO_ACTIVIDAD : realiza
  ALERTA ||--o{ NOTIFICACION : origina
  USUARIO ||--o{ NOTIFICACION : recibe
  ALERTA ||--o{ HISTORIAL_ALERTA : conserva
  USUARIO ||--o{ HISTORIAL_ALERTA : actua
  INCIDENTE ||--o{ OBSERVACION_INCIDENTE : documenta
  USUARIO ||--o{ OBSERVACION_INCIDENTE : escribe
```

El diseño contiene 13 tablas: `PISCINA`, `ZONA`, `CAMARA`, `DETECCION_IA`, `ROL`, `USUARIO`, `ALERTA`, `EVIDENCIA`, `INCIDENTE`, `REGISTRO_ACTIVIDAD`, `NOTIFICACION`, `HISTORIAL_ALERTA` y `OBSERVACION_INCIDENTE`.

## No confundir el ERD con la base activa

El SQL es el modelo de referencia preparado a partir del diagrama Entidad-Relación. El backend desplegado usa actualmente un conjunto menor de entidades JPA y Hibernate actualiza ese esquema. El SQL **no es una migración automática** ni debe ejecutarse sobre la base activa sin preparar y revisar una migración compatible.