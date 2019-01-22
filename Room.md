Una ```Room``` altro non è che una partita: è formata da dei giocatori che rispondono a vari quiz (il numero ora è fissato a 10). 

***

I principali attributi di una ```Room``` sono: 
* ```CAPACITY``` -> Costante che identifica la capacità della stanza, cioè il numero massimo di giocatori che possono giocare la stessa partita. 
* ```PREPARATION_TIME``` -> Costante che identifica il tempo che intercorre fra la creazione della ```Room``` e l'inizio della partita
* ```ANSWER_TIME``` -> Costante che identifica il tempo a disposizione per rispondere al quiz attuale
* ```players[]``` -> Oggetti [```Player```](https://github.com/imaprincess/Dictio/wiki/Player) attualmente presenti nella stanza
* ```quizzes[]``` -> Quiz proposti nella stanza
* ```code``` -> Identifica univocamente la stanza, utilizzato per l'accesso. 


***

I principali metodi di una ```Room``` sono: 
* ```createQuiz()``` -> Utilizza l'API Random Words per recuperare quattro parole random, l'API Oxford Dictionary per recuperare la definizione di uno dei vocaboli, dopodiché costruisce il quiz e lo invia ai client. 
* ```join(player)``` -> Aggiunge un player alla stanza, se possibile
* ```handleTime(timerInterval, countdownSeconds, f)``` -> Gestisce il tempo, in particolare esegue la funzione ```f``` allo scadere del ```countdownSeconds```. ```timerInterval``` identifica la precisione del timer in ms, cioé il minimo intervallo di tempo rilevabile (solitamente è pari a 1000 ms). 
* ```isFull()``` -> Restituisce ```true``` se la stanza è piena, altrimenti ```false```.
* ```closeRoom()``` -> Chiude la stanza. 
* ```createCode()``` -> Crea il codice univoco della stanza, prendendo 5 caratteri casuali da un insieme di lettere maiuscole e minuscole (per evitare confusione, alcune non vengono usate). 