# Documentación Técnica - Spring Petclinic

Esta documentación proporciona una visión completa del sistema Spring Petclinic, incluyendo arquitectura, modelos, controladores, diagramas de secuencia y guías de despliegue.

## Contenido

1. [Descripción General](descripcion_general.md)
   - Arquitectura MVC
   - Tecnologías utilizadas
   - Capas del sistema

2. [Diagramas de Arquitectura](diagrama_arquitectura.md)
   - Arquitectura general
   - Diagrama de clases
   - Diagrama de componentes

3. [Controladores y Endpoints](controladores_endpoints.md)
   - OwnerController
   - PetController
   - VisitController
   - VetController
   - WelcomeController

4. [Diagramas de Secuencia](diagramas_secuencia.md)
   - Registrar mascota
   - Agendar visita
   - Buscar veterinario

5. [Instrucciones de Despliegue](instrucciones_despliegue.md)
   - Compilación
   - Ejecución local
   - Docker
   - Kubernetes

6. [Guía de Pruebas](guia_pruebas.md)
   - Tests unitarios
   - Tests de integración
   - Cobertura de código
   - Validaciones estáticas

## Inicio Rápido

```bash
# Clonar y ejecutar
git clone https://github.com/spring-projects/spring-petclinic.git
cd spring-petclinic
./mvnw spring-boot:run
```

Acceder a `http://localhost:8080`

## Arquitectura General

```mermaid
graph TB
    A[Usuario] --> B[Controladores Spring MVC]
    B --> C[OwnerController]
    B --> D[PetController]
    B --> E[VisitController]
    B --> F[VetController]
    
    C --> G[OwnerRepository]
    D --> G
    E --> G
    F --> H[VetRepository]
    
    G --> I[JPA/Hibernate]
    H --> I
    
    I --> J[Base de Datos]
    B --> K[Thymeleaf Templates]
```

## Modelos Principales

- **Owner**: Propietario con información personal y lista de mascotas
- **Pet**: Mascota con fecha de nacimiento, tipo y visitas
- **Visit**: Visita veterinaria con fecha y descripción
- **Vet**: Veterinario con especialidades
- **Specialty**: Especialidad veterinaria
- **PetType**: Tipo de mascota (perro, gato, etc.)

## Tecnologías

- **Backend**: Spring Boot 3.5.0, Java 17
- **Persistencia**: Spring Data JPA, Hibernate
- **Frontend**: Thymeleaf, Bootstrap 5
- **Base de Datos**: H2, MySQL, PostgreSQL
- **Build**: Maven, Gradle
- **Contenedorización**: Docker, Kubernetes</content>
<parameter name="filePath">c:\Users\amorlanc\Documents\spring-petclinic\docs\README.md