# Le componenti principali di una Single Page Application

Una **Single Page Application (SPA)** è un'applicazione web composta da una sola pagina: il contenuto viene aggiornato senza ricaricare il sito. La pagina è organizzata in componenti principali, ognuna con un ruolo preciso.

## Prototipo di pagina

```text
+------------------------------------------------------------------+
| HEADER                                                           |
| [Logo] Nome sito        [ Ricerca... ]     Profilo   Carrello   |
+------------------------------------------------------------------+
| NAVBAR                                                           |
| Home | Prodotti | Chi siamo | Contatti |  
|
-+                                               
+------------------------------------------------------------------+
| CONTENUTO PRINCIPALE                                             |
|                                                                  |
| +-------------------------------+    +-------------------------+ |
| | FILTRI / RICERCA              |    | SIDEBAR                 | |
| | Categoria [ v ]               |    | - Filtri                | |
| | Prezzo    [   ]               |    | - Suggerimenti          | |
| | [ Applica ]                   |    | - Menu sezione          | |
| +-------------------------------+    +-------------------------+ |
|                                                                  |
| +-------------+  +-------------+  +-------------+                |
| | CARD        |  | CARD        |  | CARD        |                |
| | [immagine]  |  | [immagine]  |  | [immagine]  |                |
| | Titolo      |  | Titolo      |  | Titolo      |                |
| | Testo       |  | Testo       |  | Testo       |                |
| | [ Apri ]    |  | [ Apri ]    |  | [ Apri ]    |                |
| +-------------+  +-------------+  +-------------+                |
|                                                                  |
| +--------------------------------------------------------------+ |
| | FORM                                                         | |
| | Etichetta [ campo input ]                                    | |
| | Etichetta [ campo input ]                                    | |
| | Messaggio di errore                                          | |
| | [ Salva ]  [ Annulla ]                                       | |
| +--------------------------------------------------------------+ |
|                                                                  |
| +--------------------------------------------------------------+ |
| | MODALE (finestra sopra la pagina)                            | |
| | Conferma                                                     | |
| | Sei sicuro di voler procedere?                               | |
| | [ Annulla ]  [ Conferma ]                                    | |
| +--------------------------------------------------------------+ |
+------------------------------------------------------------------+
| FOOTER                                                           |
| Link utili | Contatti | Social | Privacy | Copyright             |
+------------------------------------------------------------------+
```

## Header
L'**header** è la fascia in alto della pagina. Contiene l'identità del sito (logo e nome) e gli elementi di accesso rapido come la barra di ricerca, il profilo utente, il carrello o il pulsante di login. Serve a far capire subito all'utente dove si trova e a offrirgli le azioni principali.

## Navbar
La **navbar** è il menu di navigazione: un elenco di link verso le sezioni o le pagine principali dell'applicazione. Serve a spostarsi velocemente tra le aree del sito, evidenziando la voce della pagina corrente. Su schermi piccoli diventa un menu a scomparsa.

## Contenuto principale (Main)
Il **contenuto principale** è la parte centrale della pagina, dove si trovano le informazioni vere e proprie: elenchi, griglie di card, tabelle o il dettaglio di un elemento. Serve a mostrare i dati e a permettere all'utente di consultarli; può includere filtri e ricerca per restringere i risultati.

## Card
Una **card** è un piccolo riquadro che rappresenta un singolo elemento (un prodotto, un articolo, un utente). Raccoglie in modo compatto le informazioni più importanti e un eventuale pulsante di azione. Serve a mostrare molti elementi in modo ordinato e facilmente scorribile.

## Form
Il **form** è l'area dedicata all'inserimento di dati: login, registrazione, contatto, ricerca o modifica di un elemento. Contiene etichette, campi di input, messaggi di errore e un pulsante di invio. Serve a raccogliere informazioni dall'utente in modo controllato e valido.

## Sidebar
La **sidebar** è una colonna laterale con contenuti secondari, come filtri, menu di sezione, suggerimenti o statistiche. Serve a offrire funzioni di supporto senza togliere spazio al contenuto principale. Su mobile può collocarsi sotto il contenuto.

## Modale
La **modale** è una finestra che compare sopra la pagina per richiedere una conferma o svolgere un'azione rapida. Serve a concentrare l'attenzione dell'utente su una decisione (per esempio "Vuoi davvero eliminare?") senza cambiare pagina.

## Footer
Il **footer** è la fascia finale della pagina. Contiene link utili, contatti, social, informativa privacy e copyright. Serve a chiudere la pagina e offrire informazioni aggiuntive e di servizio.
