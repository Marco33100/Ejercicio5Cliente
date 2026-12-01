# Ejercicio5Cliente

Cliente web del gestor de proyectos con Java 21, Spring Boot 3.2.5 y Thymeleaf. Consume la API en `http://localhost:8081` por defecto; `GESTOR_API_URL` permite configurar la URL de la API en otros entornos.

## Requisitos

- JDK 21 y `JAVA_HOME` configurado con ese JDK.
- Maven Wrapper incluido, configurado con Maven 3.9.11.
- Conexión a Internet en el primer uso para resolver dependencias.


## Compilar y ejecutar en Windows

Desde la raíz del repositorio, en PowerShell:

```powershell
java -version
.\mvnw.cmd --version
.\mvnw.cmd clean verify
java -jar target/Ejercicio5Cliente-0.0.1-SNAPSHOT.jar --server.port=8082
```

Abre [http://localhost:8082](http://localhost:8082). La API y MySQL deben estar iniciados para usar las operaciones del gestor. Se utiliza 8082 para dejar 8080 a Jenkins.

En Linux o macOS utiliza `./mvnw` y configura las mismas variables de entorno si corresponde.

## Desplegar en AWS EC2

El cliente corre en una VM EC2 (Ubuntu 24.04, `us-east-2`) junto con la API, MySQL y el monitoreo. El despliegue está automatizado en el repositorio [Ejercicio5Infra](https://github.com/Marco33100/Ejercicio5Infra): Terraform crea la VM y Ansible instala Docker y levanta todo con Docker Compose.

- Docker Compose construye la imagen **en la VM, directamente desde la rama `main` de este repositorio**, con el [Dockerfile](Dockerfile) incluido (no hay registro de imágenes).
- `GESTOR_API_URL` apunta a `http://api:8081`, la API dentro de la red interna de Compose.
- El puerto 8080 del contenedor se publica como el **puerto 80** de la VM: es el único servicio de la aplicación expuesto a Internet.
- `MANAGEMENT_SERVER_PORT=9091` publica las métricas de Actuator solo en la red interna, para Prometheus.

Para desplegar una nueva versión: haz merge a `main` y ejecuta `.\iac.ps1 deploy` en Ejercicio5Infra. El CI (GitHub Actions) no despliega a AWS; solo hace la integración continua de este repositorio.

## Pruebas y cobertura

Jenkins **CompilarClienteJava21 #11**, ejecutado el **21 de noviembre de 2026** sobre el commit `5857d67`: **SUCCESS**. 37 pruebas aprobadas; 99/99 métodos, 267/267 líneas y 2/2 ramas cubiertos al 100 %. No hubo fallos, errores ni omisiones. Semgrep reportó 0 hallazgos, con un aviso de análisis parcial en `mvnw`. Consulta los [reportes de esta ejecución](evidencias/2026-11-29/ORIGEN.txt). Estas evidencias corresponden a esa revisión y no implican que se haya ejecutado una compilación nueva al editar este README.

Las pruebas comprueban rutas, vistas, formularios, contratos JSON, peticiones a la API y arranque real de Spring. Las llamadas HTTP se verifican con MockRestServiceServer y RestTemplate.

`clean verify` ejecuta Surefire y genera `target/site/jacoco/index.html` y `target/site/jacoco/jacoco.xml`. Coverage de Jenkins publica el XML. No se añadieron exclusiones manuales de clases o métodos. La cobertura mide ejecución del código Java; no acredita la calidad completa de las aserciones ni la cobertura visual de HTML o JavaScript.

Consulta el [detalle de cobertura](docs/cobertura-100.md).

## Integración continua en GitHub Actions

El flujo [.github/workflows/ci.yml](.github/workflows/ci.yml) se ejecuta en la nube de GitHub en cada push a `main`, en cada Pull Request y a demanda (*Run workflow*). Con Java 21 (Temurin), compila y prueba con `mvn clean verify` (Surefire y JaCoCo), analiza con **SonarQube Cloud** (organización `marco33100`, proyecto `Marco33100_Ejercicio5Cliente`, token en el secreto `SONAR_TOKEN`) y escanea con Semgrep 1.181.0. Publica como artefactos los resultados de pruebas, la cobertura y `reportes/semgrep.json`. Las acciones están fijadas a un commit SHA.

Resultado del 1 de diciembre de 2026: flujo en **success**, 37 pruebas, SonarQube Cloud con Quality Gate **Passed**, 0 issues abiertos, 100 % de cobertura y 0.0 % de duplicación. El CI no despliega a AWS.

## Jenkins (histórico, unidades I y II)

Jenkins se usó como CI local antes de pasar a GitHub Actions y se conserva como evidencia histórica. Configura las herramientas `JDK21` con ruta `/opt/java/openjdk` y `Maven3` con versión 3.9.11. Crea el trabajo **CompilarClienteJava21**, selecciona **Pipeline script** y pega el [Jenkinsfile](Jenkinsfile) completo. Activa **Use Groovy Sandbox**. El pipeline descarga `main`, muestra el POM y las versiones y ejecuta `clean verify` con `steps { dir('.') { sh ... } }`.

El trabajo publica JUnit y Coverage, ejecuta SonarQube con la clave `Ejercicio5Cliente` y escanea con [Semgrep](docs/semgrep.md), cuyo reporte archiva en `reportes/semgrep.json`. Requiere JUnit, Coverage, SonarQube Scanner for Jenkins y Semgrep 1.181.0 instalado en el agente. Configura la instalación `SonarServer` y su token en Jenkins Credentials.

Un cambio del Jenkinsfile en GitHub no reemplaza automáticamente el texto de un trabajo configurado con Pipeline script. Para incorporar cambios del script, cópialo de nuevo a Jenkins.

## Herramientas Maven

El POM utiliza Java 21 y declara explícitamente Sonar Maven Plugin **5.5.0.6356**, JaCoCo **0.8.15** y Maven Surefire **3.5.4**. El análisis Sonar se ejecuta en una etapa independiente después de generar cobertura; declarar el plugin no envía un análisis por sí solo.

## Historial de la actualización

- [POM actual](pom.xml)
- [POM original](docs/pom-original.xml)
- [Cambios de Java 21 y plugins](docs/actualizacion-java21.md)
- [Repositorio de la API](https://github.com/Marco33100/Ejercicio5MyAPIGestor)


## Evidencias de pruebas y análisis

### Ejecución #11 (21 de noviembre de 2026)

| Evidencia | Archivo |
| --- | --- |
| Pruebas: 37 aprobadas | [Resumen por suite](evidencias/2026-11-29/pruebas.json) y [JUnit XML](evidencias/2026-11-29/junit-build11.xml) |
| Cobertura JaCoCo | [XML](evidencias/2026-11-29/jacoco/jacoco.xml) y [HTML](evidencias/2026-11-29/jacoco/index.html) |
| Semgrep | [Reporte JSON](evidencias/2026-11-29/semgrep-build11.json) |
| Consola de Jenkins | [Salida de la ejecución](evidencias/2026-11-29/consola-build11.txt) |
| Procedencia | [ORIGEN.txt](evidencias/2026-11-29/ORIGEN.txt) |

Lo que sigue es el **historial de la ejecución #7**, anterior a la actual.

La captura compartida el **6 de noviembre de 2026** muestra el resultado conservado de **CompilarClienteJava21 #7**: **100 %**, con 97/97 métodos y 259/259 líneas. Los archivos adjuntos corresponden a la ejecución del **28 de octubre**, no a una compilación nueva.

![Cobertura JaCoCo publicada en Jenkins para Ejercicio5Cliente](.github/assets/jenkins-coverage.png)

### Reportes consultables desde GitHub

| Evidencia | Archivo o enlace |
| --- | --- |
| JaCoCo completo HTML | [Índice](evidencias/2026-10-28/jacoco/index.html) |
| JaCoCo XML | [Contadores y detalle](evidencias/2026-10-28/jacoco/jacoco.xml) |
| Pruebas JUnit | [Resumen de suites](evidencias/2026-10-28/pruebas.json) |
| Resultados Jenkins | [Resultado y extractos de consola](evidencias/2026-10-28/jenkins.json) |
| Origen e integridad | [Procedencia](evidencias/2026-10-28/ORIGEN.txt) y [SHA256](evidencias/2026-10-28/SHA256SUMS.txt) |

GitHub muestra el código de los archivos HTML. Para navegar el informe JaCoCo, descarga el repositorio completo y abre `evidencias/2026-10-28/jacoco/index.html`; conserva sus carpetas de estilos y páginas. El XML y los JSON se pueden consultar directamente en GitHub.

### Captura del análisis final de SonarQube

Evidencia compartida el **28 de octubre de 2026**: ambos proyectos aparecen con **Quality Gate aprobado**, **100 % de cobertura**, **0 incidencias de seguridad, fiabilidad y mantenibilidad** y **0 % de duplicación**. Esta imagen está guardada en GitHub y puede consultarse desde cualquier equipo, sin acceder a los servicios locales.

![Análisis final de SonarQube del cliente y la API](.github/assets/sonarqube-final.png)

### Resultados de Jenkins

Capturas compartidas el **6 de noviembre de 2026** de la ejecución **#7 del 28 de octubre de 2026**. Las imágenes se muestran directamente en GitHub; no hace falta abrir Jenkins en localhost.

**Ejecución aprobada.** El estado muestra el commit analizado, cobertura de líneas del **100 %** y resultado de pruebas sin fallos.

![Ejecución Jenkins aprobada del frontend](.github/assets/jenkins-ejecucion.png)

**Pruebas automatizadas.** Jenkins registra **34 pruebas aprobadas**, **0 fallidas** y **0 omitidas**.

![Resultado de las 34 pruebas aprobadas en Jenkins](.github/assets/jenkins-tests.png)

Los [resultados y extractos de consola](evidencias/2026-10-28/jenkins.json) y el [resumen de suites JUnit](evidencias/2026-10-28/pruebas.json) complementan las capturas. La cobertura JaCoCo y el análisis final de SonarQube se muestran arriba.

### Código y commits

- [Cobertura y pruebas del cliente](https://github.com/Marco33100/Ejercicio5Cliente/commit/54be752).
- [Análisis SonarQube del cliente](https://github.com/Marco33100/Ejercicio5Cliente/commit/dec2ca6).
- [Selección explícita del constructor](https://github.com/Marco33100/Ejercicio5Cliente/commit/829431f).
- [Historial completo](https://github.com/Marco33100/Ejercicio5Cliente/commits/main/).
