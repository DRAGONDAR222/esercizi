# Appunti esame - Spring Boot / JPA (Spedizioni)

Esercizio: gestione spedizioni (Destinazione → Spedizione → Collo).
Catena: 1 `Destinazione` ha N `Spedizione`; 1 `Spedizione` ha N `Collo`.

## Setup progetto

| Campo | Valore |
|---|---|
| Name | `SpedizioniSpring` |
| Group | `com.example` |
| Package base | `it.demo` |
| Java | 17 |
| Spring Boot | `4.2.0` (ok grazie al pin plugin in `~/.m2/settings.xml`) |
| Dependencies | Spring Data JPA, Spring Web, PostgreSQL Driver |

Package in `src/main/java`: `entity`, `dao`, `dto`, `mapper`, `service`, `controller`, `exception`

`application.properties`:
- `spring.datasource.url=jdbc:postgresql://localhost:5432/spedizioni?createDatabaseIfNotExist=true&autoReconnect=true&useSSL=false`
- `spring.datasource.username=postgres`
- `spring.datasource.password=postgres`
- `spring.jpa.hibernate.ddl-auto=update`
- `spring.jpa.show-sql=true`

---

### 1) Entity

#### `Collo` (non responsabile di `Spedizione`)

- `@Entity`, `@Table(name = "collo")`
- `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` su `id`
- parametri privati: `id`, `descrizione`, `pesoGr`
- FK: `@ManyToOne` + `@JoinColumn(name = "spedizione_id", nullable = false)` su `Spedizione spedizione`
- getter, setter, hash, equals, toString
- 2 constructor: vuoto, tutti i parametri tranne ID (richiamano i setter): `(String descrizione, Integer pesoGr, Spedizione spedizione)`

#### `Spedizione` (intermedia: non responsabile di `Destinazione`, responsabile di `Collo`)

- `@Entity`, `@Table(name = "spedizione")`
- `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` su `id`
- parametri privati: `id`, `stato`
- FK: `@ManyToOne` + `@JoinColumn(name = "destinazione_id", nullable = false)` su `Destinazione destinazione`
- lista: `@OneToMany(mappedBy = "spedizione", cascade = CascadeType.ALL, orphanRemoval = true)` su `List<Collo> colli = new ArrayList<>()`
- getter, setter, hash, equals, toString
- 3 constructor: vuoto, `(String stato, Destinazione destinazione)`, `(String stato, Destinazione destinazione, List<Collo> colli)` (id escluso, richiamano i setter)
- **Gestione appartenenza** (lato `Collo`):
  - `addCollo(collo)`: `this.colli.add(collo)` + `collo.setSpedizione(this)` (FK a `this`)
  - `removeCollo(collo)`: `this.colli.remove(collo)` + `collo.setSpedizione(null)` (FK a `null`)
  - `setColli`: `this.colli.clear()` + `if (colli != null)` + for-each che chiama `addCollo`

#### `Destinazione` (responsabile di `Spedizione`)

- `@Entity`, `@Table(name = "destinazione")`
- `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` su `id`
- parametri privati: `id`, `denominazione`
- lista: `@OneToMany(mappedBy = "destinazione", cascade = CascadeType.ALL, orphanRemoval = true)` su `List<Spedizione> spedizioni = new ArrayList<>()`
- getter, setter
- 3 constructor: vuoto, `(String denominazione)`, `(String denominazione, List<Spedizione> spedizioni)` (id escluso, richiamano i setter)
- **Gestione appartenenza** (lato `Spedizione`):
  - `addSpedizione(spedizione)`: `this.spedizioni.add(spedizione)` + `spedizione.setDestinazione(this)` (FK a `this`)
  - `removeSpedizione(spedizione)`: `this.spedizioni.remove(spedizione)` + `spedizione.setDestinazione(null)` (FK a `null`)
  - `setSpedizioni`: `this.spedizioni.clear()` + `if (spedizioni != null)` + for-each che chiama `addSpedizione`

---

### 2) DAO

