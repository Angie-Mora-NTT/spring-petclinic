# Diagramas

Todos los diagramas están generados en formato **Mermaid** y se basan exclusivamente en el código fuente del repositorio.

---

## 1. Diagrama de Arquitectura

```mermaid
graph TB
    subgraph Cliente
        Browser[Navegador Web]
    end

    subgraph "Spring Boot Application"
        subgraph "Capa de Presentación"
            Thymeleaf[Motor Thymeleaf]
            WC[WelcomeController]
            CC[CrashController]
        end

        subgraph "Capa de Controladores"
            OC[OwnerController]
            PC[PetController]
            VC[VisitController]
            VetC[VetController]
        end

        subgraph "Capa de Repositorios"
            OR[OwnerRepository]
            PTR[PetTypeRepository]
            VetR[VetRepository]
        end

        subgraph "Configuración"
            CacheConf[CacheConfiguration]
            WebConf[WebConfiguration]
        end

        Cache[(Caffeine Cache)]
    end

    subgraph "Base de Datos"
        H2[(H2 - por defecto)]
        MySQL[(MySQL 9.2)]
        PostgreSQL[(PostgreSQL 17.5)]
    end

    Browser -->|HTTP| Thymeleaf
    Browser -->|HTTP| WC
    Browser -->|HTTP| CC
    Browser -->|HTTP| OC
    Browser -->|HTTP| PC
    Browser -->|HTTP| VC
    Browser -->|HTTP| VetC

    OC --> OR
    PC --> OR
    PC --> PTR
    VC --> OR
    VetC --> VetR
    VetR --> Cache
    CacheConf --> Cache

    OR --> H2
    OR --> MySQL
    OR --> PostgreSQL
    PTR --> H2
    PTR --> MySQL
    PTR --> PostgreSQL
    VetR --> H2
    VetR --> MySQL
    VetR --> PostgreSQL
```

---

## 2. Diagrama de Componentes

```mermaid
graph LR
    subgraph "owner package"
        OwnerController
        PetController
        VisitController
        OwnerRepository
        PetTypeRepository
        Owner
        Pet
        PetType
        Visit
        PetValidator
        PetTypeFormatter
    end

    subgraph "vet package"
        VetController
        VetRepository
        Vet
        Specialty
        Vets
    end

    subgraph "model package"
        BaseEntity
        NamedEntity
        Person
    end

    subgraph "system package"
        WelcomeController
        CrashController
        CacheConfiguration
        WebConfiguration
    end

    OwnerController --> OwnerRepository
    PetController --> OwnerRepository
    PetController --> PetTypeRepository
    VisitController --> OwnerRepository
    VetController --> VetRepository

    Owner --> Person
    Vet --> Person
    Pet --> NamedEntity
    PetType --> NamedEntity
    Specialty --> NamedEntity
    Visit --> BaseEntity
    Person --> BaseEntity
    NamedEntity --> BaseEntity

    Owner -->|OneToMany| Pet
    Pet -->|ManyToOne| PetType
    Pet -->|OneToMany| Visit
    Vet -->|ManyToMany| Specialty
```

---

## 3. Diagrama de Clases (Modelos Principales)

```mermaid
classDiagram
    class BaseEntity {
        <<MappedSuperclass>>
        -Integer id
        +getId() Integer
        +setId(Integer)
        +isNew() boolean
    }

    class NamedEntity {
        <<MappedSuperclass>>
        -String name
        +getName() String
        +setName(String)
    }

    class Person {
        <<MappedSuperclass>>
        -String firstName
        -String lastName
        +getFirstName() String
        +setFirstName(String)
        +getLastName() String
        +setLastName(String)
    }

    class Owner {
        <<Entity: owners>>
        -String address
        -String city
        -String telephone
        -List~Pet~ pets
        +addPet(Pet)
        +getPet(String) Pet
        +getPet(Integer) Pet
        +addVisit(Integer, Visit)
    }

    class Pet {
        <<Entity: pets>>
        -LocalDate birthDate
        -PetType type
        -Set~Visit~ visits
        +addVisit(Visit)
    }

    class PetType {
        <<Entity: types>>
    }

    class Visit {
        <<Entity: visits>>
        -LocalDate date
        -String description
    }

    class Vet {
        <<Entity: vets>>
        -Set~Specialty~ specialties
        +getSpecialties() List~Specialty~
        +getNrOfSpecialties() int
        +addSpecialty(Specialty)
    }

    class Specialty {
        <<Entity: specialties>>
    }

    class Vets {
        <<XML Wrapper>>
        -List~Vet~ vets
        +getVetList() List~Vet~
    }

    BaseEntity <|-- NamedEntity
    BaseEntity <|-- Person
    BaseEntity <|-- Visit
    NamedEntity <|-- PetType
    NamedEntity <|-- Specialty
    NamedEntity <|-- Pet
    Person <|-- Owner
    Person <|-- Vet

    Owner "1" --> "*" Pet : pets
    Pet "*" --> "1" PetType : type
    Pet "1" --> "*" Visit : visits
    Vet "*" --> "*" Specialty : specialties
    Vets --> Vet : vets
```

