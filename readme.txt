=== ilGhera Danea Importer for WooCommerce ===
Contributors: ghera74
Tags: Fattura elettronica, Danea Easyfatt, gestionale, prodotti, sincronizzazione
Version: 1.4.14
Stable tag: 1.4.14
Requires at least: 6.0
Tested up to: 7.2
WC tested up to: 11.4.1
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Importa e sincronizza clienti e fornitori di Danea Easyfatt con il tuo negozio WooCommerce. La versione Premium gestisce anche prodotti e ordini.


== Description ==

Se hai creato il tuo negozio online con WooCommerce e usi Danea Easyfatt come gestionale, il plugin ilGhera Danea Importer for WooCommerce fa per te.
Con questa versione free puoi importare clienti e fornitori; con la versione Premium puoi importare anche prodotti e ordini.


ALCUNI STRUMENTI DISPONIBILI:

* Importa i clienti
* L'importazione di clienti e fornitori ora gestisce i campi fiscali provenienti dal plugin Exporter.
* (Premium) Evita l'aggiornamento del nome del prodotto con un'opzione dedicata
* (Premium) Evita l'aggiornamento dell'URL del prodotto con un'opzione dedicata
* (Premium) Importa il Produttore da Danea e lo aggiunge al prodotto come attributo
* (Premium) Opzione per mostrare o meno il Produttore sul sito
* (Premium) Importa i campi personalizzati di Danea e li aggiunge al prodotto come attributi
* (Premium) Assegna un nome ai campi personalizzati provenienti da Danea
* (Premium) Opzione per mostrare o meno i campi personalizzati sul sito

https://youtu.be/LZ6urO531OE


== Installation ==

Per installare **ilGhera Danea Importer for WooCommerce** puoi seguire due strade, a seconda che lo installi direttamente dalla bacheca di WordPress o tramite download manuale:

#### 1. Installazione dalla bacheca di WordPress (metodo consigliato)

    1.  Dalla bacheca di WordPress vai su Plugin > Aggiungi nuovo.
    2.  Cerca "ilGhera Danea Importer for WooCommerce".
    3.  Fai clic su «Installa ora» e poi su «Attiva».

#### 2. Installazione manuale da WordPress.org (via FTP/SFTP)

    1.  Scarica da WordPress.org il file zip di ilGhera Danea Importer for WooCommerce.
    2.  Estrai il file sul tuo computer.
    3.  Con il tuo client FTP/SFTP preferito carica la cartella `woocommerce-importer-for-danea` (quella appena estratta) nella directory `/wp-content/plugins/` del tuo server.
    4.  Al termine del caricamento vai alla pagina Plugin della bacheca di WordPress.
    5.  Individua "ilGhera Danea Importer for WooCommerce" e fai clic su «Attiva».

Una volta attivato, trovi le opzioni del plugin in WordPress in **WooCommerce > Danea Importer for WC**.


== Screenshots ==

1. Scegli il ruolo utente e importa l'elenco dei fornitori da Danea Easyfatt
2. Importazione prodotti - Impostazioni generali
3. Importazione prodotti - Campi personalizzati
4. Importazione prodotti - Remoto
5. Importazione prodotti - File
6. Scegli il ruolo utente e importa l'elenco dei clienti da Danea Easyfatt
7. Importazione ordini in WooCommerce
8. Supporto a WooCommerce Role Based Price


== Changelog ==

= 1.4.14 =
Data di rilascio: 24 Dicembre, 2026

* Compatibilità: WooCommerce 11.4.1


= 1.4.13 =
Data di rilascio: 17 Dicembre, 2026

* Correzione bug: importazione e invio da Danea di nuovo funzionanti sui siti WordPress installati su Windows


= 1.4.12 =
Data di rilascio: 10 Dicembre, 2026

* Compatibilità: WordPress 7.2


= 1.4.11 =
Data di rilascio: 26 Novembre, 2026

* Compatibilità: WooCommerce 11.3.1
* Correzione bug: link al premium nella lingua dell'utente, con tracciamento


= 1.4.10 =
Data di rilascio: 12 Novembre, 2026

* Compatibilità: WooCommerce 11.3.0


= 1.4.9 =
Data di rilascio: 5 Novembre, 2026

