# Arquitectura del Sistema

## 1. Visión General

**Spring PetClinic** es una aplicación de demostración construida con Spring Boot que implementa un sistema de gestión de clínica veterinaria. Permite administrar propietarios, mascotas, visitas y veterinarios.

## 2. Arquitectura Detectada

La aplicación sigue una **arquitectura MVC (Modelo-Vista-Controlador) por capas**, organizada por dominio funcional:

| Capa | Descripción | Paquetes |
|------|-------------|----------|
| **Controladores (Controller)** | Manejan las peticiones HTTP y retornan vistas Thymeleaf o JSON | `owner`, `vet`, `system` |
| **Repositorios (Repository)** | Acceso a datos mediante Spring Data JPA | `owner`, `vet` |
| **Modelo (Model/Entity)** | Entidades JPA que representan el dominio | `model`, `owner`, `vet` |
| **Configuración** | Configuración de caché, internacionalización y web | `system` |

> **Nota:** No existe una capa de servicios (Service) explícita. Los controladores interactúan directamente con los repositorios.

## 3. Stack Tecnológico

| Tecnología | Versión / Detalle | Fuente |
|------------|-------------------|--------|
| **Java** | 17 | `pom.xml` (`<java.version>17</java.version>`) |
| **Spring Boot** | 3.5.0 | `pom.xml` (parent) |
| **Spring Data JPA** | Incluido en Spring Boot | `pom.xml` (`spring-boot-starter-data-jpa`) |
| **Thymeleaf** | Incluido en Spring Boot | `pom.xml` (`spring-boot-starter-thymeleaf`) |
| **Bean Validation** | Jakarta Validation | `pom.xml` (`spring-boot-starter-validation`) |
| **Spring Boot Actuator** | Monitoreo y salud | `pom.xml` (`spring-boot-starter-actuator`) |
| **Caffeine Cache** | Cache en memoria | `pom.xml` (`caffeine`, `cache-api`) |
| **H2 Database** | Base de datos embebida (perfil por defecto) | `pom.xml`, `application.properties` |
| **MySQL** | 9.2 (perfil `mysql`) | `pom.xml` (`mysql-connector-j`), `docker-compose.yml` |
| **PostgreSQL** | 17.5 (perfil `postgres`) | `pom.xml` (`postgresql`), `docker-compose.yml` |
| **Bootstrap** | 5.3.6 | `pom.xml` (webjars) |
| **Font Awesome** | 4.7.0 | `pom.xml` (webjars) |
| **Maven** | 3.9+ | `pom.xml`, `.mvn/` |
| **Gradle** | Soporte alternativo | `build.gradle`, `settings.gradle` |
| **TestContainers** | Tests de integración con MySQL | `pom.xml` (`testcontainers`) |
| **JaCoCo** | Cobertura de código | `pom.xml` (plugin) |
| **Checkstyle** | Validación de estilo de código | `pom.xml` (plugin), `src/checkstyle/` |
| **GraalVM Native** | Soporte para compilación nativa | `pom.xml` (plugin) |

## 4. Estructura de Paquetes

```
org.springframework.samples.petclinic
├── PetClinicApplication.java          # Punto de entrada de la aplicación
├── PetClinicRuntimeHints.java         # Hints para GraalVM Native
├── model/                             # Clases base abstractas
│   ├── BaseEntity.java                # @MappedSuperclass - id
│   ├── NamedEntity.java               # @MappedSuperclass - name
│   └── Person.java                    # @MappedSuperclass - firstName, lastName
├── owner/                             # Dominio de propietarios y mascotas
│   ├── Owner.java                     # @Entity - tabla "owners"
│   ├── Pet.java                       # @Entity - tabla "pets"
│   ├── PetType.java                   # @Entity - tabla "types"
│   ├── Visit.java                     # @Entity - tabla "visits"
│   ├── OwnerController.java           # Controlador de propietarios
│   ├── PetController.java             # Controlador de mascotas
│   ├── VisitController.java           # Controlador de visitas
│   ├── OwnerRepository.java           # Repositorio JPA de propietarios
│   ├── PetTypeRepository.java         # Repositorio JPA de tipos de mascota
│   ├── PetValidator.java              # Validador personalizado de mascotas
│   └── PetTypeFormatter.java          # Formateador de tipos de mascota
├── vet/                               # Dominio de veterinarios
│   ├── Vet.java                       # @Entity - tabla "vets"
│   ├── Specialty.java                 # @Entity - tabla "specialties"
│   ├── Vets.java                      # Wrapper XML para lista de vets
│   └── VetController.java            # Controlador de veterinarios
│   └── VetRepository.java            # Repositorio JPA de veterinarios
└── system/                            # Configuración e infraestructura
    ├── CacheConfiguration.java        # Configuración de caché JCache
    ├── WebConfiguration.java          # Configuración web e i18n
    ├── CrashController.java           # Controlador de prueba de errores
    └── WelcomeController.java         # Controlador de página de inicio
```

## 5. Perfiles de Base de Datos

| Perfil | Base de Datos | Archivo de Configuración | Puerto |
|--------|--------------|--------------------------|--------|
| (por defecto) | H2 (embebida) | `application.properties` | N/A (embebida) |
| `mysql` | MySQL 9.2 | `application-mysql.properties` | 3306 |
| `postgres` | PostgreSQL 17.5 | `application-postgres.properties` | 5432 |

## 6. Configuraciones Relevantes

### CacheConfiguration
- **Archivo:** `system/CacheConfiguration.java`
- Habilita caché con `@EnableCaching`
- Configura caché JCache llamada `"vets"` para el endpoint de veterinarios
- Usa Caffeine como proveedor de caché

### WebConfiguration
- **Archivo:** `system/WebConfiguration.java`
- Configura internacionalización (i18n) con `SessionLocaleResolver`
- Idioma por defecto: inglés
- Cambio de idioma vía parámetro URL `?lang=`
- Idiomas soportados: EN, DE, ES, PT, TR, FA, RU, KO

---

*Documentación generada a partir del código fuente del repositorio. Ver también: [README](README.md) | [API](api.md) | [Modelos](modelos.md) | [Diagramas](diagramas.md) | [Despliegue](despliegue.md) | [Pruebas](pruebas.md)*
