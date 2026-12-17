# Appunti esame - Spring Boot / JPA

## 1. Creare progetto Maven in Eclipse

`File > New > Spring Starter Project > Next`

| Campo | Valore |
|---|---|
| Name | `<NomeProgetto>` |
| Type | Maven |
| Packaging | jar |
| Java | 17 |
| Group | `com.example` |
| Artifact | `<auto = Name>` |
| Package | `com.spring.<app>` |
| Spring Boot | `4.0.10` (4.1/4.2 = errore m2e) |

`Next >` Dependencies:

- [x] Spring Data JPA
- [x] Spring Web
- [x] PostgreSQL Driver

`Finish`

Dopo la creazione:

- Progetto > `Maven > Update Project` 
- Package in `src/main/java`: `entity`, `dao`, `dto`, `mapper`, `service`, `controller`, `exception`

Configura il proprerties:

spring.datasource.url=jdbc:postgresql://localhost:5432/<db>
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

---

### 1) inizializzazione

- crea le classi entity
- metti le annotazioni: `@Entity`, `@Table(name = "<tabella>")`
- metti gli id autogenerati: `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)`



### 2) Entity

#### classe non responsabile

- enuncia gli altri parametri (privati)
- imposta il parametro di riferimento per la FK usando le annotazioni: `@ManyToOne` e `@JoinColumn(name = "..._id", nullable = false)`
- metti getter, setter, hash, equals e toString
- metti i 2 constructor: vuoto, tutti i parametri tranne ID! (i constructor richiamano sempre i setter)

#### classe responsabile

- enuncia gli altri parametri (privati)
- imposta la lista contenente i riferimenti alle istanze della classe non responsabile usando le annotazioni: `@OneToMany(mappedBy = "<campo @ManyToOne>", cascade = CascadeType.ALL, orphanRemoval = true)`
- metti getter, setter, hash, equals e toString
- metti i 3 constructor: vuoto, tutti i parametri tranne ID! e il constructor privo della lista di riferimenti (i constructor richiamano sempre i setter)

**Gestione appartenenza** (essendo la classe responsabile):

- imposta `addClasseNonResponsabile` e `removeClasseNonResponsabile`: nel primo la FK va a `this`, nel secondo a `null`
- il setter della lista di riferimenti deve chiamare `this.<lista>.clear()`, verificare che la lista passata sia `!= null` e ciclarla con un for-each richiamando `addClasseNonResponsabile`

---

### 3) DAO

- imposta le 2 interfaccie per i repository come estensioni di `JpaRepository`
- metti l'annotation `@Repository` sulla firma
- metti come parametri dell'interfaccia `JpaRepository<ClasseEntity, ID_type(Integer)>`

---

### 4) DTO

#### `dtoClasseNonResponsabile`

- copia i parametri presenti nell'entity tranne quello per la FK
- sostituisci il parametro di fk con `parametroDiFkId` come riferimento per id
- imposta getter e setter
- imposta SOLO il costruttore vuoto

#### `dtoClasseResponsabile`

- copia i parametri presenti nell'entity
- sostituisci il tipo nella list da `Entity` a `Dto`
- imposta getter e setter
- imposta SOLO il costruttore vuoto

---

### 5) Mapper

#### `MapperClasseNonResponsabile`

**ToEntity**

- prende sia il `dtoClasseNonResponsabile` che `EntityClasseResponsabile`
- crea una nuova entity e lancia tutti i setter (id escluso!) passando i risultati dei getter + `EntityClasseResponsabile` per il parametro di FK

**ToDto**

- prende solo `EntityClasseNonResponsabile`
- crea un nuovo dto e lancia tutti i setter (id incluso) passando i risultati dei getter + `EntityClasseNonResponsabile.getParametroDiFK().getId()` per il `parametroDiFkId`

#### `MapperClasseResponsabile`

**ToEntity**

- prende solo `DtoClasseResponsabile`
- crea una nuova entity e lancia tutti i setter (id escluso!) passando i risultati dei getter + `foreach` che richiama il `MapperClasseNonResponsabile` per convertire in Entity il risultato del getter della lista di `DtoClasseNonResponsabile`

**ToDto**

- prende solo `EntityClasseResponsabile`
- crea un nuovo dto e lancia tutti i setter (id incluso) passando i risultati dei getter + `stream` che richiama il `MapperClasseNonResponsabile::toDto` per convertire in lista di Dto il risultato del getter di lista di `ClasseNonResponsabile`

---

### 6) Service

#### `ClasseResponsabileService`

- prepara l'interface enunciando solo i metodi pubblici: `registra`, `cerca`, `elenco`, `modifica`, `cancella`

#### `ClasseResponsabileServiceImpl`

- metti l'annotation `@Service` e `@Transactional` (sulla classe)
- metti l'annotation `@Autowired` sul parametro `classeResponsabileRepository`
- crea 1 metodo privato `trova`:
  - cerca l'istanza dal `classeResponsabileRepository` e lancia l'exception (runtime) se è `null`

**registra:**
- in una riga richiama il `save()` sulla `classeResponsabileRepository` richiamando il metodo `toEntity` dal `ClasseResponsabileMapper`

