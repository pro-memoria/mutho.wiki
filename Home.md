<h1 align="center">MUTHO</h1>

> The Music and Theatre Ontology

Italiano | [English](WIKI_EN.md)

Benvenuto nell'implementazione ufficiale dell'ontologia MUTHO (Music and Theater Ontology) sviluppata da [Promemoria](https://www.promemoriagroup.com/).
Questa ontologia serve a raccogliere informazioni riguardanti le opere teatrali.
Le informazioni raccolte spaziano dal compositore dell'opera, ai ballerini partecipanti, alla locazione geografica in cui si è tenuta l'opera fino ai costumisti e molto altro.

# Index
- [Tratti Distintivi](#tratti-distintivi)
- [Reasoner Da Utilizzare](#reasoner-da-utilizzare)
- [Descrizione Ontologia e Componenti Esterne](#descrizione-ontologia-e-componenti-esterne)
  - [Classi](#classi)
  - [Data Properties](#data-properties)
  - [Object Properties](#object-properties)

## Tratti Distintivi

L'ontologia è stata sviluppata mediante riferimenti ad ontologie esterne.

Occorre far presente che l'ontologia da cui abbiamo preso spunto per lo sviluppo è Doremus Ontology  (DOing REusable MUSical data).
Questa ontologia serve per catalogare e registrare informazioni riguardanti la musica (autore,genere,durata ecc..).
Basata su ontologie già esistenti come [FRBR](http://vocab.org/frbr/core#) (Functional Requirements for Bibliographic Records) e CIDOC, un'ontologia che descrive il dominio dei beni culturali, nella prospettiva dei musei.
Come nel caso di Doremus Ontology sono state utilizzati riferimenti ad ontologie esterne come [FRBR](http://vocab.org/frbr/core#), [schema.org](http://schema.org/), [FOAF](http://xmlns.com/foaf/spec/), [lukeBlaney](http://lukeblaney.co.uk/semweb/theatre#).

## Reasoner Da Utilizzare

Reasoner da utilizzare: HermiT 1.4.3.456

Il ragionamento automatico, integrato negli editor di ontologie come Protégé sotto forma di plugin, svolge importanti funzioni per l'editing di ontologie.
Non solo, infatti, permette all'utente di verificare le inferenze possibili sull'ontologia, e in particolare sugli individui che ne costituiscono la A-Box, ma supporta inoltre la progettazione e l'editing dell'ontologia stessa come insieme di classi e proprietà (T-Box).
Per quanto riguarda il ragionamento automatico sulle classi il reasoner è in grado di effettuare inferenze sulla gerarchia delle classi ed individuare e segnalare eventuali inconsistenze.
Nell'ambito degli individui il ragionamento automatico viene utilizzato per collocare automaticamente un individuo nella classe implicata dalle sue caratteristiche.
Anche in questo caso il reasoner è in grado di riconoscere eventuali inconsistenze come ad esempio quella riguardante l'impossibilità per un individuo di appartenere a due classi dichiarate come disgiunte.

## Descrizione Ontologia e Componenti Esterne

Le macro-entità (classi dell’ontologia) individuate sono: Creative Work, Endeavour, Agent, Interpretation, Place, Responsible Entity, Season, Subject.

FRBR è un'ontologia utile a dare una rappresentazione semi-formale delle informazioni bibliografiche.
Da questa ontologia sono state importate alcune classi e relazioni come ad esempio la classe Endeavour (che rappresenta un qualsiasi prodotto di impresa artistica o creativa).

L'ontologia esterna FOAF (acronimo di friend of a friend) viene utilizzata principalmente per descrivere persone, con le loro attività e le relazioni con altre persone e oggetti.
Da questa ontologia sono state importate alcune classi e relazioni come ad esempio la classe Organization.

L'ontologia esterna schema.org è uno schema di markup di dati strutturati supportato dai motori di ricerca, nato da Google, Yahoo! e Microsoft. Grazie a questo schema, i motori di ricerca avranno modo di capire meglio le informazioni presenti nelle pagine web.
Schema.org è stata dunque utilizzata per facilitare la reperibilità dei dati riguardanti l'ontologia dai principali motori di ricerca.
Da questa ontologia sono state importate alcune classi e relazioni come ad esempio la classe Organization (impostata poi come equivalente alla classe Organization della ontologia esterna FOAF).

Abbiamo importato anche alcune classi e relazioni dall'ontologia esterna fornita dall'autore Luke Blaney usata per descrivere ed organizzare dati riguardanti le opere teatrali.
Da questa ontologia sono state importate alcune classi e relazioni come ad esempio la classe Season (descrive il concetto di stagione nelle produzioni delle opere teatrali).

### Classi
- [Creative Work](#creative-work)
- [Endeavour](#endeavour)
- [Agent](#agent)
- [Interpretation](#interpretation)
- [Place](#place)
- [Responsible Entity](#responsible-entity)
- [Season](#season)
- [Subject](#subject)

### Creative Work : 
Concetto importato da schema.org e rappresenta il tipo più generico di lavoro creativo, inclusi libri, film, fotografie, programmi software. Questo concetto è stato impostato come equivalente a Work importato dall'ontologia frbr.

### Endeavour : 
![Endeavour](https://github.com/pro-memoria/mutho/blob/master/img/Endeavour.PNG)

Concetto importato dall'ontologia [FRBR](http://vocab.org/frbr/core#) e serve a descrivere i     differenti aspetti di opere artistiche che potrebbero 	interessare   all'utente.
Presenta come sottoclassi Expression, Item, Manifestation e Work,	anch'esse importate dall'ontologia [FRBR](http://vocab.org/frbr/core#).
Ci concentriamo per qualche istante sulle 4 sottoclassi elencate, di fondamentale importanza ai fini della modellazione racchiusa nell'ontologia. Come possiamo notare dall'immagine correlata vengono espressi diversi vincoli di equivalenza che definiscono con più precisione le 4 sottoclassi.
I vincoli specificati per la classe Expression stanno ad indicare che un'espressione è la specifica forma intellettuale o artistica che un'opera assume ogni volta che viene "realizzata". L'espressione comprende, ad esempio, le specifiche parole, frasi, paragrafi, paragrafi, ecc. che risultano dalla realizzazione di un'opera sotto forma di testo, o i particolari suoni, fraseggi, ecc. derivanti dalla realizzazione di un'opera musicale.
I vincoli specificati per la classe Item invece stanno ad indicare 	che un Item può rappresentare un singolo esemplare di una 	manifestazione. L'entità definita come elemento è un'entità concreta. In molti casi si tratta di un singolo oggetto fisico (ad 	esempio, una copia di una monografia in un volume, una singola cassetta audio, ecc.) Vi sono tuttavia casi in cui l'entità definita come oggetto fisico comprende più di un oggetto fisico (ad esempio, una monografia pubblicata come due volumi rilegati separatamente, una registrazione su tre compact disc separati, ecc..).
La classe Manifestation invece viene rappresentata come 	l'incarnazione fisica di un'espressione di un'opera. L'entità definita come manifestazione comprende un'ampia gamma di materiali e formati. Come entità, la manifestazione rappresenta tutti gli oggetti fisici che hanno le stesse caratteristiche, sia per quanto riguarda il contenuto 	intellettuale che la forma fisica.
Infine la classe Work rappresenta tramite vincoli di equivalenza 	il concetto corrispondente una distinta creazione intellettuale o 	artistica. Un'opera è un'entità astratta; non esiste un singolo 	oggetto materiale che si possa indicare come opera. Riconosciamo l'opera attraverso le singole realizzazioni o espressioni dell'opera, ma l'opera stessa esiste solo nella comunanza di contenuti tra le varie espressioni dell'opera. Ad esempio, quando parliamo dell'Iliade di Omero come opera, il nostro punto di riferimento non è una particolare recitazione o testo dell'opera, ma la creazione intellettuale che sta dietro tutte le varie espressioni dell'opera.
Queste sottoclassi presentano a loro volta altre sottoclassi 	Production importato dall'ontologia lukeBlaney, Performance, Act, Part, Track.

### Agent:
![Agent](https://github.com/pro-memoria/mutho/blob/master/img/Agent.PNG)

Concetto importato da foaf Ontology e rappresenta il concetto di agente, inoltre, come possiamo notare dall'immagine correlata sono state introdotte due sottoclassi, Person (equivalente alle classi Person di w3.org e Person di schema.org) e Organization (equivalente alle classi Orgnization di schema.org e Corporate Body di [FRBR](http://vocab.org/frbr/core#)), entrambe importate dall'ontologia foaf.


### Interpretation: 
![Interpretation](https://github.com/pro-memoria/mutho/blob/master/img/Interpretation.PNG)

Rappresenta il concetto di interpretazione ed è stata estesa tramite le sottoclassi Instrument, Role e Character Portrayal (rappresenta il personaggio interpretato nell'opera).
La classe Character Portrayal inoltre presenta due vincoli di 	equivalenza : uno vincola l'individuo ad interpretare al massimo un personaggio in quella opera e il secondo richiede che l'interpretazione sia inclusa in almeno un endeavour.

### Place : 
![Place](https://github.com/pro-memoria/mutho/blob/master/img/Place.PNG)

Classe usata per rappresentare il concetto di luogo, ha come sottoclasse la classe Building che rappresenta il concetto di edificio.

### Responsible Entity : 
![Responsible Entity](https://github.com/pro-memoria/mutho/blob/master/img/ResponsibleEntity.PNG)

Concetto importato dall'ontologia [FRBR](http://vocab.org/frbr/core#) e rappresenta i responsabili del contenuto intellettuale o artistico, della produzione e 	diffusione fisica o della custodia di qualsiasi impresa. Il concetto presenta la classe CorporateBody dell'ontologia [FRBR](http://vocab.org/frbr/core#) e Person dell'ontologia w3.org come sottoclassi e le stesse relazioni di equivalenza rappresentate nelle sottoclassi del concetto Agent.

### Season : 
Concetto che serve a rappresentare le stagioni delle opere.

### Subject : 
![Subject](https://github.com/pro-memoria/mutho/blob/master/img/Subject.PNG)

Concetto importato da [FRBR](http://vocab.org/frbr/core#) e serve a rappresentare un insieme aggiuntivo 	di entità che fungono da soggetti di opere. Ha come sottoclassi concept ed object anch'esse importate da [FRBR](http://vocab.org/frbr/core#).

## Data Properties


Nell'immagine sulla destra possiamo notare le data property scelte per descrivere al meglio il dominio.
Come da prassi alcune di queste data property sono state importate da ontologie esterne.
Da schema.org abbiamo importato :
* additional name
* birthDatedeathDate
* dateCreated
* datePublished
* description 	
* familyName
* genre
* givenName
* birthPlace
* deathPlace
* sameAs


Da WikiData invece abbiamo importato :
* catalogCode
* instrumentation
* tonality	
* voice type

## Object Properties
Mostriamo nelle seguenti immagini l'elenco delle object properties inserite nell'ontologia

![OBJProp1](https://github.com/pro-memoria/mutho/blob/master/img/objprop1.PNG)
![OBJProp2](https://github.com/pro-memoria/mutho/blob/master/img/objprop2-1.PNG)
![OBJProp2](https://github.com/pro-memoria/mutho/blob/master/img/objprop2-2.PNG)
![OBJProp3](https://github.com/pro-memoria/mutho/blob/master/img/objprop3.PNG)