- `DestinazioneDao`: `@Repository` + `extends JpaRepository<Destinazione, Integer>`
- `SpedizioniDao`: `@Repository` + `extends JpaRepository<Spedizione, Integer>`
- nessun DAO per `Collo`: si gestisce con cascade da `Spedizione`

---

### 3) DTO

#### `ColloDTO`

- copia i parametri dell'entity tranne la FK
- sostituisci la FK con `Integer spedizione_id`
- getter e setter
- SOLO costruttore vuoto

#### `SpedizioneDto`

- copia i parametri dell'entity (`id`, `stato`)
- FK `destinazione` → `Integer destinazione_id`
- lista `List<Collo>` → `List<ColloDTO> colli = new ArrayList<>()`
- getter e setter
- SOLO costruttore vuoto

#### `DestinazioneDTO`

- copia i parametri dell'entity (`id`, `denominazione`)
- lista `List<Spedizione>` → `List<SpedizioneDto> spedizioni = new ArrayList<>()`
- getter e setter
- SOLO costruttore vuoto

#### DTO di riepilogo

- `RiepilogoSpedizioneDTO`: `Integer id`, `Integer numeroColli`, `Integer pesoTotaleGr`
  - costruttore vuoto + all-args
- `RiepilogoDestinazioneDTO`: `String denominazione`, `Integer numeroSpedizioniChiuse`, `Integer pesoTotale`
  - costruttore vuoto + all-args

---

### 4) Mapper

#### `ColloMapper`

**ToEntity**
- prende `ColloDTO` + `Spedizione` (entity padre)
- crea un nuovo `Collo` e lancia i setter (id escluso): `descrizione`, `pesoGr` + `setSpedizione(spedizione)`

**ToDto**
- prende solo `Collo`
- crea un nuovo `ColloDTO` e lancia i setter (id incluso) + `spedizione_id = collo.getSpedizione().getId()`

#### `SpedizioneMapper`

**ToEntity**
- prende `SpedizioneDto` + `Destinazione` (entity padre)
- crea una nuova `Spedizione` e lancia i setter (id escluso): `stato` + `setDestinazione(destinazione)`
- `for` su `dto.getColli()` che chiama `addCollo(ColloMapper.toEntity(colloDto, spedizione))`

**ToDto**
- prende solo `Spedizione`
- crea un nuovo `SpedizioneDto` e lancia i setter (id incluso) + `destinazione_id = spedizione.getDestinazione().getId()`
- `colli` con `stream().map(ColloMapper::toDto).toList()`

#### `DestinazioneMapper`

**ToEntity**
- prende solo `DestinazioneDTO`
- crea una nuova `Destinazione` e lancia i setter (id escluso): `denominazione`
- `for` su `dto.getSpedizioni()` che chiama `addSpedizione(SpedizioneMapper.toEntity(spedizioneDto, destinazione))`

**ToDto**
- prende solo `Destinazione`
- crea un nuovo `DestinazioneDTO` e lancia i setter (id incluso) + `spedizioni` con `stream().map(SpedizioneMapper::toDto).toList()`

---

### 5) Service

#### `DestinazioneService`

- `List<RiepilogoDestinazioneDTO> riepilogo()`

#### `SpedizioneService`

- `SpedizioneDto registra(Integer destinazione_id)`
- `SpedizioneDto AggiungiCollo(Integer spedizione_id, String descrizione, Integer pesoGr)`
- `RiepilogoSpedizioneDTO riepilogo(Integer spedizione_id)`
- `SpedizioneDto chiudi(Integer spedizione_id, String stato)`
- `SpedizioneDto elimina(Integer spedizione_id)`

#### Regole comuni agli Impl

- `@Service` + `@Transactional` sulla classe (`jakarta.transaction.Transactional`)
- `@Autowired` sui repository (`DestinazioneDao`, `SpedizioniDao`)
- helper privati `trovaDestinazione(Integer id)` e `trovaSpedizione(Integer id)`:
  - `findById(id).orElse(null)` + se è `null` lancia `OggettoNonEsistenteException` (404)
  - `trovaSpedizione`: errore anche se `spedizione.getDestinazione() == null`