---

## 4. Diagramas de Secuencia

### 4.1 Crear Propietario (POST /owners/new)

```mermaid
sequenceDiagram
    actor Usuario
    participant Browser as Navegador
    participant OC as OwnerController
    participant OR as OwnerRepository
    participant DB as Base de Datos

    Usuario->>Browser: Llena formulario de nuevo propietario
    Browser->>OC: POST /owners/new (Owner datos)
    OC->>OC: Validar Owner (@Valid + BindingResult)

    alt Validación exitosa
        OC->>OR: save(owner)
        OR->>DB: INSERT INTO owners
        DB-->>OR: Owner persistido (con id)
        OR-->>OC: Owner guardado
        OC-->>Browser: Redirect /owners/{ownerId}
        Browser-->>Usuario: Vista de detalles del propietario
    else Validación fallida
        OC-->>Browser: Vista "createOrUpdateOwnerForm" con errores
        Browser-->>Usuario: Formulario con mensajes de error
    end
```

### 4.2 Obtener Propietario (GET /owners/{ownerId})

```mermaid
sequenceDiagram
    actor Usuario
    participant Browser as Navegador
    participant OC as OwnerController
    participant OR as OwnerRepository
    participant DB as Base de Datos

    Usuario->>Browser: Accede a /owners/{ownerId}
    Browser->>OC: GET /owners/{ownerId}
    OC->>OR: findById(ownerId)
    OR->>DB: SELECT FROM owners WHERE id = ?
    DB-->>OR: Owner + Pets + Visits (EAGER)
    OR-->>OC: Owner
    OC-->>Browser: Vista "ownerDetails" con datos
    Browser-->>Usuario: Página de detalles del propietario
```

### 4.3 Actualizar Propietario (POST /owners/{ownerId}/edit)

```mermaid
sequenceDiagram
    actor Usuario
    participant Browser as Navegador
    participant OC as OwnerController
    participant OR as OwnerRepository
    participant DB as Base de Datos

    Usuario->>Browser: Accede a /owners/{ownerId}/edit
    Browser->>OC: GET /owners/{ownerId}/edit
    OC->>OR: findById(ownerId) [@ModelAttribute]
    OR-->>OC: Owner existente
    OC-->>Browser: Vista "createOrUpdateOwnerForm" con datos
    Browser-->>Usuario: Formulario pre-llenado

    Usuario->>Browser: Modifica datos y envía
    Browser->>OC: POST /owners/{ownerId}/edit (Owner datos)
    OC->>OC: Validar Owner (@Valid + BindingResult)

    alt Validación exitosa
        OC->>OC: owner.setId(ownerId)
        OC->>OR: save(owner)
        OR->>DB: UPDATE owners SET ... WHERE id = ?
        DB-->>OR: Owner actualizado
        OR-->>OC: Owner guardado
        OC-->>Browser: Redirect /owners/{ownerId}
        Browser-->>Usuario: Vista de detalles actualizada
    else Validación fallida
        OC-->>Browser: Vista "createOrUpdateOwnerForm" con errores
        Browser-->>Usuario: Formulario con mensajes de error
    end
```

### 4.4 Crear Mascota (POST /owners/{ownerId}/pets/new)

