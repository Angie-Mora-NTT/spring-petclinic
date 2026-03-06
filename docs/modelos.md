# Modelos y Entidades

## Jerarquía de Clases

```
BaseEntity (@MappedSuperclass)
├── NamedEntity (@MappedSuperclass)
│   ├── PetType (@Entity - tabla "types")
│   ├── Specialty (@Entity - tabla "specialties")
│   └── Pet (@Entity - tabla "pets")
└── Person (@MappedSuperclass)
│   ├── Owner (@Entity - tabla "owners")
│   └── Vet (@Entity - tabla "vets")
└── Visit (@Entity - tabla "visits")
```

---

## Clases Base (Abstract / MappedSuperclass)

### BaseEntity
**Archivo:** `src/main/java/org/springframework/samples/petclinic/model/BaseEntity.java`
**Anotación:** `@MappedSuperclass`
**Implementa:** `Serializable`

| Campo | Tipo | Columna | Anotaciones |
|-------|------|---------|-------------|
| `id` | `Integer` | (PK) | `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` |

**Métodos:**
- `getId()` / `setId(Integer)` — Acceso al identificador
- `isNew()` — Retorna `true` si `id == null`

---

### NamedEntity
**Archivo:** `src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java`
**Extiende:** `BaseEntity`
**Anotación:** `@MappedSuperclass`

| Campo | Tipo | Columna | Anotaciones |
|-------|------|---------|-------------|
| `name` | `String` | `name` | `@Column(name = "name")`, `@NotBlank` |

---

### Person
**Archivo:** `src/main/java/org/springframework/samples/petclinic/model/Person.java`
**Extiende:** `BaseEntity`
**Anotación:** `@MappedSuperclass`

| Campo | Tipo | Columna | Anotaciones |
|-------|------|---------|-------------|
| `firstName` | `String` | `first_name` | `@Column(name = "first_name")`, `@NotBlank` |
| `lastName` | `String` | `last_name` | `@Column(name = "last_name")`, `@NotBlank` |

---

## Entidades JPA

### Owner
**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/Owner.java`
**Extiende:** `Person`
**Tabla:** `owners`

| Campo | Tipo | Columna | Anotaciones |
|-------|------|---------|-------------|
| `address` | `String` | `address` | `@Column(name = "address")`, `@NotBlank` |
| `city` | `String` | `city` | `@Column(name = "city")`, `@NotBlank` |
| `telephone` | `String` | `telephone` | `@Column(name = "telephone")`, `@NotBlank`, `@Pattern(regexp = "\\d{10}")` |
| `pets` | `List<Pet>` | FK `owner_id` | `@OneToMany(cascade = ALL, fetch = EAGER)`, `@JoinColumn(name = "owner_id")`, `@OrderBy("name")` |

**Campos heredados:** `id`, `firstName`, `lastName`

**Relaciones:**
- **OneToMany → Pet**: Un propietario tiene muchas mascotas (cascade ALL, carga eager, ordenadas por nombre)

**Métodos de negocio:**
- `addPet(Pet)` — Agrega una mascota si es nueva
- `getPet(String name)` / `getPet(Integer id)` — Busca mascota por nombre o ID
- `addVisit(Integer petId, Visit visit)` — Agrega una visita a una mascota específica

---

### Pet
**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/Pet.java`
**Extiende:** `NamedEntity`
**Tabla:** `pets`

| Campo | Tipo | Columna | Anotaciones |
|-------|------|---------|-------------|
| `birthDate` | `LocalDate` | `birth_date` | `@Column(name = "birth_date")`, `@DateTimeFormat(pattern = "yyyy-MM-dd")` |
| `type` | `PetType` | FK `type_id` | `@ManyToOne`, `@JoinColumn(name = "type_id")` |
| `visits` | `Set<Visit>` | FK `pet_id` | `@OneToMany(cascade = ALL, fetch = EAGER)`, `@JoinColumn(name = "pet_id")`, `@OrderBy("date ASC")` |

**Campos heredados:** `id`, `name`

