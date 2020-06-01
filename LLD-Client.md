Low Level Design Client side


Il Client side  è composta da un interfaccia grafica e due classi :

•	Richiesta

•	Ascolto

•	Gui (Interfaccia grafica)

Per sviluppare il progetto si utilizzerà il linguaggi di programmazione Java.
Inoltre utilizzeremo anche i linguaggi HTML5, CS3 , JSP.


Richiesta

Richiesta sarà la classe che ci premetterà di eseguire le richieste(ad esempio autenticazione, visualizzazione voti ecc) alla nostra base di dati del registro elettronico.
Utilizzeremo ovviamente vari socket per gestire richieste multiple.

Il nostro socket richiederà l’autenticazione al socket del server che, se ricevute le giuste credenziali instaurerà una comunicazione e premetterà l’accesso.



Ascolto

Sarà una classe che permetterà di ricevere dati dal nostro database, ci permetterà di ricevere e scaricare varie comunicazioni.

All’interno della classe ci sarà un socket che permetterà la lettura dei dati in arrivo dal server e permetterà la scrittura sul nostro dispositivo.



GUI

Avremo inoltre anche un interfaccia user friendly ovvero una GUI.

Questa GUI dovrà essere facile da interpretare ed intuitiva.
Mostrerà all’utente che utilizzerà l’applicazione una serie di bottoni cliccabili che permetteranno l’accesso ad una seri di funzioni diverse messe a disposizione dal server.
Il carattere di scrittura che utilizzeremo sarà Arial Black.
Ci sarà inoltre un bottone che permetterà il log out dall’applicazione.

