# Pruebas

## 1. Estructura de Tests

Los tests se encuentran en `src/test/java/org/springframework/samples/petclinic/` y siguen la estructura del código fuente principal.

### Archivos de Test Encontrados

| Archivo de Test | Clase Probada | Tipo |
|----------------|---------------|------|
| `owner/OwnerControllerTests.java` | OwnerController | Test de integración web (MockMvc) |
| `owner/PetControllerTests.java` | PetController | Test de integración web (MockMvc) |
| `owner/VisitControllerTests.java` | VisitController | Test de integración web (MockMvc) |
| `owner/PetTypeFormatterTests.java` | PetTypeFormatter | Test unitario |
| `vet/VetControllerTests.java` | VetController | Test de integración web (MockMvc) |
| `system/CrashControllerTests.java` | CrashController | Test de integración web (MockMvc) |
| `PetClinicIntegrationTests.java` | Aplicación completa | Test de integración (contexto completo) |
| `MySqlIntegrationTests.java` | Integración MySQL | Test con TestContainers |
| `PostgresIntegrationTests.java` | Integración PostgreSQL | Test con TestContainers |

> **Nota:** Los tests de integración con MySQL y PostgreSQL usan **TestContainers** para levantar contenedores de base de datos automáticamente durante la ejecución.

---

## 2. Ejecución de Tests

### Ejecutar todos los tests con Maven

```bash
./mvnw test
```

### Ejecutar todos los tests con Gradle

```bash
./gradlew test
```

### Ejecutar un test específico

```bash
./mvnw test -Dtest=OwnerControllerTests
```

### Ejecutar tests de integración con base de datos

```bash
./mvnw test -Dtest=PetClinicIntegrationTests
./mvnw test -Dtest=MySqlIntegrationTests
./mvnw test -Dtest=PostgresIntegrationTests
```

---

## 3. Tecnologías de Testing

| Tecnología | Uso | Fuente |
|------------|-----|--------|
| **JUnit 5 (Jupiter)** | Framework de testing | `pom.xml` (`spring-boot-starter-test`) |
| **Spring Boot Test** | Tests de integración Spring | `pom.xml` (`spring-boot-starter-test`) |
| **MockMvc** | Tests de controladores web | Importado en tests de controllers |
| **TestContainers** | Contenedores de BD para tests | `pom.xml` (`testcontainers`, `mysql`) |

---

## 4. Cobertura de Código

### JaCoCo

El plugin **JaCoCo** está configurado en `pom.xml` para generar reportes de cobertura automáticamente al ejecutar los tests.

```bash
# Ejecutar tests con reporte de cobertura
./mvnw test

# El reporte se genera en:
# target/site/jacoco/
```

---

## 5. Validación de Estilo de Código

### Spring Java Format

```bash
./mvnw spring-javaformat:validate
```

### Checkstyle

El plugin de Checkstyle está configurado en `pom.xml` con reglas definidas en `src/checkstyle/`.

```bash
./mvnw checkstyle:check
```

---

## 6. Datos de Prueba

La aplicación carga datos de prueba automáticamente al iniciar, definidos en archivos SQL:

| Perfil | Schema | Datos |
|--------|--------|-------|
| H2 (defecto) | `db/h2/schema.sql` | `db/h2/data.sql` |
| MySQL | `db/mysql/schema.sql` | `db/mysql/data.sql` |
| PostgreSQL | `db/postgres/schema.sql` | `db/postgres/data.sql` |

Configurado en `application.properties`:
```properties
spring.sql.init.schema-locations=classpath*:db/${database}/schema.sql
spring.sql.init.data-locations=classpath*:db/${database}/data.sql
```

---

*Documentación generada a partir del código fuente del repositorio. Ver también: [README](README.md) | [Arquitectura](arquitectura.md) | [API](api.md)*
