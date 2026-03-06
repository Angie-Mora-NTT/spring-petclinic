# Build y Despliegue

Todos los comandos y configuraciones documentados aquí corresponden a archivos reales encontrados en el repositorio.

---

## 1. Requisitos Previos

| Requisito | Versión | Fuente |
|-----------|---------|--------|
| Java | 17+ | `pom.xml` (`<java.version>17</java.version>`) |
| Maven | 3.9+ | Incluido como wrapper (`./mvnw`) |
| Gradle | (alternativo) | Incluido como wrapper (`./gradlew`) |
| Docker | (opcional) | `docker-compose.yml` |

---

## 2. Build

### Con Maven (principal)

```bash
./mvnw package
```

### Con Gradle (alternativo)

```bash
./gradlew build
```

### Compilar CSS (perfil opcional)

```bash
./mvnw package -P css
```

---

## 3. Ejecución Local

### Opción 1: Ejecutar con Spring Boot Maven Plugin

```bash
./mvnw spring-boot:run
```

### Opción 2: Ejecutar el JAR compilado

```bash
./mvnw package
java -jar target/*.jar
```

La aplicación estará disponible en: **http://localhost:8080/**

### Con perfil MySQL

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments='--spring.profiles.active=mysql'
```

### Con perfil PostgreSQL

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments='--spring.profiles.active=postgres'
```

---

## 4. Tests

### Ejecutar todos los tests con Maven

```bash
./mvnw test
```

### Ejecutar todos los tests con Gradle

```bash
./gradlew test
```

### Cobertura de código (JaCoCo)

La cobertura se genera automáticamente al ejecutar los tests. El plugin JaCoCo está configurado en `pom.xml`.

---

## 5. Docker

### Archivo: `docker-compose.yml`

El archivo `docker-compose.yml` define contenedores de bases de datos para desarrollo:

```yaml
services:
  mysql:
    image: mysql:9.2
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=
      - MYSQL_ALLOW_EMPTY_PASSWORD=true
      - MYSQL_USER=petclinic
      - MYSQL_PASSWORD=petclinic
      - MYSQL_DATABASE=petclinic

  postgres:
    image: postgres:17.5
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=petclinic
      - POSTGRES_PASSWORD=petclinic
      - POSTGRES_DB=petclinic
```

### Iniciar bases de datos con Docker Compose

```bash
# Iniciar MySQL
docker compose up mysql

# Iniciar PostgreSQL
docker compose up postgres

# Iniciar ambas
docker compose up
```

### Ejecutar la aplicación con MySQL (Docker)

```bash
docker compose up mysql
./mvnw spring-boot:run -Dspring-boot.run.arguments='--spring.profiles.active=mysql'
```

### Ejecutar la aplicación con PostgreSQL (Docker)

```bash
docker compose up postgres
./mvnw spring-boot:run -Dspring-boot.run.arguments='--spring.profiles.active=postgres'
```

> **Nota:** No se encontró un `Dockerfile` para la aplicación PetClinic en sí (solo para el DevContainer en `.devcontainer/Dockerfile`). El `docker-compose.yml` solo define servicios de base de datos.

---

## 6. Kubernetes

### Archivos encontrados en `k8s/`

| Archivo | Contenido |
|---------|-----------|
| `k8s/db.yml` | Secret, Service y Deployment de PostgreSQL 17.5 |
| `k8s/petclinic.yml` | Deployment y Service (NodePort) de PetClinic |

### Despliegue en Kubernetes

```bash
# Aplicar base de datos PostgreSQL
kubectl apply -f k8s/db.yml

# Aplicar aplicación PetClinic
kubectl apply -f k8s/petclinic.yml
```

### Configuración de Kubernetes — Base de datos (`k8s/db.yml`)

- **Imagen:** `postgres:17.5`
- **Service:** `postgres` en puerto `5432`
- **Secret:** Credenciales de PostgreSQL (usuario: `petclinic`, contraseña: `petclinic`, base de datos: `petclinic`)
- **Health checks:**
  - Liveness: `pg_isready`
  - Readiness: `pg_isready`
  - Startup: `pg_isready` (con `failureThreshold: 30`)

### Configuración de Kubernetes — Aplicación (`k8s/petclinic.yml`)

- **Imagen:** `dsyer/petclinic`
- **Réplicas:** 1
- **Service:** NodePort en puerto `80` → contenedor `8080`
- **Perfil activo:** `postgres`
- **Service Binding:** Monta secretos de PostgreSQL en `/bindings/secret`
- **Health checks:**
  - Liveness: `httpGet /livez`
  - Readiness: `httpGet /readyz`

### Variables de entorno (Kubernetes)

| Variable | Valor | Recurso |
|----------|-------|---------|
| `SPRING_PROFILES_ACTIVE` | `postgres` | `k8s/petclinic.yml` |
| `SERVICE_BINDING_ROOT` | `/bindings` | `k8s/petclinic.yml` |

---

## 7. Consola H2

Cuando se ejecuta con el perfil por defecto (H2), la consola de base de datos está disponible en:

**http://localhost:8080/h2-console**

---

## 8. Actuator Endpoints

Spring Boot Actuator está habilitado con todos los endpoints expuestos:

```properties
management.endpoints.web.exposure.include=*
```

Accesible en: **http://localhost:8080/actuator**

---

*Documentación generada a partir del código fuente del repositorio. Ver también: [README](README.md) | [Arquitectura](arquitectura.md) | [API](api.md)*
