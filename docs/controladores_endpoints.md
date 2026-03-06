# Documentación de Controladores y Endpoints

La aplicación utiliza controladores Spring MVC que manejan solicitudes HTTP y devuelven vistas Thymeleaf. Algunos endpoints devuelven datos JSON.

## OwnerController

**Rutas base**: `/owners`

| Método | Ruta | Descripción | Modelo |
|--------|------|-------------|--------|
| GET | `/owners/new` | Muestra formulario para crear nuevo propietario | Owner |
| POST | `/owners/new` | Procesa creación de propietario | Owner |
| GET | `/owners/find` | Muestra formulario de búsqueda de propietarios | - |
| GET | `/owners` | Busca propietarios por apellido (con paginación) | Owner |
| GET | `/owners/{ownerId}/edit` | Muestra formulario para editar propietario | Owner |
| POST | `/owners/{ownerId}/edit` | Procesa actualización de propietario | Owner |
| GET | `/owners/{ownerId}` | Muestra detalles de propietario | Owner |

## PetController

**Rutas base**: `/owners/{ownerId}/pets`

| Método | Ruta | Descripción | Modelo |
|--------|------|-------------|--------|
| GET | `/owners/{ownerId}/pets/new` | Muestra formulario para crear nueva mascota | Pet |
| POST | `/owners/{ownerId}/pets/new` | Procesa creación de mascota | Pet |
| GET | `/owners/{ownerId}/pets/{petId}/edit` | Muestra formulario para editar mascota | Pet |
| POST | `/owners/{ownerId}/pets/{petId}/edit` | Procesa actualización de mascota | Pet |

## VisitController

**Rutas base**: `/owners/{ownerId}/pets/{petId}/visits`

| Método | Ruta | Descripción | Modelo |
|--------|------|-------------|--------|
| GET | `/owners/{ownerId}/pets/{petId}/visits/new` | Muestra formulario para crear nueva visita | Visit |
| POST | `/owners/{ownerId}/pets/{petId}/visits/new` | Procesa creación de visita | Visit |

## VetController

**Rutas base**: `/vets`

| Método | Ruta | Descripción | Modelo | Respuesta |
|--------|------|-------------|--------|-----------|
| GET | `/vets.html` | Muestra lista de veterinarios (HTML con paginación) | Vet | Vista Thymeleaf |
| GET | `/vets` | Devuelve lista de veterinarios en JSON | Vets | JSON |

## WelcomeController

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/` | Página de bienvenida |

## Modelos Involucrados

- **Owner**: firstName, lastName, address, city, telephone, pets
- **Pet**: name, birthDate, type, visits
- **Visit**: date, description
- **Vet**: firstName, lastName, specialties
- **Specialty**: name
- **PetType**: name</content>
<parameter name="filePath">c:\Users\amorlanc\Documents\spring-petclinic\docs\controladores_endpoints.md