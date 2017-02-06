# note sulla divisione del sistema Arianna

il sistema è suddiviso su tre parti logiche e volendo anche hardware

## Attuatore, anche se il termine può essere improprio: 
si occupa della gestione dei sensori e degli attuatori. 
	
un Arduino controlla la velocità, direzione, misura lo spostamento delle ruote.
* legge i sensori di distanza dagli oggetti.
* governa il sensore di puntamento del libro.
* restituisce informazioni sul suo stato.

ha delle funzioni primitive che vengono comandate via seriale da un livello superiore
ho trovato che delle primitive utili sono:

movimento con arresto al superamento della Distanza obbiettivo
il movimento può essere:
* con direzione imposta dal supervisore scrivendo angolo di sterzo 
* con direzione controllata in modo da stare a a una certa distanza dalla
* parete sx o dx. Il controllo regola lo sterzo per mantenere la parete a una certa distanza.
		
definire la velocità di crociera
definire la distanza da percorrere
		
nel mio caso ho montato un sensore a ultrasuoni sul frontale. Posso ruotarlo a piacere con un servo (PAN). da qui i comandi A e m.
Sul PAN c'è un servo che fa il TILT del puntatore.
Giunti allo scaffale il robot arretra curvando per allontanarsi dallo scaffale. L'incertezza della fermata la correggo effettuando delle misure della distanza dalla libreria, la minima distanza indica che il sensore (PAN) è perpendicolare. L'esperienza con il sensore a ultrasuoini SRF05 mostra che il cono di emissione è troppo largo per poter effettuare la misura. 
Verifiche in corso con:
* [misura distanza con laser e webcam](https://shaneormonde.wordpress.com/2014/01/25/webcam-laser-rangefinder/)
* identificare pattern libreria e posizione puntatore. Muovere puntatore sino a chè è alla posizione voluta.
* i misuratori laser economici non hanno interfaccia seriale

In base alla distanza dalla libreria e all'altezza del ripiano calcolo l'angolo	di TILT e così posso puntare.
		
lo script farebbe:
* riceve dati da Interfaccia (vedi sotto)
* comando moto con sensore sx per una distanza D = Dscaffale
* all'arresto moto con sterzo imposto e distanza D = -distanza di arrestramento
* algortimo di ricerca m minima in funzione dell'angolo
* invio angolo di TILT in funzione di m trovata e altezza ripiano
* accendi puntatore
		
voilà, le jeux sont fait

primitive a inizio gennanio	
		
		
S Scrivo sterzo (rivisto con differenziale elettronico)
D scrivo distanza relativa da percorrere e valore 	[mm]
d lettura distanza assoluta (odometro)				[mm]
V scrivo setpoint velocita' con valore motorSpeedValue
v leggo velocità (motorSpeedRef)
e errore
l libero (viaLibera) stato sensore anteriore
r statoRun	
R statoRun (scrivi) 0: fermo, 1: controllo con sensore dx, 2: sterzo esterno
  si ferma al superamento quando odometro supera la D attiva 
A angolo sonar
m misura con sonar [cm]


## Supervisore, anche questo termine può essere rivisto: 
tramite seriale comanda le primitive dell'attuatore per comporle in movimenti organici e complessi. riceve indicazioni su cosa fare dall'Interfaccia con la biblioteca
	
	
## Interfaccia, è un software che gira sul pc della biblioteca. 
A partire dal codice del libro interroga il dataBase che restituisce un record contenente:
* numero scaffale
* numero ripiano
* posizione x, y, z del centro del ripiano dove giace il libro
	
Passa queste informazioni al SUpervisore.
	
questo DB deve essere popolando manualemnte censendo i ripiani della biblioteca e individuando il libri posti agli estremi del ripiano.
	
**	il nostro scopo non è puntare il libro ma il ripiano che lo contiene.**
	
	
# La comunicazione tra Attuatore e Supervisore

Avviene tramite seriale. Indipendentemente da come verrà fatto il supervisore (Raspberry, ESP, altro) ho trovato comoda una interfaccia a misura "umana", cioè con stringhe di comando mnemoniche, un poco tipo Gcode. Questo permette di testare il sistema con una interfaccia seriale testuale (es quella nell'IDE di Arduino).
Dispone di un semplice l'acknowledge di ricezione comando e un timeout.

Sul supervisore si possono realizzare dei semplici script che sfruttano le funzioni base per farne di complesse.
