# API REST y Controladores

## Resumen de Controladores

| Controlador | Archivo | Paquete |
|-------------|---------|---------|
| OwnerController | `owner/OwnerController.java` | `org.springframework.samples.petclinic.owner` |
| PetController | `owner/PetController.java` | `org.springframework.samples.petclinic.owner` |
| VisitController | `owner/VisitController.java` | `org.springframework.samples.petclinic.owner` |
| VetController | `vet/VetController.java` | `org.springframework.samples.petclinic.vet` |
| WelcomeController | `system/WelcomeController.java` | `org.springframework.samples.petclinic.system` |
| CrashController | `system/CrashController.java` | `org.springframework.samples.petclinic.system` |

> **Nota:** Esta aplicación utiliza Thymeleaf como motor de plantillas. La mayoría de los endpoints retornan vistas HTML, no respuestas JSON. La excepción es `GET /vets` que retorna JSON/XML.

---

## 1. OwnerController

**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java`
**Repositorio inyectado:** `OwnerRepository`

| Ruta | Método HTTP | Método Java | Descripción | Repositorio invocado |
|------|-------------|-------------|-------------|---------------------|
| `/owners/new` | GET | `initCreationForm()` | Muestra formulario para crear propietario | — |
| `/owners/new` | POST | `processCreationForm()` | Procesa creación de propietario | `OwnerRepository.save(owner)` |
| `/owners/find` | GET | `initFindForm()` | Muestra formulario de búsqueda | — |
| `/owners` | GET | `processFindForm()` | Busca propietarios por apellido (paginado) | `OwnerRepository.findByLastNameStartingWith(lastName, pageable)` |
| `/owners/{ownerId}` | GET | `showOwner()` | Muestra detalles de un propietario | `OwnerRepository.findById(ownerId)` |
| `/owners/{ownerId}/edit` | GET | `initUpdateOwnerForm()` | Muestra formulario de edición | `OwnerRepository.findById(ownerId)` (vía `@ModelAttribute`) |
| `/owners/{ownerId}/edit` | POST | `processUpdateOwnerForm()` | Procesa actualización de propietario | `OwnerRepository.save(owner)` |

**Parámetros destacados:**
- `processFindForm()` acepta `@RequestParam(defaultValue="1") int page` para paginación
- Los métodos de edición usan `@PathVariable("ownerId") int ownerId`
- La validación se realiza con `@Valid` y `BindingResult`

---

## 2. PetController

**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/PetController.java`
**Mapping base de clase:** `/owners/{ownerId}`
**Repositorios inyectados:** `OwnerRepository`, `PetTypeRepository`

| Ruta | Método HTTP | Método Java | Descripción | Repositorio invocado |
|------|-------------|-------------|-------------|---------------------|
| `/owners/{ownerId}/pets/new` | GET | `initCreationForm()` | Muestra formulario para crear mascota | `PetTypeRepository.findPetTypes()` |
| `/owners/{ownerId}/pets/new` | POST | `processCreationForm()` | Procesa creación de mascota | `OwnerRepository.save(owner)` |
| `/owners/{ownerId}/pets/{petId}/edit` | GET | `initUpdateForm()` | Muestra formulario de edición de mascota | `PetTypeRepository.findPetTypes()` (vía `@ModelAttribute`) |
| `/owners/{ownerId}/pets/{petId}/edit` | POST | `processUpdateForm()` | Procesa actualización de mascota | `OwnerRepository.save(owner)` |

**Atributos del modelo (`@ModelAttribute`):**
- `populatePetTypes()`: Carga lista de tipos de mascota desde `PetTypeRepository.findPetTypes()`
- `findOwner()`: Carga el propietario desde `OwnerRepository.findById(ownerId)`
- `findPet()`: Carga la mascota del propietario (nueva o existente por `petId`)

**Validación:** Usa `PetValidator` como validador personalizado registrado en `@InitBinder`

---

## 3. VisitController

**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/VisitController.java`
**Repositorio inyectado:** `OwnerRepository`

| Ruta | Método HTTP | Método Java | Descripción | Repositorio invocado |
|------|-------------|-------------|-------------|---------------------|
| `/owners/{ownerId}/pets/{petId}/visits/new` | GET | `initNewVisitForm()` | Muestra formulario para crear visita | `OwnerRepository.findById(ownerId)` (vía `@ModelAttribute`) |
| `/owners/{ownerId}/pets/{petId}/visits/new` | POST | `processNewVisitForm()` | Procesa creación de visita | `OwnerRepository.save(owner)` |

**Atributos del modelo (`@ModelAttribute`):**
- `loadPetWithVisit()`: Carga el propietario, obtiene la mascota por `petId`, crea una nueva `Visit` y la agrega a la mascota

---

## 4. VetController

**Archivo:** `src/main/java/org/springframework/samples/petclinic/vet/VetController.java`
**Repositorio inyectado:** `VetRepository`

| Ruta | Método HTTP | Método Java | Descripción | Repositorio invocado |
|------|-------------|-------------|-------------|---------------------|
| `/vets.html` | GET | `showVetList()` | Muestra lista de veterinarios (vista HTML, paginada) | `VetRepository.findAll(pageable)` |
| `/vets` | GET | `showResourcesVetList()` | Retorna lista de veterinarios en JSON/XML (`@ResponseBody`) | `VetRepository.findAll()` |

**Parámetros destacados:**
- `showVetList()` acepta `@RequestParam(defaultValue="1") int page` para paginación
- `showResourcesVetList()` usa `@ResponseBody` para serialización directa (JSON/XML)
- Los resultados de `VetRepository` están cacheados (caché `"vets"`)

---

## 5. WelcomeController

**Archivo:** `src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java`

| Ruta | Método HTTP | Método Java | Descripción | Repositorio invocado |
|------|-------------|-------------|-------------|---------------------|
| `/` | GET | `welcome()` | Muestra página de bienvenida | — |

---

## 6. CrashController

**Archivo:** `src/main/java/org/springframework/samples/petclinic/system/CrashController.java`

| Ruta | Método HTTP | Método Java | Descripción | Repositorio invocado |
|------|-------------|-------------|-------------|---------------------|
| `/oups` | GET | `triggerException()` | Lanza `RuntimeException` para demostrar manejo de errores | — |

---

## Repositorios

### OwnerRepository
**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java`
**Extiende:** `JpaRepository<Owner, Integer>`

| Método | Descripción |
|--------|-------------|
| `findByLastNameStartingWith(String lastName, Pageable pageable)` | Busca propietarios por inicio de apellido (paginado) |
| `findById(Integer id)` | Busca propietario por ID |
| Métodos heredados de `JpaRepository` | `save()`, `delete()`, `findAll()`, etc. |

### PetTypeRepository
**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/PetTypeRepository.java`
**Extiende:** `JpaRepository<PetType, Integer>`

| Método | Descripción |
|--------|-------------|
| `findPetTypes()` | Retorna todos los tipos de mascota ordenados por nombre (`@Query`) |

### VetRepository
**Archivo:** `src/main/java/org/springframework/samples/petclinic/vet/VetRepository.java`
**Extiende:** `Repository<Vet, Integer>`

| Método | Descripción |
|--------|-------------|
| `findAll()` | Retorna todos los veterinarios (cacheado en `"vets"`) |
| `findAll(Pageable pageable)` | Retorna veterinarios paginados (cacheado en `"vets"`) |

---

*Documentación generada a partir del código fuente del repositorio. Ver también: [README](README.md) | [Arquitectura](arquitectura.md) | [Modelos](modelos.md) | [Diagramas](diagramas.md)*