```mermaid
sequenceDiagram
    actor Usuario
    participant Browser as Navegador
    participant PC as PetController
    participant OR as OwnerRepository
    participant PTR as PetTypeRepository
    participant DB as Base de Datos

    Usuario->>Browser: Llena formulario de nueva mascota
    Browser->>PC: POST /owners/{ownerId}/pets/new (Pet datos)
    PC->>OR: findById(ownerId) [@ModelAttribute]
    OR-->>PC: Owner existente
    PC->>PC: Validar Pet (PetValidator + BindingResult)

    alt Validación exitosa
        PC->>PC: owner.addPet(pet)
        PC->>OR: save(owner)
        OR->>DB: INSERT INTO pets + UPDATE owner
        DB-->>OR: Datos persistidos
        OR-->>PC: Owner guardado
        PC-->>Browser: Redirect /owners/{ownerId}
        Browser-->>Usuario: Vista del propietario con nueva mascota
    else Validación fallida
        PC-->>Browser: Vista "createOrUpdatePetForm" con errores
        Browser-->>Usuario: Formulario con mensajes de error
    end
```

### 4.5 Crear Visita (POST /owners/{ownerId}/pets/{petId}/visits/new)

```mermaid
sequenceDiagram
    actor Usuario
    participant Browser as Navegador
    participant ViC as VisitController
    participant OR as OwnerRepository
    participant DB as Base de Datos

    Usuario->>Browser: Llena formulario de nueva visita
    Browser->>ViC: POST /owners/{ownerId}/pets/{petId}/visits/new (Visit datos)
    ViC->>OR: findById(ownerId) [@ModelAttribute]
    OR-->>ViC: Owner con pets y visits (EAGER)
    ViC->>ViC: owner.addVisit(petId, visit)
    ViC->>ViC: Validar Visit (@Valid + BindingResult)

    alt Validación exitosa
        ViC->>OR: save(owner)
        OR->>DB: INSERT INTO visits + UPDATE
        DB-->>OR: Datos persistidos
        OR-->>ViC: Owner guardado
        ViC-->>Browser: Redirect /owners/{ownerId}
        Browser-->>Usuario: Vista del propietario con nueva visita
    else Validación fallida
        ViC-->>Browser: Vista "createOrUpdateVisitForm" con errores
        Browser-->>Usuario: Formulario con mensajes de error
    end
```

### 4.6 Obtener Veterinarios (GET /vets.html)

```mermaid
sequenceDiagram
    actor Usuario
    participant Browser as Navegador
    participant VetC as VetController
    participant VetR as VetRepository
    participant Cache as Caffeine Cache
    participant DB as Base de Datos

    Usuario->>Browser: Accede a /vets.html
    Browser->>VetC: GET /vets.html?page=1
    VetC->>VetR: findAll(pageable)

    alt Cache hit
        VetR->>Cache: Buscar en caché "vets"
        Cache-->>VetR: Datos cacheados
    else Cache miss
        VetR->>DB: SELECT FROM vets JOIN vet_specialties JOIN specialties
        DB-->>VetR: Lista de Vet con Specialties
        VetR->>Cache: Almacenar en caché "vets"
    end

    VetR-->>VetC: Page~Vet~
    VetC-->>Browser: Vista "vetList" con datos paginados
    Browser-->>Usuario: Lista de veterinarios
```

### 4.7 Obtener Veterinarios JSON (GET /vets)

```mermaid
sequenceDiagram
    actor Cliente
    participant VetC as VetController
    participant VetR as VetRepository
    participant Cache as Caffeine Cache
    participant DB as Base de Datos

    Cliente->>VetC: GET /vets
    VetC->>VetR: findAll()

    alt Cache hit
        VetR->>Cache: Buscar en caché "vets"
        Cache-->>VetR: Datos cacheados
    else Cache miss
        VetR->>DB: SELECT FROM vets JOIN vet_specialties JOIN specialties
        DB-->>VetR: Collection~Vet~
        VetR->>Cache: Almacenar en caché "vets"
    end

    VetR-->>VetC: Collection~Vet~
    VetC->>VetC: Wrap en Vets (JAXB)
    VetC-->>Cliente: JSON/XML Response (Vets)
```

> **Nota:** No se encontraron endpoints DELETE en el código fuente. La aplicación no implementa operaciones de eliminación para ninguna entidad.

---

*Documentación generada a partir del código fuente del repositorio. Ver también: [README](README.md) | [API](api.md) | [Modelos](modelos.md) | [Arquitectura](arquitectura.md)*
