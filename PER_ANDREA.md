VERDETTO: pronto dopo le mie correzioni

**Cosa cambia:** `readme.txt` del plugin gratuito è ora tutto in italiano. Sono tradotte descrizione breve (54 caratteri) e lunga, installazione, didascalie e le 27 versioni del changelog (122 voci). Intestazioni, campi iniziali, numeri di versione, date, indirizzi e nomi tecnici sono invariati. Il commit è un solo `chore:`.

**Cosa ha corretto la revisione:** un refuso («un'avvio» → «un avvio») e due maiuscole fuori posto nelle voci 1.4.0 dopo i due punti. Ho riscontrato io stesso che versioni, voci per versione (122), intestazioni e indirizzi coincidono con l'originale e che non resta nessuna etichetta inglese. È cambiato solo `readme.txt`, quindi non ho eseguito php, build né test.

**Decisione per Andrea:** nessuna sul codice. Basta dire se il readme va bene così per il prossimo rilascio del giovedì.

**Rischi / da sapere:**
- Per «Update» il readme ora usa «Aggiornamento», mentre lo script di rilascio scrive ancora «Update:». Le prossime release potrebbero quindi mescolare le due forme.
- L'avviso «tracciamento» segnalato dai controlli riguarda una riga già in italiano, rimasta identica.
- Nel readme non c'è la sezione Upgrade Notice e non l'ho aggiunta.
- La revisione ha riguardato solo il testo del readme: nessuna logica di prodotto, licenza o pagamento.
