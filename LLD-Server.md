# Low Level Design Server Side

Il server side è composto da :

**Servlet**
**Base di Dati**



## Servlet
 
La nostra Servlet si occuperà della gestione di tutto il flusso di richieste in entrata, che verranno gestite tramite la creazione Thread leggeri che permetteranno lo smistamento delle richieste.
Una volta ricevuta la richiesta la nostra Servlet accederà alla base di dati e renderà disponibile il file richiesto presentandolo tramite una pagina JSP che sarebbe una pagina html scritta tramite Java.
 
Funzionamento :
La Servlet ad ogni richiesta di accesso contatterà la base di dati per verificare i dati. Se l’utente è autorizzato si crea un nuovo utente attivo, e di conseguenza si crea un nuovo thread TCP che rimane in ascolto del Client. Ricevuta la sua richiesta il thread utilizzerà il metodo della classe desiderato dal Client.
 La Servlet avrà a disposizione queste funzioni :

* Logout (Che termina la connessione con il server)
* Aggiunta dati nel database (Solo se dotati dei permessi necessari)
* Richiesta valutazioni  (Invia le valutazioni al client)
* Richiesta dati personali  (Invia dati personali al client)
* Aggiunta valutazioni (Solo da parte degli insegnanti)

Le richieste e l'aggiunta delle valutazioni verranno facilitate tramite l'utilizzo di un interfaccia JSP. 
Questo permetterà all'utente medio di eseguire le operazioni senza problemi di comprensione.

![](https://github.com/Challengers-Software-Team/RegistroElettronico/blob/master/LLD%20SERVER.PNG)

## Base di Dati

![](https://github.com/Challengers-Software-Team/RegistroElettronico/blob/master/SchemaER.png)

La nostra base sarà composta due database e diverse tabelle :

In Grassetto sono indicate le chiavi primarie, in corsivo le chiavi esterne.

### Database Banca Dati (Contiene i dati di tutta la scuola)

**_Utenti_**(Nome,Cognome,Sesso,DataNascita,LuogoNascita,**CodiceFiscale**,LuogoResidenza,IndirizzoResidenza)

**_Studenti_**(**Matricola**, _CodiceFiscale_, _CodiceCorso_)

**_Professori_**(**Matricola**, _CodiceFiscale_, Materia)

**_Valutazioni_** (Voto, **Data, ID**, _MatricolaStudente, MatricolaProfessore_)

**_Classi_** (**CodiceCorso**, Specializzazione)

**_DistribuzioneInsegnanti_**(**Professore,CodiceCorso**)

**_Presidi_** (**Matricola**, _CodiceFiscale_)

### Database Password(Contiene i dati per il login degli utenti)

**_Utenti_**(Username, Password, **Matricola**)

Questa tabella serve per memorizzare le password e permettere di fare un login per gli utenti.
Grazie alla matricola possiamo inoltre ricondurci ai dati dell'utente dell'altro database "BancaDati".


Utilizzeremo il protocollo TCP per garantire l’invio sicuro e corretto dei nostri dati. Saranno inoltre protetti tramite algoritmi di crittografia.


