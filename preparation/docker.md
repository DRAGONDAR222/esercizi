# Docker — Schema teorico

## 1. Virtual Machine (VM)
- Creata tramite **virtualizzazione**: più ambienti simulati (server, storage, rete) su un'unica macchina fisica.
- Virtualizza l'**hardware** (hypervisor).
- Ogni VM ha il **proprio OS**, librerie e applicazioni.
- Architettura: `Host hardware + OS → Hypervisor → VM (OS → librerie → app)`.
- **Portabilità**: bassa (dipende da hypervisor/OS sottostante).
- **Efficienza**: minore (overhead di un OS completo per ogni VM; più memoria/storage, avvio più lento).

## 2. Container
- Pacchetto software **leggero, autonomo ed eseguibile** con: codice, runtime, system tools, librerie.
- Isola l'applicazione e le sue dipendenze → stesso comportamento in ogni ambiente.
- Virtualizza l'**OS** tramite **container engine**.
- I container condividono OS e hardware dell'host.
- Architettura: `Host hardware + OS → Container engine → Container (librerie + app)`.

### VM vs Container
| Aspetto | VM | Container |
|---|---|---|
| Cosa virtualizza | Hardware | Sistema operativo |
| OS | Uno per ogni VM | Condiviso dall'host |
| Portabilità | Minore | Alta (platform-independent) |
| Efficienza | Overhead alto (OS completo) | Overhead ridotto (condivide OS host) |
| Isolamento | Forte | Leggero e isolato |

### Benefici dei container
- **Consistency**: tutto impacchettato insieme → elimina il problema "it works on my machine".
- **Isolation**: ambienti isolati, nessuna interferenza tra applicazioni.
- **Fast Deployment**: creazione/avvio in pochi secondi, ideale per scalare rapidamente.

## 3. Docker
- Strumento per **creare e gestire container**.
- Due concetti chiave:
  - **Dockerfile**: insieme di istruzioni per costruire una Docker Image.
  - **Docker Image**: template per creare container; contiene codice, runtime, system tools, librerie e impostazioni.

## 4. Registry e Docker Hub
- **Docker Registry**: strumento per archiviare e distribuire immagini.
- **Docker Hub**: registry pubblico della community (https://hub.docker.com/).
- Reperimento immagine: prima ricerca **locale**, altrimenti **pull** da Docker Hub.

## 5. Comandi Docker

### Esecuzione
```bash
docker run -it <image-name:image-tag> bash
docker run -it <image-name:image-tag> <command>
```

### Ispezione
```bash
docker ps        # container in esecuzione
docker ps -a     # tutti i container (up ed exited)
docker images    # immagini locali
```

### Gestione
```bash
docker stop <container-name>   # ferma un container
docker rm <container-name>     # rimuove un container
docker rmi <image-name:tag>    # rimuove un'immagine
docker build . -t <image-name:tag>   # costruisce l'immagine
```

### Esecuzione su container attivo
```bash
docker exec -it <container-name> <command>
docker exec -it <container-name> bash   # entra nel filesystem del container
```

## 6. Multipli servizi e Docker Compose
- Docker è usato anche per applicazioni complesse con **più container** (un servizio per container).
- Gestire più container a mano non è pratico; inoltre i container comunicano tramite **reti virtualizzate** dedicate (es. app web + database), da creare e configurare.
- **Docker Compose**: strumento per definire ed eseguire applicazioni **multi-container**.
  - Gestisce **services, networks e volumes** in un unico file di configurazione **YAML**.
  - Con **un solo comando** crea e avvia tutti i servizi configurati.

## 7. Riferimenti
- ITS ICT Docker ecosystem: https://github.com/ITS-ICT-Academy/sw_development
