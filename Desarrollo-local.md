# Desarrollo local

## Requisitos

- JDK 17.
- Maven instalado y disponible en el PATH.
- Git para clonar el repositorio.

## Iniciar el backend

Desde la raíz del repositorio, abre PowerShell:

```powershell
cd "smart-pool-security (2)\backend"
mvn spring-boot:run
```

La aplicación queda disponible en [http://localhost:8080](http://localhost:8080). Comprueba el estado en [http://localhost:8080/health](http://localhost:8080/health).

## Configuración local actual

La configuración local usa H2 en memoria. Los registros locales de prueba se pierden al detener la aplicación. Cuando la tabla de piscinas está vacía, el inicializador carga datos de demostración. El análisis de cámara es simulado.

La autenticación se puede habilitar mediante `SMARTPOOL_AUTH_ENABLED=true`; consulta la página [Despliegue en Render](Despliegue-en-Render) para las variables relacionadas. No guardes contraseñas reales en el código ni en Git.

## Generar el JAR

```powershell
cd "smart-pool-security (2)\backend"
mvn -B -DskipTests package
java -jar target\smart-pool-backend-1.0.jar
```

## Cliente JavaFX

El diagrama de arquitectura contempla un cliente JavaFX, pero el código fuente de ese cliente no está en esta rama del repositorio. El programa que sí está presente es una interfaz web servida por Spring Boot. Si se incorpora el cliente JavaFX, debe configurarse para usar la URL de este backend sin incluir credenciales en el cliente.

[Volver a la Wiki](Home) · [Arquitectura](Arquitectura) · [API REST](API-REST)