# Insert - destinazioni iniziali

Dati da pagina 3 del progetto (`Progetto Spring_Spedizioni.pptx`): 3 destinazioni iniziali (Roma, Firenze, Bologna).

Da eseguire su PostgreSQL (db `spedizioni`) dopo la creazione delle tabelle da parte di Hibernate.

```sql
INSERT INTO destinazione (denominazione) VALUES ('Roma');
INSERT INTO destinazione (denominazione) VALUES ('Firenze');
INSERT INTO destinazione (denominazione) VALUES ('Bologna');
```

L'`id` non si specifica: è generato dal DB (`@GeneratedValue(strategy = GenerationType.IDENTITY)`).