**cerca:**
- lancia il `trova` sul `classeResponsabileId` **passato dal metodo**

**elenco:**
- usa un `findAll()` sulla `classeResponsabileRepository` e tramite `stream` usa il `map(ClasseResponsabileMapper::toDto)`

**modifica:**
- lancia il `trova` sul `classeResponsabileId` **passato dal metodo**
- aggiorna solo i parametri propri (id, lista e FK esclusi) con i getter del dto
- `save()` sulla `classeResponsabileRepository` → `toDto`

**cancella:**
- lancia il `trova` sul `classeResponsabileId` **passato dal metodo**
- crea il `toDto` **prima** del `delete` (il `delete` ritorna `void`)
- `delete()` sull'istanza trovata (il cascade elimina i figli)
- restituisci il dto

#### `ClasseNonResponsabileService`

- prepara l'interface enunciando solo i metodi pubblici: `registra`, `cerca`, `elenco`, `modifica`, `cancella`
- ogni metodo riceve **anche** il `classeResponsabileId` **passato dal metodo** (dalla URL/path), tranne `elenco` che riceve solo quello

#### `ClasseNonResponsabileServiceImpl`

- metti l'annotation `@Service` e `@Transactional` (sulla classe)
- metti l'annotation `@Autowired` sui parametri `classeNonResponsabileRepository` e `classeResponsabileRepository`
- crea 2 metodi privati:
  - `trovaClasseResponsabile(id)`: identico al `trova` della responsabile
  - `trovaClasseNonResponsabile(classeResponsabileId, id)`: cerca l'istanza e lancia l'exception (runtime) se è `null` **o** se non appartiene al `classeResponsabileId` (il controllo sul padre è già qui)

**registra:**
- lancia il `trovaClasseResponsabile` sul `classeResponsabileId` **passato dal metodo**
- in una riga richiama il `save()` sulla `classeNonResponsabileRepository` richiamando il metodo `toEntity` dal `ClasseNonResponsabileMapper` passandogli l'entity responsabile trovata

**cerca:**
- lancia il `trovaClasseNonResponsabile` sul `classeResponsabileId` e sul `classeNonResponsabileId` **passati dal metodo**

**elenco:**
- usa un `findAll()` sulla `classeNonResponsabileRepository` e tramite `stream` filtra per `classeResponsabileId` e usa il `map(ClasseNonResponsabileMapper::toDto)`

**modifica:**
- lancia il `trovaClasseNonResponsabile` sul `classeResponsabileId` e sul `classeNonResponsabileId` **passati dal metodo**
- aggiorna solo i parametri propri (id e FK esclusi) con i getter del dto: la FK **non cambia**, resta quella del path
- `save()` sulla `classeNonResponsabileRepository` → `toDto`

**cancella:**
- lancia il `trovaClasseNonResponsabile` sul `classeResponsabileId` e sul `classeNonResponsabileId` **passati dal metodo**
- crea il `toDto` **prima** del `delete` (il `delete` ritorna `void`)
- `delete()` sull'istanza trovata
- restituisci il dto

---

### 7) Controller

#### `ClasseResponsabileController`

- metti le annotation `@RestController` e `@RequestMapping("/<classeResponsabile>")`
- metti l'annotation `@Autowired` sul parametro `classeResponsabileService`
- ogni metodo ritorna `ResponseEntity`:
  - `elenco`: `@GetMapping` sul path base → `ok(service.elenco())`
  - `cerca`: `@GetMapping("/{id}")` con `@PathVariable` → `ok(...)`
  - `registra`: `@PostMapping` con `@RequestBody` → `status(CREATED).body(...)`
  - `modifica`: `@PutMapping("/{id}")` con `@PathVariable` + `@RequestBody` → `ok(...)`
  - `cancella`: `@DeleteMapping("/{id}")` → `noContent().build()` (non restituisce il dto)

#### `ClasseNonResponsabileController`

- metti le annotation `@RestController` e `@RequestMapping("/<classeResponsabile>/{classeResponsabileId}/<classeNonResponsabile>")`
- metti l'annotation `@Autowired` sul parametro `classeNonResponsabileService`
- ogni metodo riceve il `classeResponsabileId` con `@PathVariable` **dal path**, mai dal dto
- stessi 5 metodi del controller responsabile: nel path c'è in più l'`id` del figlio

---

### 8) Exception

- crea 1 exception per classe not found: `ClasseResponsabileNotFoundException` e `ClasseNonResponsabileNotFoundException`
  - estende `RuntimeException`, costruttore con `String message` (passa alla `super`)
  - `serialVersionUID = 1L`
- nel `trova` e nel `trovaClasseNonResponsabile` lancia la relativa NotFound (sostituisce la runtime)
- crea `ErroreDTO` nel package `dto`: campo `message`, 2 costruttori (vuoto e con `message`), getter e setter
- crea `GlobalExceptionHandler` nel package `exception`:
  - annotation `@RestControllerAdvice`
  - per ogni exception un metodo `@ExceptionHandler(...)` che ritorna `ResponseEntity.status(NOT_FOUND).body(new ErroreDTO(ex.getMessage()))`
