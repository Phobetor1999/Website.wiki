# Classe BaseComponent
La classe BaseComponent rappresenta un componente base per ulteriori componenti GUI. Essa è progettata per essere estesa da altre classi che implementano componenti più specifici. I punti chiave della classe BaseComponent includono:

## Proprietà Principali:
* **container:** Elemento HTML container del componente.**

* **properties:** Proprietà del componente.

* **htmlSegment:** Segmento HTML del componente.

* **cssStyles:** Stili CSS interni del componente.

* **cssFileUrl:** URL del file CSS esterno del componente.

* **scriptUrls:** URL degli script esterni caricati dal componente.

* **childComponentsCollection:** Collezione dei componenti figli.


## Metodi Principali:
* **constructor**(properties = {}, cssFileUrl = null): Inizializza le proprietà del componente.

* **initialize()**: Metodo placeholder da sovrascrivere per aggiungere logica di inizializzazione.

* **addEventListeners**(container): Metodo placeholder da sovrascrivere per aggiungere listener di eventi.

* **loadCss**(url): Carica un file CSS esterno.

* **loadScript**(url): Carica uno script esterno.

* **addChildComponent**(childComponent): Aggiunge un componente figlio.

* **removeChildComponent**(childComponent): Rimuove un componente figlio e chiama il suo metodo dispose.

* **render**(parentId): Renderizza il componente nel contenitore HTML specificato.

* **dispose**(): Rimuove il componente dal DOM e pulisce le risorse associate.


## Funzionalità di BaseComponent
* **Inizializzazione:** initialize è chiamato all'inizio del metodo render per permettere la configurazione specifica del componente.

* **Caricamento CSS e Script:** loadCss e loadScript gestiscono rispettivamente il caricamento di file CSS e script esterni, utilizzando Promises per gestire il completamento delle operazioni.

* **Gestione dei Componenti Figli:** I metodi addChildComponent e removeChildComponent gestiscono l'aggiunta e la rimozione di componenti figli.

* **Rendering:** render gestisce la logica di rendering del componente, incluso il caricamento di stili CSS, l'aggiunta al DOM e la configurazione degli eventi.

* **Pulizia:** dispose rimuove il componente e le risorse associate dal DOM, inclusi gli stili CSS e gli script.
