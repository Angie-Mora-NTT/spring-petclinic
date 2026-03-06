# Hallazgos y Limitaciones

## Hallazgos

### 1. No existe capa de servicios (Service Layer)
La aplicación no implementa una capa de servicios intermedia. Los controladores interactúan directamente con los repositorios JPA. Esta es una decisión de diseño intencional para simplificar la aplicación de demostración.

**Evidencia:** Ningún archivo con anotación `@Service` fue encontrado en el código fuente.

### 2. No existen operaciones DELETE
No se encontraron endpoints HTTP DELETE en ningún controlador. La aplicación no permite eliminar propietarios, mascotas, visitas ni veterinarios a través de la interfaz web o API.

**Evidencia:** No se encontró ninguna anotación `@DeleteMapping` ni método HTTP DELETE en los controladores.

### 3. No existen operaciones PUT/PATCH REST
Las operaciones de actualización se realizan mediante formularios HTML con POST, no con métodos PUT o PATCH RESTful. Esto es consistente con el enfoque MVC basado en Thymeleaf.

**Evidencia:** No se encontró ninguna anotación `@PutMapping` ni `@PatchMapping` en los controladores.

### 4. Único endpoint JSON/XML
Solo el endpoint `GET /vets` (en `VetController.showResourcesVetList()`) retorna datos en formato JSON/XML vía `@ResponseBody`. Todos los demás endpoints retornan vistas Thymeleaf (HTML).

### 5. No existe Dockerfile para la aplicación
El repositorio incluye un `docker-compose.yml` para bases de datos (MySQL y PostgreSQL) pero no contiene un `Dockerfile` para construir la imagen de la aplicación PetClinic. El archivo `.devcontainer/Dockerfile` es exclusivamente para el entorno de desarrollo VS Code.

La imagen `dsyer/petclinic` referenciada en `k8s/petclinic.yml` no se construye desde este repositorio.

### 6. Código de depuración en OwnerRepository
Se detectó un `System.out.println("Hola mundo");` al final del archivo `OwnerRepository.java` (línea 77), que parece ser código de depuración que no fue removido.

### 7. Caché solo para veterinarios
La configuración de caché (`CacheConfiguration.java`) solo define una caché llamada `"vets"` para el repositorio de veterinarios. No se implementa caché para propietarios, mascotas ni visitas.

### 8. Validación personalizada solo para Pet
El único validador personalizado encontrado es `PetValidator.java` para la entidad `Pet`. Las demás entidades usan únicamente anotaciones de Jakarta Validation (`@NotBlank`, `@Pattern`).

---

## Limitaciones de la Documentación

### 1. Diagramas de secuencia para DELETE
No se generaron diagramas de secuencia para operaciones DELETE ya que no existen en el código fuente.

### 2. Request/Response bodies detallados
Dado que la mayoría de endpoints retornan vistas HTML (Thymeleaf) y no JSON, no se documentaron bodies de request/response detallados. La excepción es `GET /vets` que retorna un objeto `Vets` serializado.

### 3. Carpeta `/docs/imagenes`
La carpeta `/docs/imagenes` fue creada según los requisitos, pero permanece vacía (con `.gitkeep`) ya que los diagramas se generan en formato Mermaid directamente en los archivos markdown.

### 4. Tests de controladores
Se identificaron archivos de test pero no se analizó en detalle el contenido de cada test para documentar cobertura específica por endpoint.

---

## Resumen de Endpoints por Método HTTP

| Método HTTP | Cantidad | Endpoints |
|-------------|----------|-----------|
| GET | 12 | `/`, `/oups`, `/owners/new`, `/owners/find`, `/owners`, `/owners/{id}`, `/owners/{id}/edit`, `/owners/{id}/pets/new`, `/owners/{id}/pets/{pid}/edit`, `/owners/{id}/pets/{pid}/visits/new`, `/vets.html`, `/vets` |
| POST | 5 | `/owners/new`, `/owners/{id}/edit`, `/owners/{id}/pets/new`, `/owners/{id}/pets/{pid}/edit`, `/owners/{id}/pets/{pid}/visits/new` |
| PUT | 0 | No encontrado en el código |
| PATCH | 0 | No encontrado en el código |
| DELETE | 0 | No encontrado en el código |

---

*Documentación generada a partir del código fuente del repositorio.*