* Compatibilità: WooCommerce 11.2.2


= 1.4.8 =
Data di rilascio: 15 Ottobre, 2026

* Compatibilità: WooCommerce 11.2.1
* Correzione bug: la versione free si disattiva se la Premium è già attiva


= 1.4.7 =
Data di rilascio: 8 Ottobre, 2026

* Compatibilità: WooCommerce 11.2.0


= 1.4.6 =
Data di rilascio: 24 Settembre, 2026

* Compatibilità: WooCommerce 11.1.2
* Correzione bug: delete_orphan_sku pulisce anche wc_product_meta_lookup
* Refactor: rimossa l'opzione "Deleted products", inerte


= 1.4.5 =
Data di rilascio: 10 Settembre, 2026

* Compatibilità: WooCommerce 11.1.0


= 1.4.4 =
Data di rilascio: 20 Agosto, 2026

* Compatibilità: WordPress 7.1


= 1.4.3 =
Data di rilascio: 14 Agosto, 2026

* Miglioramento: supporto variazioni prodotto nell'importazione ordini
* Miglioramento: aggiungi opzione per importare codice EAN da Danea
* Correzione bug: usa totali Danea per evitare differenze di arrotondamento
* Correzione bug: correggi calcolo IVA per importazione ordini da file XML
* Miglioramento: aggiungi calcolo tasse e controlli per codice fiscale e P.IVA
* Correzione bug: rimuovi logica duplicata per nome e cognome
* Correzione bug: gestisci codice fiscale come stringa e restituisci null
* Refactor: passa contatori per riferimento in import_single_order e add_order_item
* Miglioramento: migliora gestione utenti e nomi nell'importazione ordini
* Miglioramento: aggiungi logging per upload e creazione attachment
* Refactor: migliora ricerca e logging per immagini duplicate


= 1.4.2 =
Data di rilascio: 8 Marzo, 2026

* Miglioramento: (Premium) Nuova opzione per importare da Danea il codice a barre EAN/GTIN (solo codici numerici validi).
* Miglioramento: (Premium) L'importazione ordini ora gestisce le variazioni prodotto (taglia/colore).
* Miglioramento: (Premium) Creazione automatica di prodotti variabili con variazioni durante l'importazione ordini.
* Miglioramento: (Premium) Il calcolo delle tasse nell'importazione ordini ora usa i totali di Danea per evitare differenze di arrotondamento.
* Miglioramento: supporto a WordPress 6.9  
* Miglioramento: supporto a WooCommerce 10  
* Aggiornamento: (Premium) libreria ilghera-notice alla v1.2.0.
* Aggiornamento: (Premium) Plugin Update Checker.
* Aggiornamento: traduzioni.


= 1.4.1 =
Data di rilascio: 29 Settembre, 2025

* Miglioramento: nome del plugin aggiornato
* Miglioramento: nuove immagini per il plugin
* Miglioramento: supporto a WooCommerce 10

= 1.4.0 =
Data di rilascio: 13 Giugno, 2025

