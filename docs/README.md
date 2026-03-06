# Documentación Técnica - Spring PetClinic

Esta documentación proporciona una visión completa del sistema Spring PetClinic, incluyendo arquitectura, modelos, controladores, diagramas de secuencia y guías de despliegue.

Toda la documentación se genera a partir del **código fuente real** del repositorio.

---

## 📂 Contenido

### Documentación principal

| # | Documento | Descripción |
|---|-----------|-------------|
| 1 | [Arquitectura](arquitectura.md) | Visión general, arquitectura MVC, stack tecnológico, estructura de paquetes |
| 2 | [API REST y Controladores](api.md) | Endpoints HTTP, controladores, repositorios |
| 3 | [Modelos y Entidades](modelos.md) | Clases JPA, campos, relaciones, tablas de BD |
| 4 | [Diagramas](diagramas.md) | Diagramas Mermaid: arquitectura, componentes, clases, secuencia |
| 5 | [Build y Despliegue](despliegue.md) | Build, ejecución local, Docker, Kubernetes |
| 6 | [Pruebas](pruebas.md) | Tests, cobertura, validación de estilo |
| 7 | [Hallazgos y Limitaciones](HALLAZGOS_Y_LIMITACIONES.md) | Observaciones, limitaciones, código de depuración |

### Documentación previa

| Documento | Descripción |
|-----------|-------------|
| [Descripción General](descripcion_general.md) | Descripción general del sistema |
| [Diagramas de Arquitectura](diagrama_arquitectura.md) | Diagramas de arquitectura (previo) |
| [Controladores y Endpoints](controladores_endpoints.md) | Documentación de controladores (previo) |
| [Diagramas de Secuencia](diagramas_secuencia.md) | Diagramas de secuencia (previo) |
| [Instrucciones de Despliegue](instrucciones_despliegue.md) | Instrucciones de despliegue (previo) |
| [Guía de Pruebas](guia_pruebas.md) | Guía de pruebas (previo) |

### Recursos

| Directorio | Contenido |
|------------|-----------|
| [imagenes/](imagenes/) | Directorio para imágenes y recursos gráficos |

---

## 🚀 Inicio Rápido

```bash
# Clonar y ejecutar
git clone https://github.com/spring-projects/spring-petclinic.git
cd spring-petclinic
./mvnw spring-boot:run
```

Acceder a **http://localhost:8080**

---

## 🏗️ Arquitectura General

```mermaid
graph TB
    A[Usuario] --> B[Controladores Spring MVC]
    B --> C[OwnerController]
    B --> D[PetController]
    B --> E[VisitController]
    B --> F[VetController]

    C --> G[OwnerRepository]
    D --> G
    D --> G2[PetTypeRepository]
    E --> G
    F --> H[VetRepository]

    G --> I[JPA/Hibernate]
    G2 --> I
    H --> I

    I --> J[Base de Datos]
    B --> K[Thymeleaf Templates]
```

## 📦 Modelos Principales

- **Owner**: Propietario con información personal y lista de mascotas
- **Pet**: Mascota con fecha de nacimiento, tipo y visitas
- **Visit**: Visita veterinaria con fecha y descripción
- **Vet**: Veterinario con especialidades
- **Specialty**: Especialidad veterinaria
- **PetType**: Tipo de mascota (perro, gato, etc.)

## 🔧 Tecnologías

- **Backend**: Spring Boot 3.5.0, Java 17
- **Persistencia**: Spring Data JPA, Hibernate
- **Frontend**: Thymeleaf, Bootstrap 5.3.6
- **Base de Datos**: H2, MySQL 9.2, PostgreSQL 17.5
- **Build**: Maven 3.9+, Gradle (alternativo)
- **Caché**: Caffeine, JCache (JSR-107)
- **Testing**: JUnit 5, MockMvc, TestContainers
- **Contenedorización**: Docker Compose, Kubernetes