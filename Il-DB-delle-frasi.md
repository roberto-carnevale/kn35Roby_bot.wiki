## Scema di formazione del DB delle frasi
Oltre alla tab **setup** di cui abbiamo già discusso, ogni altra tab contiene le frasi.
Il sistema legge le prime 3 colonne.
Se una cella è vuota la trasforma i 5 spazi.

Ogni gruppo di frasi è divisa da una riga in cui la sola casella della colonna A contiene il carattere **%**. Questo permette di importare i DB di fortune senza alcuna fatica con un banale copia/incolla.

L'ultima riga di ogni tab deve contenere il carattere **%**
La prima frase parte dalla riga 1.

Se rispettate queste regole l'aggiunta di una nuova tab (vassoio, come chiamato dal bot) è immediato aggiungendo nella tab **setup** la riga appropriata

<font style="color:red">Caveat</font>
Ad oggi gestisce al massimo 8 DB, al raggiunto del 9 DB va modificato il codice per estrarre 2 digit dalla casella **A1** del tab **setup**
