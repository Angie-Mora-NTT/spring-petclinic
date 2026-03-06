# Diagramas de Arquitectura

## Arquitectura General

```mermaid
graph TB
    A[Usuario] --> B[Controladores Spring MVC]
    B --> C[OwnerController]
    B --> D[PetController]
    B --> E[VisitController]
    B --> F[VetController]
    B --> G[WelcomeController]
    
    C --> H[OwnerRepository]
    D --> H
    D --> I[PetTypeRepository]
    E --> H
    F --> J[VetRepository]
    
    H --> K[JPA/Hibernate]
    I --> K
    J --> K
    
    K --> L[Base de Datos]
    L --> M[(H2/MySQL/PostgreSQL)]
    
    B --> N[Thymeleaf Templates]
    N --> O[Vistas HTML]
```

## Diagrama de Clases

```mermaid
classDiagram
    class NamedEntity {
        +String name
    }
    
    class Person {
        +String firstName
        +String lastName
    }
    
    class BaseEntity {
        +Integer id
    }
    
    class Owner {
        +String address
        +String city
        +String telephone
        +List~Pet~ pets
        +addPet(Pet pet)
    }
    
    class Pet {
        +LocalDate birthDate
        +PetType type
        +Set~Visit~ visits
        +addVisit(Visit visit)
    }
    
    class Visit {
        +LocalDate date
        +String description
    }
    
    class Vet {
        +Set~Specialty~ specialties
        +addSpecialty(Specialty specialty)
    }
    
    class Specialty {
    }
    
    class PetType {
    }
    
    NamedEntity <|-- Person
    NamedEntity <|-- Specialty
    NamedEntity <|-- PetType
    
    Person <|-- Owner
    Person <|-- Vet
    
    BaseEntity <|-- Visit
    
    Owner "1" --> "*" Pet : owns
    Pet "1" --> "*" Visit : has
    Pet --> "1" PetType : has
    Vet "*" --> "*" Specialty : has
```

## Diagrama de Componentes

```mermaid
graph TB
    subgraph "Capa de Presentación"
        WC[WelcomeController]
        OC[OwnerController]
        PC[PetController]
        VC[VisitController]
        VetC[VetController]
    end
    
    subgraph "Capa de Servicio"
        OR[OwnerRepository]
        PTR[PetTypeRepository]
        VR[VetRepository]
    end
    
    subgraph "Capa de Dominio"
        Owner[Owner Entity]
        Pet[Pet Entity]
        Visit[Visit Entity]
        Vet[Vet Entity]
        Specialty[Specialty Entity]
        PetType[PetType Entity]
    end
    
    subgraph "Capa de Infraestructura"
        JPA[JPA/Hibernate]
        DB[(Base de Datos)]
        Cache[Caffeine Cache]
    end
    
    subgraph "Frameworks"
        SB[Spring Boot]
        MVC[Spring MVC]
        Thymeleaf[Thymeleaf]
        Validation[Bean Validation]
    end
    
    WC --> Thymeleaf
    OC --> Thymeleaf
    PC --> Thymeleaf
    VC --> Thymeleaf
    VetC --> Thymeleaf
    
    OC --> OR
    PC --> OR
    PC --> PTR
    VC --> OR
    VetC --> VR
    
    OR --> JPA
    PTR --> JPA
    VR --> JPA
    
    JPA --> DB
    JPA --> Cache
    
    SB --> MVC
    SB --> JPA
    SB --> Validation
```</content>
<parameter name="filePath">c:\Users\amorlanc\Documents\spring-petclinic\docs\diagrama_arquitectura.md