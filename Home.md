![logo](https://raw.githubusercontent.com/NicolaSabino/SaferPlace/gestioneEdifici1/logolungo.png)

## Prefazione

Il Target di questo progetto è quello di realizzare un applicativo web in grado di
offrire un servizio di evacuazione efficiente, efficace e facilmente fruibile attraverso
il world wide web.
Per fare ciò ci siamo avvalsi di alcune tecnologie quali:

* HTML 5
* PHP 5
* Zend framework
* Javascript
* JQuery
* Materialize
* MySql


***


# Progettazione del Database

Il primo step della realizzazione dell’applicativo web è stata l’analisi degli elementi
appartenenti al dominio applicativo in sviluppo quali:

* Gli utenti - opportunamente categorizzati
* Gli edifici - suddivisi in piani e zone
* Gli eventi - suddivisi in base alla tipologia

I Piani di Fuga - inerenti ad un determinato piano
Per esigenze tecniche sono stati aggiunte successivamente le Faq consultabili da
un utente e le Posizioni rappresentanti la collocazione di un utente all’interno di un
edificio.
Quello che abbiamo ottenuto è il seguente schema Entity Relationship

![ER](https://github.com/NicolaSabino/SaferPlace/blob/gestioneEdifici1/Documentazione/DiagrammaER.jpg?raw=true)

In seguito è stato tradotto in uno schema logico che rappresenta un buon
compromesso tra ottimizzazione e fruibilità delle informazioni, dosando la
normalizzazione e l’eliminazione delle ridondanze in funzione di un agevole
manipolazione in Zend Framework

![schema logico](https://github.com/NicolaSabino/SaferPlace/blob/gestioneEdifici1/Documentazione/DiagrammaLogico%20.jpg?raw=true)


***

# Design Pattern MVC

Il motivo per cui si adotta un design pattern è quello di rendere i progetti di tipo
object-oriented ​
più flessibili e riutilizzabili.
Nello specifico l’MVC si articola in tre spazi di lavoro principali:

1. Il ​
**Model** con il compito di interfacciarsi con il DMBS che fornisce i
servizi MySQL e custodisce le informazioni in una base di dati.
2. La ​
**View** ​
che ha il compito di servire l’utenza delle informazioni ad essa
referenziate rendendo tale meccanismo il più ​
user-friendly ​
possibile
3. Il ​
**Controller​**
, cuore dell’applicativo, che orchestra model e view
filtrando le interazioni tra i due.

***

# Zend Framework

![Zend Framework logo](https://camo.githubusercontent.com/32c24882decc5d3b534c207ed1d8283d4289fea1/687474703a2f2f7777772e6469617061736f6e2d696e666f2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031342f30372f7a656e642d6672616d65776f726b2e6a7067)

Zend è un framework opensource php che negli anni ha riscosso un discreto
successo e vanta una grande community che la supporta. Avvalendosi del design
patern mvc è uno strumento di sviluppo molto versatile che permette di realizzare
applicativi web scalabili ed affidabili. Nel progetto qui realizzato ci si avvale della
versione 1.12.13​
.
Passiamo ora ad una più attenta analisi dei componenti del progetto

# Struttura del progetto

## Bootstrap


