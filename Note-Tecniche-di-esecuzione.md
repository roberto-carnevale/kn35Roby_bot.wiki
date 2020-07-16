Come funziona il codice di processamento dei dati in arrivo?

Le API di Telegram sono [qua](https://core.telegram.org/bots/api/).

## Le fasi di creazione della risposta

### Creazione degli oggetti
Crea tutti gli oggetti Bot, CommandBus e lo SpreadData. I primi due sono quelli di base, mentre SpreadData registra i dati dei sottoscrittori.

### Bus.on callback
Per ogni comando viene registrata una _callback_ che viene invocata dalla espressione regolare.
Ogni funzione _lambda_ contiene tutte le istruzioni per la gestione del comando. Tutti i comandi vengono registrati nella lista <code>Bus.commands</code>

### Bot.register call
La chiamata al metodo del Bot registra il gestore dei messaggi . Possono essere inseriti diversi gestori dei comandi o di testi anche in dipendenza dallo stato interno del Bot.

### Bot.process call
La chiamata Bot.process processa tutti i gestori dei comandi, invocandoli in sequenza. Ogni gestore ritorn un boolano che dice se il gestore di comandi è in grado o meno di gestire la stringa. Questo avviene alla chiamata del metodo _condition_ della classe CommandBus e di qualsiasi altro _hHandler_ si voglia definire che risponda all'interfaccia. Se la risposta alla condizione è positiva il gestore processa l'evento attraverso il metodo _handle_.

### Bus.handle
Questa funzione passa in rassegna tutti i comandi registrati in <code>Bus.commands</code>. Se un comando viene riconosciuto attraverso l'espressione regolare tra quelle registrate nelle copie chiave/valore, la relativa funzione _lambda_ viene invocata.