- stati **sempre minuscoli**: `"aperta"`, `"chiusa"`
- confronti tra stringhe con `"costante".equals(campo)`, **mai** `==`/`!=` (confrontano i riferimenti)

#### `DestinazioneServiceImpl`

**riepilogo()**
- delega alla query nativa del DAO: `destinazioneRepository.riepilogoSpedizioni()`

#### `SpedizioneServiceImpl`

**registra(Integer destinazione_id)**
- `trovaDestinazione(destinazione_id)` → 404 se non esiste
- crea una `Spedizione` con `stato = "aperta"` e `destinazione` trovata (`SpedizioneMapper.toEntity` da un `SpedizioneDto` con `destinazione_id`)
- `spedizioneRepository.save(...)` → `SpedizioneMapper.toDto(...)` (id generato dal DB)

**AggiungiCollo(Integer spedizione_id, String descrizione, Integer pesoGr)**
- `trovaSpedizione(spedizione_id)`
- se stato ≠ `"aperta"` → `AzioneNonValidaException` (409)
- se `pesoGr` è `null` o `<= 0` → `OggettoNonValidoException` (400)
- crea `Collo` con `descrizione`, `pesoGr` e `spedizione.addCollo(collo)` (FK impostata dall'entity)
- `spedizioneRepository.save(spedizione)` (cascade salva il collo e genera il suo id) → `SpedizioneMapper.toDto`
- `descrizione` e `pesoGr` arrivano dal body (`ColloDTO`), `spedizione_id` dal path

**riepilogo(Integer spedizione_id)**
- `trovaSpedizione(spedizione_id)`
- `RiepilogoSpedizioneDTO` con: `id`, `numeroColli = spedizione.getColli().size()`, `pesoTotaleGr = spedizione.getColli().stream().mapToInt(Collo::getPesoGr).sum()`
- spedizione vuota → conteggio e peso a 0 (nessun errore)

**chiudi(Integer spedizione_id, String stato)**
- ammesso solo `stato = "chiusa"` → altrimenti `OggettoNonValidoException` (400)
- `trovaSpedizione(spedizione_id)`
- se `spedizione.getColli().isEmpty()` → `AzioneNonValidaException` (409)
- se è già `"chiusa"` → **ritorna il dto senza errore** (da specifica)
- altrimenti `setStato("chiusa")`, `save`, ritorna `SpedizioneMapper.toDto`

**elimina(Integer spedizione_id)**
- `trovaSpedizione(spedizione_id)`
- se è `"chiusa"` → `AzioneNonValidaException` (409)
- crea il dto **prima** di `delete` (il `delete` ritorna `void`)
- `spedizioneRepository.delete(spedizione)` (cascade elimina anche i colli)
- ritorna il dto

---

### 6) Controller

#### `SpedizioniController`

- `@RestController` + `@RequestMapping("/spedizioni")`
- `@Autowired` su `SpedizioneService`
- path con `@PathVariable`, body con `@RequestBody`, valori singoli con `@RequestParam`

| Metodo | Path | Ingresso | Risposta |
|---|---|---|---|
| POST | `/spedizioni` | query param `destinazione_id` (`@RequestParam`) | `status(CREATED)` + `SpedizioneDto` |
| POST | `/spedizioni/{id}/colli` | path `id` + body `ColloDTO` (descrizione, pesoGr) | `status(CREATED)` + `SpedizioneDto` |
| GET | `/spedizioni/{id}/riepilogo` | path `id` | `ok` + `RiepilogoSpedizioneDTO` |
| PATCH | `/spedizioni/{id}` | path `id` + body `SpedizioneDto` (legge `stato`) | `ok` + `SpedizioneDto` |
| DELETE | `/spedizioni/{id}` | path `id` | `noContent().build()` (dopo `service.elimina(id)`) |

#### `DestinazioniController`

- `@RestController` + `@RequestMapping("/destinazioni")` (minuscolo, non `/Destinazione`)
- `@Autowired` su `DestinazioneService`
- `GET /destinazioni/riepilogo-spedizioni` → `ok(service.riepilogo())`

**Da aggiungere (da specifica)**: `GET /spedizioni?stato=...` → elenco con filtro facoltativo (`aperta`/`chiusa`), ordinato per id crescente; richiede metodo nel service (`findAll()` + `stream` con filtro) e `@RequestParam(required = false)` nel controller.

---

### 7) Exception

- 3 eccezioni dedicate in `exception`, tutte `extends RuntimeException`, `serialVersionUID = 1L`, costruttore `(String message)` → `super(message)`:
  - `OggettoNonEsistenteException` → **404 NOT_FOUND**
  - `OggettoNonValidoException` → **400 BAD_REQUEST**
  - `AzioneNonValidaException` → **409 CONFLICT**
- `ErroreDTO` in `dto`: campo `String message`, costruttore vuoto + `(String message)`, getter/setter
- `GlobalExceptionHandler` in `exception`: `@RestControllerAdvice`, un metodo per eccezione con `@ExceptionHandler(<Eccezione>.class)` che ritorna `ResponseEntity.status(HttpStatus.<STATO>).body(new ErroreDTO(ex.getMessage()))`

| Codice | `HttpStatus` | Eccezione | Quando |
|---|---|---|---|
| 404 | `NOT_FOUND` | `OggettoNonEsistenteException` | destinazione o spedizione non trovata (`trova*`) |
| 400 | `BAD_REQUEST` | `OggettoNonValidoException` | stato non ammesso, peso assente o ≤ 0 |
| 409 | `CONFLICT` | `AzioneNonValidaException` | chiudere spedizione senza colli, aggiungere colli a spedizione chiusa, eliminare spedizione chiusa |

- nel service si lanciano **solo** queste eccezioni dedicate (niente `RuntimeException` generiche)

---

### 8) Query nativa: riepilogo spedizioni chiuse per destinazione

`DestinazioneDao.riepilogoSpedizioni()`: `@Query(value = ..., nativeQuery = true)` → `List<RiepilogoDestinazioneDTO>`

- da SQL: `destinazione d` → `JOIN spedizione s` su `destinazione_id` → `JOIN collo c` su `spedizione_id`
- `WHERE s.stato = 'chiusa'` (minuscolo, come nel DB)
- `GROUP BY d.id, d.denominazione` (destinazioni senza chiuse escluse dal join + filtro)
- `COUNT(DISTINCT s.id)` per il numero di spedizioni chiuse: senza `DISTINCT` il join coi colli moltiplica il conteggio
- `SUM(c.peso_gr)` per il peso totale
- `ORDER BY` peso totale decrescente, poi denominazione crescente
- la projection a DTO è **posizionale**: l'ordine delle colonne deve combaciare col costruttore `(String denominazione, Integer numeroSpedizioniChiuse, Integer pesoTotale)`
- **trappola tipi**: in Postgres `COUNT` e `SUM(integer)` tornano `bigint` (`Long`) → serve `CAST(... AS integer)` sulle colonne, altrimenti a runtime `IllegalStateException: Cannot find compatible constructor for DTO projection`
- **trappola nomi**: colonna `peso_gr` (da `pesoGr` con naming snake_case), FK `destinazione_id`/`spedizione_id` (dichiarate in `@JoinColumn`)
- alias quotati `AS "numeroSpedizioniChiuse"`, `AS "pesoTotale"`: Postgres abbassa gli identificatori non quotati; `ORDER BY "pesoTotale"` usa l'alias quotato

---

### Check finale (prima di consegnare)

- `SpedizioneServiceImpl`: `@Service` + `@Transactional` presenti
- `registra`: valida la destinazione (`trovaDestinazione`) e fa `save`
- `AggiungiCollo`: controlla `"aperta".equals(stato)` (non `!=`) e fa `save` per generare l'id del collo
- `chiudi`: confronto con `.equals`, già chiusa → ritorna il dto (non lancia), `save` dopo `setStato`
- `elimina`: 409 se chiusa, dto creato prima del `delete`
- query nativa: `CAST(... AS integer)` su `COUNT` e `SUM`
- `GET /spedizioni?stato=...` presente se richiesto dalla specifica
