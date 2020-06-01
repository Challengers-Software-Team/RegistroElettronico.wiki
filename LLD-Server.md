# Low Level Design Server Side

Il server side è composto da :

**Servlet**
**Base di Dati**



## Servlet
 
La nostra servlet gestirà tutto il flusso di richieste in entrata che gestirà tramite la creazione thread leggeri che permetterà lo smistamento delle richieste.
Una volta ricevuta la richiesta la nostra servlet accederà alla base di dati e renderà disponibile il file richiesto presentandolo tramite una pagina JSP che sarebbe una pagina html scritta tramite Java.
 
Funzionamento :
La servlet ad ogni richiesta di accesso contatterà la base di dati per verificare i dati. Se l’utente è autorizzato si crea un nuovo utente attivo, e di conseguenza si crea un nuovo thread tcp che rimanein ascolto del client. Ricevuta la sua richiesta il thread utilizzerà il metodo della classe desiderato dal client.
 La servlet avrà a disposizione queste funzioni :

* Logout (che termina la connessione con il server)
* Aggiunta dati nel database (Solo se dotati dei permessi necessari)
* Richiesta valutazioni  (Invia le valutazioni al client)
* Richiesta dati personali  (Invia dati personali al client)
* Aggiunta valutazioni (Solo da parte degli insegnanti)

Le richieste e l'aggiunta delle valutazioni verranno facilitate tramite l'utilizzo di un interfaccia JSP. 
Questo permetterà all'utente mdedio di eseguire le operazioni senza problemi di comprensione.


## Base di Dati

La nostra base sarà composta da diverse tabelle :

Studente (Id Studente, Username, Password,  DataNascita, Residenza, Nazionalità, 			    ClasseAppartenenza )
Insegnante (Id Insegnante, Username, Password, DataNascita, Residenza, Nazionalita, Classe)

Voti(Voto, DataVoto , MateriaVoto, Descrizione, studente)

Classi (Sezione, NumAula, Piano)

Assenze (Studente, DataAssenza, Giustificazione (Valore (true, false))




Utilizzeremo il protocollo TCP per garantire l’invio sicuro e corretto dei nostri dati. Saranno inoltre protetti tramite algoritmi di crittografia.

