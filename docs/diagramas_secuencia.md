# Diagramas de Secuencia

## Registrar Mascota

```mermaid
sequenceDiagram
    participant U as Usuario
    participant OC as OwnerController
    participant OR as OwnerRepository
    participant PC as PetController
    participant PTR as PetTypeRepository
    participant DB as Base de Datos

    U->>OC: GET /owners/new
    OC-->>U: Formulario crear owner
    
    U->>OC: POST /owners/new (datos owner)
    OC->>OR: save(owner)
    OR->>DB: INSERT owner
    DB-->>OR: OK
    OR-->>OC: owner guardado
    OC-->>U: Redirect /owners/{ownerId}
    
    U->>PC: GET /owners/{ownerId}/pets/new
    PC->>OR: findById(ownerId)
    OR->>DB: SELECT owner
    DB-->>OR: owner
    OR-->>PC: owner
    PC-->>U: Formulario crear pet
    
    U->>PC: POST /owners/{ownerId}/pets/new (datos pet)
    PC->>OR: findById(ownerId)
    OR->>DB: SELECT owner
    DB-->>OR: owner
    OR-->>PC: owner
    PC->>PTR: findPetTypes()
    PTR->>DB: SELECT pet_types
    DB-->>PTR: tipos
    PTR-->>PC: tipos
    PC->>PC: Validar pet
    PC->>OR: save(owner con nueva pet)
    OR->>DB: INSERT pet
    DB-->>OR: OK
    OR-->>PC: OK
    PC-->>U: Redirect /owners/{ownerId}
```

## Agendar Visita

```mermaid
sequenceDiagram
    participant U as Usuario
    participant VC as VisitController
    participant OR as OwnerRepository
    participant DB as Base de Datos

    U->>VC: GET /owners/{ownerId}/pets/{petId}/visits/new
    VC->>OR: findById(ownerId)
    OR->>DB: SELECT owner
    DB-->>OR: owner
    OR-->>VC: owner
    VC->>VC: Obtener pet de owner
    VC-->>U: Formulario crear visit
    
    U->>VC: POST /owners/{ownerId}/pets/{petId}/visits/new (datos visit)
    VC->>OR: findById(ownerId)
    OR->>DB: SELECT owner
    DB-->>OR: owner
    OR-->>VC: owner
    VC->>VC: Validar visit
    VC->>OR: save(owner con nueva visit)
    OR->>DB: INSERT visit
    DB-->>OR: OK
    OR-->>VC: OK
    VC-->>U: Redirect /owners/{ownerId}
```

## Buscar Veterinario

```mermaid
sequenceDiagram
    participant U as Usuario
    participant VC as VetController
    participant VR as VetRepository
    participant DB as Base de Datos

    U->>VC: GET /vets.html (o /vets para JSON)
    VC->>VR: findAll() con paginación
    VR->>DB: SELECT vets
    DB-->>VR: lista de vets
    VR-->>VC: vets
    VC-->>U: Vista con lista de veterinarios
```</content>
<parameter name="filePath">c:\Users\amorlanc\Documents\spring-petclinic\docs\diagramas_secuencia.md