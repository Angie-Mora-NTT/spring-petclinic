# Documentación Técnica - Spring Petclinic

## Descripción General del Sistema

Spring Petclinic es una aplicación de ejemplo que demuestra el uso de Spring Boot para construir una aplicación web de gestión de una clínica veterinaria. El sistema permite gestionar propietarios (owners), mascotas (pets), visitas veterinarias (visits) y veterinarios (vets).

### Arquitectura y Tecnologías

La aplicación sigue el patrón de arquitectura MVC (Model-View-Controller) utilizando Spring Framework:

- **Framework Principal**: Spring Boot 3.5.0
- **Lenguaje**: Java 17
- **Persistencia**: Spring Data JPA con Hibernate
- **Base de Datos**: Soporte para H2 (por defecto), MySQL y PostgreSQL
- **Vista**: Thymeleaf para templates HTML
- **Validación**: Bean Validation (Jakarta Validation)
- **Cache**: Caffeine con JCache API
- **Build**: Maven y Gradle
- **Contenedorización**: Docker y Kubernetes

### Capas de la Arquitectura

1. **Capa de Presentación**: Controladores Spring MVC que manejan las solicitudes HTTP y devuelven vistas Thymeleaf
2. **Capa de Servicio**: Repositorios Spring Data JPA que encapsulan el acceso a datos
3. **Capa de Modelo**: Entidades JPA que representan el dominio (Owner, Pet, Visit, Vet, Specialty)
4. **Capa de Datos**: Bases de datos relacionales con esquemas definidos

### Funcionalidades Principales

- Gestión de propietarios y sus mascotas
- Programación de visitas veterinarias
- Listado y búsqueda de veterinarios
- Interfaz web responsiva con Bootstrap</content>
<parameter name="filePath">c:\Users\amorlanc\Documents\spring-petclinic\docs\descripcion_general.md