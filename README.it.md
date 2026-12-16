### Lingue
[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/gbetorre/convenzioni/blob/main/README.md)
[![it](https://img.shields.io/badge/lang-it-yellow.svg)](https://github.com/gbetorre/convenzioni/blob/main/README.it.md)

---

[![GPL-3.0 license](https://img.shields.io/badge/license-GPL-blue)](https://github.com/gbetorre/convenzioni/blob/main/LICENSE)

<div align="center">
  <h3 align="center">COL-GeCo</h3>
  <img src="https://github.com/gbetorre/convenzioni/blob/main/col/src/main/webapp/assets/images/screenshot/gecko.jpg" alt="Logo">
  <p align="center">
    Applicazione web per la gestione e il monitoraggio delle convenzioni della pubblica amministrazione.
    <br><br>
    <a href="https://github.com/gbetorre/convenzioni"><strong>Esplora i files »</strong></a>
    <br><br>
    <a href="https://github.com/gbetorre/convenzioni/issues">Report Bug</a>
    ·
    <a href="https://github.com/gbetorre/convenzioni/pulls">Request Feature</a>
  </p>
</div>

# Software di Gestione delle convenzioni [COL-GeCo]

Il software gestionale delle convenzioni (COL-GECO, ovvero Convenzioni On Line-Gestione Convenzioni) è un software modulare 
che nasce dall’esigenza, interna alla Pubblica Amministrazione, di tracciare convenzioni, accordi quadro, società partecipate, 
collegi direttivi e ogni altro tipo di accordo e convenzione intercorrente tra soggetti esterni e la PA stessa, 
sia allo scopo di redigere un registro organizzato e sempre aggiornato, sia al fine di ottenere uno scadenzario atto 
a informare e notificare circa le prossime convenzioni in scadenza e in grado di erogare riepiloghi mensili e fornire 
remind riguardo le scadenze imminenti.

## Riguardo la modularità

![Sample of main interface](col/src/main/webapp/assets/images/screenshot/landing0.27.png)

**_Fig.1 - Pagina di landing, versione 0.2_**

Il primo dominio informativo, oggetto dello sviluppo iniziale, è relativo alle convenzioni, ma il software è concepito 
con la mission di estendere progressivamente il dominio agli altri soggetti, di fatto e di diritto, che intraprendono 
contratti e accordi con la PA.

Il software è progettato in maniera modulare, allo scopo di essere adattabile a qualunque amministrazione che sia 
interessata a dotarsi di uno scadenzario Open Source.<br>
Inoltre, le modalità tramite cui il software avvisa circa scadenze e riepiloga le attività, possono estendersi 
a varie modalità: 

* ✉️ e-mail 
* 📆 calendario condiviso 
* 💬 notifiche push 
* 📂 riepiloghi periodici creati in automatico in percorsi condivisi 
* ⬇️ anche scaricabili on-demand in base all’input dell’utente<br>
e così via.

# In sintesi

✔️ modulare<br>
✔️ semplice e chiaro<br>
✔️ customizzabile<br>
✔️ compliance GDPR<br>
❌ non può essere applicato da utenti inesperti (è necessario un minimo di consulenza iniziale).

![Sample of main interface](col/src/main/webapp/assets/images/screenshot/landing0.13.png)

**_Fig.2 - Pagina di landing, versione 0.1_**

# Caratteristiche

Perché sviluppare un software ex-novo, anziché basarsi su strumenti già esistenti e disponibili, alcuni dei quali gratuitamente?

Di seguito possiamo delineare una serie di motivi:

1. **per effettuare la gestione degli oggetti del dominio (p.es. le convenzioni) sono necessari più strumenti in contemporanea**, 
come ad esempio: 
* 🧮 foglio di calcolo (spreadsheet)
* 📆 calendario condiviso 
* ✉️ gestore di posta elettronica.

Originariamente, la richiesta di sviluppare un software ad-hoc è partita proprio dall’esigenza degli uffici, che non trovavano sufficiente appoggiarsi ad uno strumento predefinito, 
come ad esempio il Google Calendar o il calendario di Outlook, in quanto già utilizzavano tipicamente, oltre a questi strumenti, le cartelle Excel per gestire le convenzioni. 

Un software come ``COL-GECO`` rappresenta un hub unico in cui, una volta inserite le informazioni relative, ad esempio, alle convenzioni, tutto il workflow procede di conseguenza e senza necessità di ulteriore intervento da parte degli operatori.

2. **I software a pagamento che offrono soluzioni gestionali analoghe** esistono e, talvolta, sono ben fatti; 
tuttavia, **richiedono comunque un periodo di apprendimento dell’interfaccia e delle funzionalità da parte 
degli operatori degli uffici e, inoltre, richiedono una configurazione ad hoc da parte delle ditte fornitrici**, 
oppure un’expertise specifica nel caso degli strumenti gratuiti. 

Il software ``COL-GECO`` è sviluppato in Open Source per permettere a chiunque di poterne usufruire e godere degli aggiornamenti futuri, 
se piace, senza necessità di pagare abbonamenti o stipulare contratti. 

Inoltre, è stato specificamente disegnato per essere il più semplice ed intuitivo possibile, ed il suo uso può essere appreso in una singola sessione.

3. Gli strumenti gratuiti e ben realizzati sono generalmente sviluppati da aziende americane e **i dati personali 
e delle amministrazioni in essi caricati non sono ben tracciati e controllati, avendo possibili risvolti negativi 
in termini di privacy e trattamento dei dati personali.** 
Nel software bisogna caricare i dati personali della pianta organica dell’ateneo o della amministrazione in generale 
e questi dati potrebbero essere trattati non in conformità con le normative europee. 

Il software ``COL-GECO`` è compliant con il GDPR e offre una tutela aggiuntiva rispetto al trattamento dei dati personali.

4. Se i motivi riportati sopra non fossero sufficienti, si considerari che **il software può essere scaricato e provato 
senza impegno alcuno e se ne può creare un’istanza al fine di verificare se l’interfaccia e le funzionalità sono in linea 
con quanto richiesto** e con quanto ci si aspetta ai fini della gestione ottimale delle convenzioni e degli altri elementi affini.

L’estrema modularità e la semplicità di uso sono obiettivi che, a dispetto del risultato, sono spesso ardui da realizzare 
e richiedono uno sforzo continuo da parte dello sviluppatore. Se questo progetto incontra il vostro favore, assegnategli 
una stella (se avete un utente GitHub e siete loggati) o quanto meno fornite un feedback o inviate un’e-mail al software engineer, che vi ringrazia in anticipo.

Inoltre, qualunque esigenza specifica e o richiesta di documentazione ulteriore rispetto a questo documento è benvenuta e riceverà risposta.

# Caratteristiche tecniche

Il software è un'applicazione Java three-tier 

## Schema Concettuale

![Entity-Relationships diagram](SQL/SchemaER.png)

**_Fig.3 - Diagramma Entit&agrave;-Relazione_**

## Progettazione fisica

![Modello fisico](SQL/ModelloFisico.png)

**_Fig.4 - Modello fisico_**

## Sicurezza

Per mostrare un indice sintetico di sicurezza, utile anche a fini di audit o compliance NIS 2, lo strumento di elezione - cioè il migliore e più autorevole - nel caso del software `COL-GeCo` è OpenSSF Scorecard (progetto della Linux Foundation / Google).

Questo tool analizza automaticamente il repository dei sorgenti del software su circa 18 criteri (tra cui la presenza di SECURITY.md, l'uso di Dependabot, la protezione dei branch e le vulnerabilità note) e assegna un voto da 0 a 10.

Di seguito il punteggio ottenuto dal repository del software `COL-GeCo`:

[![OpenSSF Scorecard](https://img.shields.io/ossf-scorecard/github.com/gbetorre/convenzioni?label=openssf+scorecard&style=flat)](https://img.shields.io/ossf-scorecard/github.com/gbetorre/convenzioni?label=openssf+scorecard&style=flat)

Cosa significa questo?

All'attivazione della compliance NIS 2, il presente repository ha realizzato un punteggio di 6.0/10.

Punteggi di 6.0 su 10 sono un ottimo risultato di partenza, nettamente sopra la media dei repository open source su GitHub (che in genere si ferma intorno a 4.0–4.5).

Questa valutazione dipende dal fatto che il repository:

* Ha già superato i controlli "High/Critical" di base: esso ha un SECURITY.md attivo, Dependabot configurato e attivo, nessun file binario sospetto nel repo e nessuna vulnerabilità critica aperta.
* Alcuni valori sono di default bassi ma possono essere incrementati con semplici accorgimenti (p.es. evitare di fare il push diretto sul maintrunk e approvare modifiche solo tramite Pull Request).

Di seguito [il dettaglio della "pagella" che Scorecard ha assegnato al repository del software `COL-GeCo`](https://scorecard.dev/viewer/?uri=github.com/gbetorre/convenzioni&sort_by=check-score&sort_direction=desc)

# Roadmap

Tre delle funzioni attualmente implementate nel software <code>COL-GeCo</code>, ovvero:
<mark>
* inserimento della convenzione, 
* modifica di una convenzione esistente,
* navigazione delle convenzioni esistenti,
</mark>

costituiscono strumenti utili (tools), che possono costituire un valido aiuto per l'ufficio che gestisce questi elementi o che deve effettuare ricerche o estrazioni dati relativamente a questi aspetti nel contesto di un'organizzazione.

Allo stato attuale (versione di riferimento: <code>0.57</code>) il software &egrave; gi&agrave; pronto per essere adattato,
con un minimo adeguamento, a qualunque realt&agrave; organizzativa che voglia
effettuare un censimento e una gestione puntuale delle convenzioni stabilite
dall'organizzazione.

## Sviluppi futuri

Vi sono, inoltre, alcune possibili evoluzioni, che potrebbero essere implementate in versioni successive:
* Funzione di inserimento del contraente
* Funzione di aggiornamento del contraente
* Progettazione e deploy della entità "referente" (per mappare anche il personale interno ed esterno coinvolto nella convenzione)
* Predisposizione di monitoraggi e reportistica, anche in forma grafica (istogrammi, grafici a torta, etc.), per consentire alla <em>governance</em> di effettuare controlli sugli stati di avanzamento e sui risultati raggiunti tramite il progetto di mappatura delle convenzioni.
* Predisposizione di appositi strumenti di ricerca per consentire agli uffici di ottenere estrazioni analitiche sulle convenzioni intraprese.
* Implementazione del multilingue (internazionalizzazione).
* Implementazione di layer di sicurezza aggiuntivi.

## History

```
* [0.5.7] (Mar 11, 2026) Implementata funzione inserimento nuova convenzione
* [0.5.6] (Mar 05, 2026) Condizionato invio e-mail al runtime nel solo ambiente di produzione
* [0.5.5] (Feb 09, 2026) Bugfix
* [0.5.4] (Feb 04, 2026) Migliorie di presentazione dell'e-mail di riepilogo
* [0.5.3] (Jan 29, 2026) Migliorie di presentazione dell'e-mail di riepilogo
* [0.5.2] (Jan 28, 2026) Implementata schedulazione invio e-mail scadenze
* [0.5.1] (Jan 27, 2026) Migliorie al codice
* [0.5.0] (Jan 26, 2026) Migliorie di presentazione
* [0.4.9] (Jan 13, 2026) Bugfix
* [0.4.8] (Dec 04, 2025) Completamento implementazione modifica convenzione
* [0.4.7] (Dec 03, 2025) Continuazione implementazione modifica convenzione
* [0.4.6] (Dec 02, 2025) Prima bozza implementazione modifica convenzione
* [0.4.5] (Nov 28, 2025) Implementate voci dell'header dinamiche
* [0.4.4] (Nov 26, 2025) Implementati controlli sui diritti di visualizzazione dei dettagli di una convenzione
* [0.4.3] (Nov 25, 2025) Implementata generazione elenco contraenti
* [0.4.2] (Nov 24, 2025) Puntamento librerie in locale
* [0.4.1] (Nov 20, 2025) Migliorie di presentazione
* [0.4.0] (Nov 19, 2025) Implementata pagina dettagli contraente
* [0.3.9] (Nov 18, 2025) Migliorie di presentazione; aggiornate librerie
* [0.3.8] (Nov 17, 2025) Implementato motore di ricerca full text
* [0.3.7] (Nov 13, 2025) Aggiunte informazioni relative alle finalità delle convenzioni
* [0.3.6] (Nov 11, 2025) Aggiunte informazioni relative al pagamento delle imposte di bollo
* [0.3.5] (Nov 05, 2025) Selezione convenzioni considerando tutti i gruppi di appartenenza dell'utente loggato
* [0.3.4] (Oct 30, 2025) Aggiunto cookie banner
* [0.3.3] (Oct 29, 2025) Migliorie di presentazione
* [0.3.2] (Oct 28, 2025) Prima bozza implementazione e-mail riepilogativa delle scadenze
* [0.3.1] (Oct 15, 2025) Implementato range temporale nell'estrazione convenzioni
* [0.3.0] (Oct 14, 2025) Prima bozza implementazione ricerca
* [0.2.9] (Oct 13, 2025) Bugfix
* [0.2.8] (Oct 10, 2025) Prima bozza implementazione scadenziario
* [0.2.7] (Oct 09, 2025) Implementata pagina dettagli convenzione
* [0.2.6] (Oct 08, 2025) Assegnazione contraenti a convenzione: visualizzati contraenti già assegnati
* [0.2.5] (Oct 06, 2025) Continuazione funzione di assegnazione contraenti a convenzione: scrittura relazioni nel db
* [0.2.4] (Oct 02, 2025) Prima bozza funzione di assegnazione contraenti a convenzione
* [0.2.3] (Oct 01, 2025) Implementata selezione delle convenzioni in funzione del gruppo dell'utente loggato
* [0.2.2] (Sep 30, 2025) Implementata generazione elenco tipi e finalità delle convenzioni
* [0.2.1] (Sep 29, 2025) Migliorie di presentazione
* [0.2.0] (Sep 25, 2025) Migliorie di presentazione
* [0.1.9] (Sep 24, 2025) Prima bozza implementazione assegnazione contraenti a una convenzione
* [0.1.8] (Sep 23, 2025) Implementato nuovo componente dello strato controller (Command) per la gestione delle convenzioni
* [0.1.7] (Sep 22, 2025) Bugfix
* [0.1.6] (Sep 18, 2025) Implementato footer
* [0.1.5] (Sep 16, 2025) Implementato messaggio di benvenuto post-login
* [0.1.4] (Sep 15, 2025) Implementata generazione elenco convenzioni in pagina di landing
* [0.1.3] (Sep 12, 2025) Prima bozza estrazione convenzioni
* [0.1.2] (Sep 10, 2025) Implementata pagina di errore
* [0.1.1] (Sep 05, 2025) Implementata login
* [0.1.0] (Aug 29, 2025) Add README.it and logo
* [0.0.9] (Aug 28, 2025) Add neumorphism login form
* [0.0.8] (Aug 07, 2025) Bugfix
* [0.0.7] (Aug 06, 2025)
* [0.0.6] (Jul 24, 2025)
* [0.0.5] (Jul 22, 2025)
* [0.0.4] (Jul 21, 2025)
* [0.0.3] (Jul 14, 2025)
* [0.0.2] (Jul 10, 2025)
* [0.0.1] (Jul 02, 2025)
```
