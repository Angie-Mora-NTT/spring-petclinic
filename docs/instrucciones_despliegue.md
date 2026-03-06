# Instrucciones de Compilación, Ejecución y Despliegue

## Prerrequisitos

- Java 17 o superior
- Maven 3.6+ o Gradle 7+ (opcional, ya que incluye wrappers)

## Compilación

### Con Maven (recomendado)

```bash
# Compilar el proyecto
./mvnw clean compile

# Empaquetar en JAR
./mvnw clean package

# Ejecutar tests
./mvnw test
```

### Con Gradle

```bash
# Compilar el proyecto
./gradlew build

# Empaquetar en JAR
./gradlew bootJar

# Ejecutar tests
./gradlew test
```

## Ejecución

### Desarrollo Local

```bash
# Con Maven
./mvnw spring-boot:run

# Con Gradle
./gradlew bootRun
```

La aplicación estará disponible en `http://localhost:8080`

### Perfiles de Base de Datos

Por defecto usa H2 (en memoria). Para cambiar:

```bash
# MySQL
./mvnw spring-boot:run -Dspring-boot.run.profiles=mysql

# PostgreSQL
./mvnw spring-boot:run -Dspring-boot.run.profiles=postgres
```

## Despliegue con Docker

### Docker Compose

El proyecto incluye `docker-compose.yml` para ejecutar con bases de datos externas:

```bash
# Iniciar servicios de base de datos
docker-compose up -d mysql  # o postgres

# Construir imagen de la aplicación
docker build -t spring-petclinic .

# Ejecutar contenedor
docker run -p 8080:8080 --network=dockercompose_default \
  -e SPRING_PROFILES_ACTIVE=mysql \
  spring-petclinic
```

### Dockerfile

Para crear la imagen Docker:

```dockerfile
FROM eclipse-temurin:17-jdk-alpine
VOLUME /tmp
COPY target/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

```bash
docker build -t spring-petclinic .
docker run -p 8080:8080 spring-petclinic
```

## Despliegue con Kubernetes

Los archivos de Kubernetes están en el directorio `k8s/`:

- `db.yml`: Configuración de base de datos
- `petclinic.yml`: Deployment y Service de la aplicación

```bash
# Aplicar configuraciones
kubectl apply -f k8s/db.yml
kubectl apply -f k8s/petclinic.yml

# Verificar deployment
kubectl get pods
kubectl get services
```

La aplicación estará expuesta en el puerto 80 del cluster (NodePort).

## Variables de Entorno

| Variable | Descripción | Valor por defecto |
|----------|-------------|-------------------|
| `SPRING_PROFILES_ACTIVE` | Perfil activo | (ninguno) |
| `SPRING_DATASOURCE_URL` | URL de base de datos | jdbc:h2:mem:petclinic |
| `SPRING_DATASOURCE_USERNAME` | Usuario BD | sa |
| `SPRING_DATASOURCE_PASSWORD` | Contraseña BD | (vacía) |

## Health Checks

La aplicación incluye Spring Boot Actuator con endpoints de health:

- `/actuator/health`: Estado general
- `/actuator/health/liveness`: Liveness probe
- `/actuator/health/readiness`: Readiness probe</content>
<parameter name="filePath">c:\Users\amorlanc\Documents\spring-petclinic\docs\instrucciones_despliegue.md