**Relaciones:**
- **ManyToOne → PetType**: Cada mascota tiene un tipo
- **OneToMany → Visit**: Una mascota tiene muchas visitas (cascade ALL, carga eager, ordenadas por fecha)

---

### PetType
**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/PetType.java`
**Extiende:** `NamedEntity`
**Tabla:** `types`

Sin campos adicionales. Hereda `id` y `name` de `NamedEntity`.

---

### Visit
**Archivo:** `src/main/java/org/springframework/samples/petclinic/owner/Visit.java`
**Extiende:** `BaseEntity`
**Tabla:** `visits`

| Campo | Tipo | Columna | Anotaciones |
|-------|------|---------|-------------|
| `date` | `LocalDate` | `visit_date` | `@Column(name = "visit_date")`, `@DateTimeFormat(pattern = "yyyy-MM-dd")` |
| `description` | `String` | `description` | `@NotBlank` |

**Campos heredados:** `id`

**Nota:** En el constructor, `date` se inicializa con `LocalDate.now()`.

---

### Vet
**Archivo:** `src/main/java/org/springframework/samples/petclinic/vet/Vet.java`
**Extiende:** `Person`
**Tabla:** `vets`

| Campo | Tipo | Columna | Anotaciones |
|-------|------|---------|-------------|
| `specialties` | `Set<Specialty>` | Tabla join `vet_specialties` | `@ManyToMany(fetch = EAGER)`, `@JoinTable(name = "vet_specialties", joinColumns = @JoinColumn(name = "vet_id"), inverseJoinColumns = @JoinColumn(name = "specialty_id"))` |

**Campos heredados:** `id`, `firstName`, `lastName`

**Relaciones:**
- **ManyToMany ↔ Specialty**: Un veterinario puede tener muchas especialidades y una especialidad puede pertenecer a muchos veterinarios (tabla intermedia `vet_specialties`)

**Métodos:**
- `getSpecialties()` — Retorna especialidades ordenadas por nombre
- `getNrOfSpecialties()` — Retorna cantidad de especialidades
- `addSpecialty(Specialty)` — Agrega una especialidad

---

### Specialty
**Archivo:** `src/main/java/org/springframework/samples/petclinic/vet/Specialty.java`
**Extiende:** `NamedEntity`
**Tabla:** `specialties`

Sin campos adicionales. Hereda `id` y `name` de `NamedEntity`.

---

### Vets (Clase Wrapper)
**Archivo:** `src/main/java/org/springframework/samples/petclinic/vet/Vets.java`
**No es una entidad JPA** — Es un wrapper JAXB para serialización XML/JSON.

| Campo | Tipo | Anotaciones |
|-------|------|-------------|
| `vets` | `List<Vet>` | `@XmlElement` |

Anotada con `@XmlRootElement` para serialización XML.

---

## Tablas de Base de Datos

| Tabla | Entidad | Campos |
|-------|---------|--------|
| `owners` | Owner | id, first_name, last_name, address, city, telephone |
| `pets` | Pet | id, name, birth_date, type_id (FK→types), owner_id (FK→owners) |
| `types` | PetType | id, name |
| `visits` | Visit | id, pet_id (FK→pets), visit_date, description |
| `vets` | Vet | id, first_name, last_name |
| `specialties` | Specialty | id, name |
| `vet_specialties` | (tabla join) | vet_id (FK→vets), specialty_id (FK→specialties) |

---

## Relaciones entre Entidades

| Origen | Relación | Destino | FK / Join Table |
|--------|----------|---------|-----------------|
| Owner | OneToMany | Pet | `owner_id` en tabla `pets` |
| Pet | ManyToOne | PetType | `type_id` en tabla `pets` |
| Pet | OneToMany | Visit | `pet_id` en tabla `visits` |
| Vet | ManyToMany | Specialty | Tabla `vet_specialties` (`vet_id`, `specialty_id`) |

---

*Documentación generada a partir del código fuente del repositorio. Ver también: [README](README.md) | [API](api.md) | [Arquitectura](arquitectura.md) | [Diagramas](diagramas.md)*
