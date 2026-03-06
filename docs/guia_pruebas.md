# Guía de Pruebas

## Estructura de Tests

Los tests están organizados en `src/test/java/org/springframework/samples/petclinic/`

### Tests Unitarios

- **ClinicServiceTests**: Tests para la lógica de negocio de la clínica
- **OwnerControllerTests**: Tests para el controlador de propietarios
- **PetControllerTests**: Tests para el controlador de mascotas
- **VisitControllerTests**: Tests para el controlador de visitas
- **PetClinicIntegrationTests**: Tests de integración end-to-end

### Tests de Modelo

- **ValidatorTests**: Tests de validación de beans
- **PetValidatorTests**: Tests específicos para validación de mascotas
- **PetTypeFormatterTests**: Tests para formateo de tipos de mascota

### Tests de Repositorio

- **MySqlIntegrationTests**: Tests de integración con MySQL
- **PostgresIntegrationTests**: Tests de integración con PostgreSQL

## Ejecución de Tests

### Con Maven

```bash
# Ejecutar todos los tests
./mvnw test

# Ejecutar tests específicos
./mvnw test -Dtest=OwnerControllerTests

# Ejecutar con cobertura
./mvnw verify
```

### Con Gradle

```bash
# Ejecutar todos los tests
./gradlew test

# Ejecutar tests específicos
./gradlew test --tests OwnerControllerTests

# Ejecutar con cobertura
./gradlew jacocoTestReport
```

## Cobertura de Código

El proyecto incluye JaCoCo para medición de cobertura:

- Reportes generados en `target/site/jacoco/`
- Umbral mínimo de cobertura configurado

## Tests de Integración

Los tests de integración requieren bases de datos externas:

```bash
# MySQL
./mvnw test -Dtest=MySqlIntegrationTests -Dspring.profiles.active=mysql

# PostgreSQL
./mvnw test -Dtest=PostgresIntegrationTests -Dspring.profiles.active=postgres
```

## Perfiles de Test

- `test`: Perfil por defecto para tests unitarios
- `mysql`: Para tests con MySQL
- `postgres`: Para tests con PostgreSQL

## Validaciones Estáticas

### Checkstyle

```bash
./mvnw checkstyle:check
```

Configurado con reglas específicas en `checkstyle.xml`

### Validación de Dependencias

No se permiten dependencias HTTP en producción (regla `nohttp-checkstyle`)</content>
<parameter name="filePath">c:\Users\amorlanc\Documents\spring-petclinic\docs\guia_pruebas.md