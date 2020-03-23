# Idea (Azienda Committente) 
L'obiettivo di questo progetto ha come scopo quello di modernizzare e rendere più efficiente l'utilizzo del Registro Cartaceo, in uso negli Istituti Scolastici, sostituendolo con quello Elettronico. 

Il software, potrà essere utilizzato da 4 diverse categorie di utenti : Preside, Docente, Genitore e Alunno.

Ogni individuo avrà accesso ad informazioni diverse in base ai permessi che lo sviluppatore avrà attribuito a quel tipo di categoria.

Il nuovo registro scolastico, sarà dunque come specificato prima, elettronico, implementato su una piattaforma on-line, che la scuola italiana ha adottato in base a disposizioni di legge.

Vi si potrà accedere tramite PC, Tablet e Smartphone***1**, attraverso le credenziali di accesso univoco, fornite direttamente dalla segreteria didattica della scuola, costituite da un nome utente e da una password.

Risulterà equivalente al registro tradizionale, ma con la differenza di poter offrire agli studenti e ai genitori la facoltà di poterlo consultare in qualsiasi momento della giornata in modo semplice e intuitivo. 

Il REGISTRO ELETTRONICO che verrà fornito alla "OLD SPORT COMPANY", sarà quindi in grado di rendere visibili e sempre aggiornate informazioni riguardanti:
- presenze e assenze;
- voti delle interrogazioni e dei compiti in classe;
- ritardi, uscite anticipate e giustificazioni;
- compiti assegnati e verifiche programmate;
- orario delle lezioni;
- pagelle in formato elettronico;
- note dei docenti;
- comunicazioni scolastiche.

Garantendo inoltre una certa trasparenza sulle attività scolastiche e snellendo la gestione burocratica dell'insegnante.***2**

*Aventi come sistema operativo : Apple o Android.***1**

*Ogni docente potrà accedere esclusivamente ai dati riguardanti le sue classi e le sue materie.***2**




# Risultati attesi (Azienda Committente)
All'interno del nostro team,che ha come obiettivo,quello di ottenere sempre il meglio,per poter soddisfare a pieno i nostri clienti, abbiamo deciso di suddividere il progetto in due parti di fondamentale importanza : **front-hand e back-hand!**

Questo vorrà dire che, i dati specifici di ogni singolo studente, verranno salvati all'interno di un Database, tutto ciò sarà possibile per via della programmazione effettuata dal nostro specialista, che definiamo "back-hand", invece della parte del "front-hand" se ne prenderà carico un altro dei nostri specialisti che si occuperà dell'implementazione dell'interfaccia grafica del software,che in seguito verrà utilizzata dall'utente. Questo tipo di interfaccia,sarà molto intuitiva e semplice da utilizzare, progettata appositamente per tutti i tipi di utenti. 

Inoltre nella Home del software verrà richiesta un'autenticazione attraverso l'utilizzo di un username e di una password, assegnate al momento della consegna delle credenziali di accesso. 
In fase di autenticazione da parte di un utente, potranno avvenire 4 tipi diversi di log-in, stabiliti dall'amministrazione software, rispettando dei criteri prestabiliti. 
Si potranno verificare quindi le seguenti situazioni:  
- Uno **studente**, potrà accedere al registro elettronico e visionare: **presenze, assenze, valutazioni, ritardi, uscite anticipate, giustificazioni, compiti assegnati, verifiche programmate, orario delle lezioni, pagelle in formato elettronico, note dei docenti, comunicazioni scolastiche.** ---> **Non gli sarà consentito modificare nessun dato.**

- Un **genitore**, potrà accedere al registro elettronico e visionare: **presenze, assenze, valutazioni, ritardi, uscite anticipate, giustificazioni, compiti assegnati, verifiche programmate, orario delle lezioni, pagelle in formato elettronico, note dei docenti, comunicazioni scolastiche.** ---> **Non gli sarà consentito modificare nessun dato.**

- Un **docente**, potrà accedere al registro elettronico e visionare: **presenze, assenze, valutazioni, ritardi, uscite anticipate, giustificazioni, compiti assegnati, verifiche programmate, orario delle lezioni, pagelle in formato elettronico, note dei docenti, comunicazioni scolastiche.** ---> **Gli sarà consentito di modificare ogni dato riguardante uno studente.**

- Il **preside**,**o** suo **delegato**, potrà accedere al registro elettronico e **gli sarà consentito modificare ogni dato riguardante gli studenti e i docenti.**



# Obiettivi/Specifiche

Gli obbiettivi che cerchiamo di raggiungere in questo progetto sono : 

* Il Registro elettronico deve poter memorizzare i dati di tutti gli studenti
* Il Software deve avere un interfaccia grafica semplice e intuitiva, per facilitare l'utilizzo agli insegnati
* Il Software deve essere in grado di sopportare un tipo di login, questo perché ogni tipo di utente ha dei permessi, ES: Studente può (solo) visualizzare le sue presenze e i suoi dati
* Il Software deve essere capace di calcolare (su richiesta di un utente) piccoli grafici/percentuali sui dati, ad esempio calcolare la media dei voti, la percentuale di assenze sul monte ore oppure quante ore di assenza puo ancora fare lo studente prima che superi il 25%

**Dati del singolo utente**
* Dati anagrafici (Nome, Cognome, CF, Data Nascita, Luogo Nascita, Luogo Residenza, Sesso)
* salvare una foto formato "fototessera"

**Ci saranno 4 tipi di utenti**
* Studente: Puo visualizzare i suoi dati, per questo utente sara inoltre necessario memorizzare le presenze (Giornaliere) a scuola, i voti e le eventuali note
* Genitore: Puo visualizzare i dati del proprio Studente
* Insegnate: Puo modificare: voti, presenze, note. Aggiungere voti, note. Tutto questo solo ai propri Studenti, dei quali possono visualizzarne anche i dati.

# Attori principali e il loro ruolo (STAKEHOLDERS) 

* Project Manager : Benvenuti, Bozzo, Gradinaru
* Cliente : Old Sport Company
* Sviluppatori : Benvenuti, Bozzo, Gradinaru
* Autori documentazione : Benvenuti, Bozzo, Gradinaru
* Utenti : Alunni professori e genitori che utilizzeranno il registro

# Ambito 

# WBS 

# Procedure di verifica dell'avanzamento dei lavori

# Analisi Risorse
In totale saranno disponibili 3 persone, ogni persona (Gradinaru, Bozzo, Benvenuti) avra' piu' ruoli durante il corso dello sviluppo.

* Tech Manager (Gradinaru)
* Project Manager (Bozzo)
* Lead Designer (Benvenuti)
3x Sviluppatori codice/Manuali (Gradinaru, Bozzo, Benvenuti)
Saranno necessari 1 PC e un metodo di accesso a internet per ogni sviluppatore.

# Matrice delle Resposnibilta' (RACI)

# Pianificazione temporale
![](https://github.com/Challengers-Software-Team/RegistroElettronico/blob/master/Project_Management_Plan.png)

# Analisi dei rischi

In questo progetto i rischi sono molto bassi. In quanto ogni sviluppatore lavorera da casa, i rischi sono i seguenti:

1. Problemi tecnici (sostituzione PC)
2. Problemi di salute (malattia sviluppatori)
3. Calamita' naturali (corona virus)
4. Inesperienza team di sviluppo

# Analisi dei costi