* Miglioramento: Aggiunta piena compatibilità con WooCommerce High-Performance Order Storage (HPOS) per una migliore gestione degli ordini e una maggiore efficienza del database.
* Miglioramento: Ottimizzate prestazioni e stabilità di caricamento del plugin, affinando i tempi di istanziazione delle classi per un avvio più fluido.
* Miglioramento: (Premium) Introdotte opzioni complete per la pulizia delle attività di Action Scheduler, che permettono agli amministratori di definire i giorni di conservazione per le attività completate, fallite e annullate, migliorando l'igiene del database.
* Miglioramento: (Premium) Implementati i metodi CRUD (Create, Read, Update, Delete) per prodotti e ordini, offrendo una gestione dei dati più solida ed efficiente.
* Miglioramento: (Premium) Migliorata la sincronizzazione degli attributi prodotto: se un attributo viene rimosso in Danea, il plugin ora elimina automaticamente le variazioni prodotto WooCommerce dipendenti durante la sincronizzazione, garantendo la coerenza dei dati.
* Miglioramento: (Premium) Per l'importazione dei prodotti da CSV ora viene usato Action Scheduler, con un significativo miglioramento delle prestazioni che consente di importare senza problemi migliaia di prodotti.
* Miglioramento: (Premium) Migliorata la sincronizzazione delle immagini prodotto, per una gestione più affidabile ed efficiente delle immagini durante importazioni e aggiornamenti.
* Miglioramento: Adeguato agli WordPress Coding Standards, per migliorare qualità del codice, leggibilità e manutenibilità futura.
* Miglioramento: (Premium) Migliore gestione dei campi personalizzati: implementata una logica solida per i campi personalizzati di Danea Easyfatt (CustomField1-4).
* Miglioramento: (Premium) Aggiunta condizionale dei tag: i tag prodotto vengono ora svuotati prima dell'importazione, a meno che almeno un campo personalizzato configurato come 'tag' non abbia l'opzione 'append' esplicitamente attiva. Così i tag esistenti restano sotto controllo preciso.
* Miglioramento: (Premium) Salvataggio ottimizzato: attributi e tag prodotto vengono ora salvati una sola volta alla fine del metodo `danea_custom_fields`, migliorando prestazioni e coerenza dei dati.
* Miglioramento: (Premium) Log dettagliato della sincronizzazione: aggiunte informazioni complete sul processo di sincronizzazione nel log del plugin, per un monitoraggio e una risoluzione dei problemi migliori.
* Miglioramento: (Premium) Barra di avanzamento: la barra ora riflette con precisione l'avanzamento della cancellazione dei prodotti durante la sincronizzazione, offrendo una visione più chiara del processo di importazione.
* Aggiornamento: (Premium) Action Scheduler
* Aggiornamento: (Premium) Plugin Update Checker
* Aggiornamento: traduzioni

= 1.3.2 =
Data di rilascio: 7 Ottobre, 2024

* Miglioramento: nome del plugin aggiornato
* Miglioramento: nuove immagini per il plugin
* Miglioramento: supporto a WordPress 6.6
* Miglioramento: supporto a WooCommerce 9.3.3


= 1.3.1 =
Data di rilascio: 18 Settembre, 2023

* Miglioramento: (Premium) Barra di avanzamento nell'importazione prodotti
* Miglioramento: sistema di traduzioni di WordPress
* Aggiornamento: (Premium) Action Scheduler
* Aggiornamento: (Premium) Plugin Update Checker
* Aggiornamento: (Premium) avviso di amministrazione ilGhera
* Aggiornamento: traduzioni
* Correzione bug: caratteri non codificati nella pagina delle opzioni del plugin
* Correzione bug: (Premium) caratteri non codificati nel messaggio d'errore di Danea
* Correzione bug: (Premium) nuovi attributi prodotto non creati durante l'importazione


= 1.3.0 =
Data di rilascio: 1 Agosto, 2023

* Miglioramento: (Premium) campo Note di Danea come descrizione breve del prodotto
* Miglioramento: (Premium) importa i campi personalizzati di Danea come tag prodotto
* Miglioramento: (Premium) separa con le virgole i valori dei campi personalizzati di Danea e crea tag/attributi
* Miglioramento: (Premium) opzione per aggiungere i tag durante l'importazione dei campi personalizzati di Danea
* Miglioramento: interfaccia utente migliorata
* Miglioramento: WordPress Coding Standard
* Miglioramento: (Premium) più dettagli nel file di log nel caso di prodotti/variazioni non importati/aggiornati
* Aggiornamento: (Premium) Action Scheduler
* Aggiornamento: (Premium) Plugin Update Checker
* Aggiornamento: traduzioni
* Correzione bug: (Premium) etichetta personalizzata non assegnata ai campi personalizzati di Danea importati


= 1.2.1 =
Data di rilascio: 16 Marzo, 2023

* Aggiornamento: (Premium) Action Scheduler
* Aggiornamento: (Premium) Plugin Update Checker
* Aggiornamento: (Premium) avviso di licenza
* Correzione bug: errore nell'importazione degli utenti da file CSV con contenuti su più righe


= 1.2.0 =
Data di rilascio: 7 Ottobre, 2021

* Miglioramento: sostituisci tutti i prodotti WooCommerce in caso di aggiornamento completo da Danea Easyfatt
* Miglioramento: il contenuto del campo «Note» di Danea può ora essere usato al posto di «Descrizione HTML» se manca
* Correzione bug: caratteri speciali non consentiti nel titolo del prodotto.


