Come funziona il codice di processamento dei dati in arrivo?

Le API di Telegram sono [qua](https://core.telegram.org/bots/api/).

## Le fasi di creazione della risposta

### Creazione degli oggetti

Crea tutti gli oggetti Bot, CommandBus e lo SpreadData. I primi due sono quelli di base, mentre SpreadData registra i dati dei sottoscrittori.

### Bus On callback