= 1.1.3 =
Data di rilascio: 5 Marzo, 2021

* Miglioramento: (Premium) importa e mostra sul sito il nome del fornitore
* Miglioramento: (Premium) importa e mostra sul sito il codice prodotto del fornitore
* Correzione bug: (Premium) importazione di prodotti variabili senza SKU via CSV
* Correzione bug: (Premium) nessun aggiornamento delle variazioni basate su attributi personalizzati importati in precedenza via CSV


= 1.1.2 =
Data di rilascio: 10 Febbraio, 2021

* Miglioramento: (Premium) escludi dall'importazione i nuovi prodotti non a magazzino
* Miglioramento: (Premium) escludi i prezzi delle variazioni dall'aggiornamento prodotti


= 1.1.1 =
Data di rilascio: 19 Aprile, 2020

* Miglioramento: (Premium) per sincronizzare i prodotti ora viene usata la libreria Action Scheduler
* Miglioramento: (Premium) escludi l'URL del prodotto dagli aggiornamenti


= 1.1.0 =
Data di rilascio: 5 Febbraio, 2020

* Miglioramento: importa i clienti
* Miglioramento: l'importazione di clienti e fornitori ora gestisce i campi fiscali provenienti dal plugin Exporter.
* Miglioramento: nuovo sottomenu per i prodotti, per una navigazione migliore
* Miglioramento: (Premium) evita l'aggiornamento del nome del prodotto con un'opzione dedicata
* Miglioramento: (Premium) importa il Produttore da Danea e lo aggiunge al prodotto come attributo
* Miglioramento: (Premium) opzione per mostrare o meno il Produttore sul sito
* Miglioramento: (Premium) importa i campi personalizzati di Danea e li aggiunge al prodotto come attributi
* Miglioramento: (Premium) assegna un nome ai campi personalizzati provenienti da Danea
* Miglioramento: (Premium) opzione per mostrare o meno i campi personalizzati sul sito


= 1.0.0 =
Data di rilascio: 24 Gennaio, 2018

* Miglioramento: aggiorna gli utenti importati se sono già presenti.
* Miglioramento: (Premium) classi di tassa di Danea importate durante la sincronizzazione.
* Miglioramento: (Premium) scegli quale elenco del menu Danea usare per il prezzo normale di WooCommerce, e un secondo per il prezzo di vendita.
* Miglioramento: (Premium) importa da Danea il peso e le dimensioni del prodotto, lordi o netti.
* Miglioramento: (Premium) usa una parte della descrizione prodotto di Danea come descrizione breve in WooCommerce.
* Miglioramento: (Premium) escludi la descrizione prodotto nelle sincronizzazioni di aggiornamento.
* Miglioramento: (Premium) i nuovi prodotti importati possono ora essere pubblicati direttamente.
* Miglioramento: (Premium) nuovo Plugin Update Checker.
* Correzione bug: avvisi PHP


= 0.9.4 =
Data di rilascio: 11 Aprile, 2016

* Miglioramento: ora il gestore del negozio può modificare le opzioni del plugin.
* Miglioramento: navigazione tra le schede migliorata.
* Miglioramento: (Premium) ora puoi importare/aggiornare i prodotti direttamente da Danea (Ctrl+P)
* Miglioramento: (Premium) taglie e colori di Danea vengono ora importati come variazioni WooCommerce.
* Miglioramento: (Premium) scegli se importare anche le immagini dei prodotti.
* Miglioramento: (Premium) le variazioni WooCommerce esportate in precedenza vengono ora importate collegate correttamente al prodotto principale.
* Miglioramento: (Premium) ora vengono importate anche le sottocategorie.
* Miglioramento: (Premium) usare il fornitore come autore del post è ora un'opzione.


= 0.9.1 =
Data di rilascio: 6 Novembre, 2016

* Miglioramento: se è presente il campo Company, il nome viene spostato in referente.
* Miglioramento: aggiunto l'indirizzo di spedizione.
* Miglioramento: i campi Codice fiscale e P.IVA vengono ora riconosciuti in base al plugin specifico installato.


= 0.9.0 =
Data di rilascio: 10 Ottobre, 2016

* Prima versione
