<div class="container-lg clearfix border p-2 bg-blue-light my-">
Per <strong>domande</strong> e/o <strong>suggerimenti</strong> su questa guida, è possibile <a href="https://github.com/ondata/guida-api-istat/issues/new">creare una nuova issue su GitHub</a>
</div>

---

**IMPORTANTE**: per evitare il sovraccarico del servizio web SDMX, ISTAT ha impostato un limite di **5 query al minuto per ogni IP**. Una volta superato questo limite, viene attivato un blocco di accesso della durata compresa tra **1 e 2 giorni**.

Fonte: <https://www.istat.it/en/classifications-and-tools/sdmx-web-services/>

---


- [🚀 Quick Start (5 minuti)](#-quick-start-5-minuti)
  - [Esempio 1: Il tuo primo dato ISTAT](#esempio-1-il-tuo-primo-dato-istat)
  - [Esempio 2: Trova tutti i dataset disponibili](#esempio-2-trova-tutti-i-dataset-disponibili)
  - [Esempio 3: Dati specifici (Palermo, feriti, ultimi 10 record)](#esempio-3-dati-specifici-palermo-feriti-ultimi-10-record)
  - [🎯 Prossimi passi](#-prossimi-passi)
  - [🧪 Testa tutti gli esempi](#-testa-tutti-gli-esempi)
- [Perché questa guida](#perché-questa-guida)
- [Specifiche OpenAPI ufficiali](#specifiche-openapi-ufficiali)
  - [Esempi HVD (SDMX 3.0 / OpenAPI)](#esempi-hvd-sdmx-30--openapi)
- [Come interrogare le API](#come-interrogare-le-api)
  - [SEP (Single Exit Point)](#sep-single-exit-point)
  - [Che strumenti usare](#che-strumenti-usare)
  - [Come è fatto un dataset Istat](#come-è-fatto-un-dataset-istat)
    - [Seguire la catena passo per passo](#seguire-la-catena-passo-per-passo)
  - [Accedere ai metadati](#accedere-ai-metadati)
  - [Accedere ai dati](#accedere-ai-dati)
  - [Verificare disponibilità dati (availableconstraint)](#verificare-disponibilità-dati-availableconstraint)
- [Qualche esempio](#qualche-esempio)
  - [Scaricare i dati in blocco](#scaricare-i-dati-in-blocco)
  - [Cambiare formato di output](#cambiare-formato-di-output)
  - [Filtrare per periodo temporale](#filtrare-per-periodo-temporale)
  - [Limitare numero osservazioni](#limitare-numero-osservazioni)
  - [Ottenere solo chiavi serie (senza dati)](#ottenere-solo-chiavi-serie-senza-dati)
  - [Applicare dei filtri](#applicare-dei-filtri)
    - [Costruire l'URL per filtrare un dataflow, fare una query per attributo](#costruire-lurl-per-filtrare-un-dataflow-fare-una-query-per-attributo)
- [Come interrogare le API con Postman](#come-interrogare-le-api-con-postman)
- [Usare le API Istat con un agente AI](#usare-le-api-istat-con-un-agente-ai)
  - [Gli strumenti](#gli-strumenti)
  - [Un prompt per cominciare](#un-prompt-per-cominciare)
  - [Un esempio di sessione](#un-esempio-di-sessione)
  - [Le regole da dare all'agente](#le-regole-da-dare-allagente)
- [Altre banche dati ISTAT accessibili allo stesso modo](#altre-banche-dati-istat-accessibili-allo-stesso-modo)
- [Codici di risposta HTTP](#codici-di-risposta-http)
- [🔧 Troubleshooting](#-troubleshooting)
  - [Errore 413 (Request Entity Too Large)](#errore-413-request-entity-too-large)
  - [Errore 414 (URI Too Long)](#errore-414-uri-too-long)
  - [Errore 400 (Bad Request)](#errore-400-bad-request)
  - [Errore 406 (Not Acceptable)](#errore-406-not-acceptable)
  - [Timeout o lentezza eccessiva](#timeout-o-lentezza-eccessiva)
  - [Dati vuoti o nessun risultato](#dati-vuoti-o-nessun-risultato)
  - [Errore SSL/certificato](#errore-sslcertificato)
  - [Bug `endPeriod` (+1 anno)](#bug-endperiod-1-anno)
  - [Come ottenere aiuto](#come-ottenere-aiuto)
- [Note](#note)
  - [✅ Validazione e test](#-validazione-e-test)
- [Sostieni le nostre attività](#sostieni-le-nostre-attività)
- [Sitografia](#sitografia)
- [Cheatsheet di riferimento](#cheatsheet-di-riferimento)
- [Webinar dedicato](#webinar-dedicato)



## 🚀 Quick Start (5 minuti)

Vuoi iniziare subito? Ecco 3 esempi che puoi copiare e provare immediatamente.

Non hai mai usato il terminale, o sei su Windows? Parti da [Prima di iniziare: curl sul tuo computer](primi-passi.md): come controllare di avere `curl` e come fare il primo test su Windows, macOS e Linux.

### Esempio 1: Il tuo primo dato ISTAT

Scarica l'**ultimo anno disponibile** sugli incidenti stradali a Palermo, in formato **CSV**:

```bash
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053..?lastNObservations=1"
```

**Output:**

```csv
DATAFLOW,FREQ,REF_AREA,DATA_TYPE,RESULT,TIME_PERIOD,OBS_VALUE,...
IT1:41_983(1.0),A,082053,KILLINJ,F,2025,2488,...
IT1:41_983(1.0),A,082053,KILLINJ,M,2025,28,...
IT1:41_983(1.0),A,082053,ROADACC,9,2025,1908,...
```

✅ **Cosa hai fatto:**

- Interrogato dataset `41_983` (Incidenti stradali - comuni), filtrato sul comune di Palermo (`082053`)
- Richiesto formato CSV con header `Accept`
- Limitato all'osservazione più recente di ogni serie con `lastNObservations=1`

`lastNObservations` vale per ogni serie, non per l'intera risposta: senza il filtro su Palermo, `data/41_983?lastNObservations=5` restituisce le ultime 5 osservazioni di tutti i comuni, circa 6,7 MB (prova del 3 dicembre 2026).

### Esempio 2: Trova tutti i dataset disponibili

Scarica l'elenco di **tutti i dataset** ISTAT interrogabili (5051 il 3 dicembre 2026, un file XML di circa 14 MB):

```bash
curl -kL "https://esploradati.istat.it/SDMXWS/rest/dataflow/IT1" > dataflow.xml
```

Apri `dataflow.xml` e cerca dataset di tuo interesse. Ogni `<structure:Dataflow id="...">` è un dataset disponibile.

**Esempio blocco XML:**

```xml
<structure:Dataflow id="41_983" ...>
  <common:Name xml:lang="it">Incidenti, morti e feriti - comuni</common:Name>
  <common:Name xml:lang="en">Road accidents, killed and injured - municipalities</common:Name>
</structure:Dataflow>
```

💡 **Tip:** Puoi consultare [l'elenco CSV già pronto](https://github.com/ondata/guida-api-istat/blob/master/processing/dataflow.csv) invece di processare l'XML.

### Esempio 3: Dati specifici (Palermo, feriti, ultimi 10 record)

Scarica solo i **feriti negli incidenti stradali a Palermo**, ultimi 10 record disponibili:

```bash
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?lastNObservations=10"
```

**Output:**

```csv
DATAFLOW,FREQ,REF_AREA,DATA_TYPE,RESULT,TIME_PERIOD,OBS_VALUE,...
IT1:41_983(1.0),A,082053,KILLINJ,F,2025,2488,...
IT1:41_983(1.0),A,082053,KILLINJ,F,2024,2576,...
IT1:41_983(1.0),A,082053,KILLINJ,F,2023,2503,...
```

✅ **Cosa hai fatto:**

- Applicato filtri dimensionali: `A.082053.KILLINJ.F`
  - `A` = frequenza Annuale
  - `082053` = codice comune Palermo
  - `KILLINJ` = tipo dato, morti e feriti (killed/injured)
  - `F` = feriti
- Richiesto ultimi 10 record con `lastNObservations=10` (in questo caso 10 anni perché frequenza è annuale)

### 🎯 Prossimi passi

Ora che hai visto le API in azione:

1. **Capire come funziona**: Vai a [Come interrogare le API](#come-interrogare-le-api)
2. **Altri esempi pratici**: Vedi [Qualche esempio](#qualche-esempio)
3. **Filtrare per tue esigenze**: Leggi [Applicare dei filtri](#applicare-dei-filtri)
4. **Reference completa**: Consulta [Cheatsheet di riferimento](#cheatsheet-di-riferimento)

💡 **Consiglio**: quando esplori un nuovo dataset, applica sempre un filtro e prova prima con poche osservazioni (vedi [Limitare numero osservazioni](#limitare-numero-osservazioni)).

### 🧪 Testa tutti gli esempi

Tutti gli esempi di questa guida sono stati testati e validati. Puoi eseguire la suite completa di test per verificare che le API siano raggiungibili e funzionanti:

```bash
# Dalla root del repository
./script/test_readme_examples.sh
```

**Cosa testa lo script**:
- ✅ Tutti gli esempi del Quick Start
- ✅ Endpoint metadati (dataflow, datastructure, codelist, availableconstraint)
- ✅ Formati output (CSV, JSON, XML)
- ✅ Filtri temporali e dimensionali
- ✅ Parametri di limitazione (firstN/lastN)

**Output atteso**: `17/17 test superati` in circa 6 minuti: prima di ogni chiamata lo script aspetta 15 secondi, per rispettare il limite di richieste di Istat

Questo è utile anche per:
- 🔍 Verificare che le API ISTAT siano online
- 🐛 Diagnosticare problemi di connessione
- 📚 Vedere esempi concreti di chiamate funzionanti

---

## Perché questa guida

L'**Istituto nazionale di statistica** (ISTAT) consente di accedere ai dati del proprio *warehouse* ([http://dati.istat.it/](http://dati.istat.it/)) in molte modalità. L'accesso via ***API REST*** è poco noto, molto comodo, ma **poco documentato**.<br>
Nella [pagina](https://www.istat.it/it/metodi-e-strumenti/web-service-sdmx) ufficiale dei loro *web service* e nelle guide presenti non c'è alcuna documentazione dedicata.<br>
C'è un riferimento alle "*RESTful API*" in questa pagina <http://sdmx.istat.it/SDMXWS/>.

La mancanza di informazioni in merito e le opportunità che vengono offerte, ci hanno spinto a scrivere questa **guida** non esaustiva, che descrive queste modalità di accesso.

Se vuoi proporre una modifica/integrazione/correzione a questa guida, il testo sta nel [file README.md](https://github.com/ondata/guida-api-istat/blob/master/README.md) del [repository del progetto](https://github.com/ondata/guida-api-istat).

## Specifiche OpenAPI ufficiali

A partire dal 2024, il Team per la Trasformazione Digitale ha pubblicato le **specifiche OpenAPI v3** ufficiali delle API ISTAT SDMX (versione **2.0.0**).
Dal **gennaio 2026** ISTAT espone anche una specifica OpenAPI aggiornata su `esploradati.istat.it` (ambiente HVD).

**Risorse ufficiali:**

- **Specifica OpenAPI ISTAT (HVD)**: `https://esploradati.istat.it/HVD/swagger/v2/sdmx-rest.yaml`
- **Specifica OpenAPI completa (mirror Team Digitale)**: [istat-sdmx-rest.yaml](https://raw.githubusercontent.com/teamdigitale/api-openapi-samples/master/external-apis/istat-sdmx-rest.yaml)
- **Endpoint base corrente**: `https://esploradati.istat.it/SDMXWS/rest`
- **Documentazione ISTAT**: [Web Service SDMX](https://www.istat.it/it/metodi-e-strumenti/web-service-sdmx)
- **Documentazione SDMX REST (sdmx-twg)**: https://github.com/sdmx-twg/sdmx-rest/tree/develop/v2_1/ws/rest/docs

### Esempi HVD (SDMX 3.0 / OpenAPI)

La specifica HVD descrive la sintassi SDMX 3.0 con path diversi dal legacy `/rest` (SDMX 2.1). Gli esempi sotto seguono **la specifica HVD** e usano l’endpoint `/rest/v2`, che è attivo: il 3 dicembre 2026 tutte le chiamate sotto hanno risposto `200`. Dati, dataset e codelist sono gli stessi dell'interfaccia `/rest`, cambia la sintassi delle chiamate. Per l'uso normale questa guida continua a usare `/rest`, che è quella supportata da quasi tutti i client.

```bash
# DATA (SDMX 3.0), con la stessa chiave di filtro di /rest
# il CSV è in formato SDMX-CSV 2.0, con le colonne STRUCTURE, STRUCTURE_ID e ACTION in testa
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=2.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/v2/data/dataflow/IT1/41_983/1.0/A.082053.KILLINJ.F?lastNObservations=2"

# STRUCTURE (dataflow)
curl -kL -H "Accept: application/vnd.sdmx.structure+json;version=2.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/v2/structure/dataflow/IT1/41_983/1.0"

# CODELIST (structure)
curl -kL -H "Accept: application/vnd.sdmx.structure+json;version=2.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/v2/structure/codelist/IT1/CL_FREQ/1.0"

# AVAILABILITY (per componente), in XML
# con Accept JSON (application/vnd.sdmx.structure+json;version=2.0.0) la risposta arriva ma con "data": {} vuoto
curl -kL -H "Accept: application/vnd.sdmx.structure+xml;version=3.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/v2/availability/dataflow/IT1/41_983/1.0/*/REF_AREA"
```

**Nota:** nella OpenAPI HVD non sono previsti `startPeriod`/`endPeriod`; sono invece previsti parametri come `firstNObservations`, `lastNObservations` e `detail`.

Le specifiche OpenAPI documentano in dettaglio:

- Tutti gli endpoint disponibili (data, metadata, availableconstraint)
- Parametri di query con esempi (startPeriod, endPeriod, detail, references)
- Formati di risposta supportati (XML, JSON, CSV, RDF) tramite content negotiation
- Codici di errore HTTP
- Schemi SDMX per periodi temporali

**Nota implementazione**: il formato si sceglie con l'header `Accept`. Per il CSV dei dati funziona anche il parametro `format=csv` nell'URL (verificato il 3 dicembre 2026), vedi [Cambiare formato di output](#cambiare-formato-di-output).

**⚠️ IMPORTANTE - Situazione endpoint (verifica del 3 dicembre 2026):**

L'endpoint ufficiale `https://esploradati.istat.it/SDMXWS/rest` presenta alcuni problemi, segnalati a novembre 2025 dall'ISTAT Contact Centre e verificati con test:

1. **`/rest/v2/data`**: a novembre 2025 non era ancora implementato, il 3 dicembre 2026 risponde (vedi esempi sopra)
2. **`/rest/data`** funzionante, ma con il **bug di `endPeriod`**, che restituisce un anno in più di quello richiesto (ancora presente il 3 dicembre 2026). Dettagli e soluzione in [Bug `endPeriod` (+1 anno)](#bug-endperiod-1-anno)
3. **Performance**: a novembre 2025 le risposte potevano richiedere più di 2 minuti; il 3 dicembre 2026 le chiamate filtrate rispondono in 1-2 secondi, mentre quelle senza filtri sul dataset `41_983` richiedono decine di secondi (21 s e 6,7 MB per `data/41_983?lastNObservations=5`)

**Raccomandazione attuale:**

Usare **endpoint ufficiale** `https://esploradati.istat.it/SDMXWS/rest/data` ma **prestare attenzione al bug `endPeriod`**.

📄 **Dettagli completi bug e workaround**: [processing/note-endpoint-esploradati.md](processing/note-endpoint-esploradati.md)

## Come interrogare le API

L'URL base di accesso ufficiale è `https://esploradati.istat.it/SDMXWS/rest`. Da questo si possono interrogare i **metadati** e i **dati**, con una chiamata `HTTP` in `GET`. Quindi pressoché **da qualsiasi client**.

Sono dati esposti secondo lo standard [**SDMX**](https://sdmx.org/).

### SEP (Single Exit Point)

Il **Single Exit Point** (SEP) è l'interfaccia API esposta da ISTAT per l'accesso machine-to-machine ai dati del database [I.Stat](http://dati.istat.it).

Caratteristiche del SEP:

- **Gratuito e liberamente disponibile**: nessuna autenticazione richiesta
- **Formati multipli**: XML, JSON, CSV, RDF
- **Standard SDMX**: conforme ISO 17369
- **Selezione formato**: tramite HTTP content negotiation (header `Accept`)

Esempio selezione formato:

```bash
# Metadati in JSON
curl -H "Accept: application/vnd.sdmx.structure+json;version=1.0" \
  'https://esploradati.istat.it/SDMXWS/rest/dataflow/IT1/115_333/1.0'

# Dati in JSON
curl -H "Accept: application/json" \
  'https://esploradati.istat.it/SDMXWS/rest/data/IT1,115_333?startPeriod=2018&endPeriod=2018'
```

**Importante**: per limitare il volume delle risposte (che possono superare diversi GB), restringere sempre le query con filtri appropriati.

### Che strumenti usare

Vista la modalità di accesso, basta un *browser*, `wget`, `cURL` e/o qualsiasi modulo/funzione che in un linguaggio di scripting consenta l'accesso `HTTP` in `GET`. Come avere `curl` e fare il primo test su Windows, macOS e Linux è spiegato in [Prima di iniziare: curl sul tuo computer](primi-passi.md).

In alternativa è possibile usare un software di API development e testing, ad esempio `Postman`. Si rimanda al capitolo dedicato: [Come interrogare le API con Postman](#come-interrogare-le-api-con-postman).

### Come è fatto un dataset Istat

Un dataset Istat non è una tabella unica, ma un insieme di oggetti collegati, ognuno con il suo indirizzo nelle API. Si può pensare a un libro: il *dataflow* è la copertina, la *DSD* è l'indice che dice di quali capitoli è fatto, le *codelist* sono i glossari a cui l'indice rimanda. Conoscere questa catena serve a scrivere i filtri nell'ordine giusto e a capire perché un codice a volte non restituisce niente.

Questo è lo schema per il dataset sugli incidenti stradali nei comuni, `41_983`:

```mermaid
flowchart TB
  accTitle: Come è fatto il dataset Istat 41_983
  accDescr: Il dataflow IT1:41_983 punta alla DSD DCIS_INCIDMORFER_COM. La DSD definisce le dimensioni (FREQ, REF_AREA, DATA_TYPE, RESULT, TIME_PERIOD), la misura OBS_VALUE e gli attributi. Ogni dimensione rimanda a un concetto del concept scheme e a una codelist con i codici possibili. Il constraint indica quali codici della codelist sono presenti davvero nel dataflow.
  DF["Dataflow IT1:41_983(1.0)<br/>Incidenti, morti e feriti - comuni"]
  DSD["DSD IT1:DCIS_INCIDMORFER_COM(1.0)<br/>la struttura del dataset"]
  DIM["Dimensioni, in quest'ordine<br/>FREQ, REF_AREA, DATA_TYPE,<br/>RESULT, TIME_PERIOD"]
  OBS["Misura OBS_VALUE<br/>e attributi (stato, unità, note)"]
  CS["Concept scheme<br/>cosa significa una dimensione<br/>es. RESULT = Esito"]
  CL["Codelist<br/>i codici possibili<br/>es. CL_TIPO_DATO22, 7 codici"]
  CC["Constraint<br/>i codici presenti davvero<br/>es. 2 dei 7"]
  DF --> DSD
  DSD --> DIM
  DSD --> OBS
  DIM --> CS
  DIM --> CL
  CL --> CC
  DF -.-> CC
```

Gli oggetti, in breve:

- `dataflow`: il dataset che si interroga, con un ID (`41_983`), un nome e il riferimento alla sua DSD.
- `datastructure` (DSD, *Data Structure Definition*): la struttura. Elenca le dimensioni nell'ordine in cui vanno scritte nel filtro dei dati, la misura (`OBS_VALUE`, il valore) e gli attributi (stato del dato, unità di misura, note).
- `conceptscheme`: il dizionario dei concetti. Dice cosa rappresenta ogni dimensione, per esempio che `DATA_TYPE` è l'"Indicatore" e `RESULT` l'"Esito". In `41_983` i concetti vengono da due concept scheme, `CROSS_DOMAIN` (per esempio `FREQ`, `REF_AREA`, `TIME_PERIOD`) e `TERRIT_DOMAIN` (`DATA_TYPE`, `RESULT`).
- `codelist`: l'elenco dei codici ammessi per una dimensione, con le etichette. Una codelist è condivisa tra più dataset, quindi contiene di solito più codici di quelli usati in un singolo dataset.
- *constraint*: i codici che compaiono davvero nei dati di quel dataset. Si chiede con `availableconstraint`.

Il riferimento `IT1:41_983(1.0)` che compare nelle risposte si legge come agenzia (`IT1`, cioè Istat), ID e versione.

#### Seguire la catena passo per passo

Ogni passaggio è mostrato in due modi: con la chiamata HTTP, qui fatta con `cURL`, e con [opensdmx](https://github.com/ondata/opensdmx), una CLI per le API SDMX che fa le stesse chiamate e mostra il risultato in forma leggibile (si installa con `uv tool install opensdmx`). Gli output sono estratti di risposte reali, del 3 dicembre 2026.

**1. Il dataflow punta alla DSD**

```bash
curl -kL -H "Accept: application/vnd.sdmx.structure+xml;version=2.1" \
  "https://esploradati.istat.it/SDMXWS/rest/dataflow/IT1/41_983"
```

```xml
<structure:Dataflow id="41_983" agencyID="IT1" version="1.0" isFinal="true">
  <common:Name xml:lang="it">Incidenti, morti e feriti - comuni</common:Name>
  <structure:Structure>
    <Ref id="DCIS_INCIDMORFER_COM" version="1.0" agencyID="IT1" package="datastructure" class="DataStructure" />
  </structure:Structure>
</structure:Dataflow>
```

Con opensdmx, `info` legge dataflow e DSD in un colpo solo:

```bash
opensdmx info 41_983 --provider istat
```

```
╭───────────────── Dataset Info ──────────────────╮
│ ID:          41_983                             │
│ Version:     1.0                                │
│ Description: Incidenti, morti e feriti - comuni │
│ Category:    CAT_729_995_97024                  │
│ Structure:   DCIS_INCIDMORFER_COM               │
╰─────────────────────────────────────────────────╯
                        Dimensions
┏━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━┓
┃ dimension_id ┃ position ┃ codelist_id    ┃ description ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━┩
│ FREQ         │ 1        │ CL_FREQ        │ Frequency   │
│ REF_AREA     │ 2        │ CL_ITTER107    │ Territory   │
│ DATA_TYPE    │ 3        │ CL_TIPO_DATO22 │ Data type   │
│ RESULT       │ 4        │ CL_ESITO       │ Result      │
└──────────────┴──────────┴────────────────┴─────────────┘
```

**2. La DSD elenca le dimensioni, con concetto e codelist**

```bash
curl -kL -H "Accept: application/vnd.sdmx.structure+xml;version=2.1" \
  "https://esploradati.istat.it/SDMXWS/rest/datastructure/IT1/DCIS_INCIDMORFER_COM"
```

Ogni dimensione ha una posizione, un concetto e una codelist ([risposta completa](esempi/DCIS_INCIDMORFER_COM.xml)). Questa è la terza:

```xml
<structure:Dimension id="DATA_TYPE" position="3">
  <structure:ConceptIdentity>
    <Ref id="DATA_TYPE" maintainableParentID="TERRIT_DOMAIN" maintainableParentVersion="1.0" agencyID="IT1" package="conceptscheme" class="Concept" />
  </structure:ConceptIdentity>
  <structure:LocalRepresentation>
    <structure:Enumeration>
      <Ref id="CL_TIPO_DATO22" version="1.0" agencyID="IT1" package="codelist" class="Codelist" />
```

La posizione è quella da rispettare nel filtro dei dati: `A.082053..` vuol dire `FREQ=A`, `REF_AREA=082053` (Palermo), tutti i `DATA_TYPE` e tutti i `RESULT`. Il tempo (`TIME_PERIOD`) non va nel filtro, si limita con `startPeriod` e `endPeriod`.

**3. La codelist contiene i codici possibili**

```bash
curl -kL -H "Accept: application/vnd.sdmx.structure+xml;version=2.1" \
  "https://esploradati.istat.it/SDMXWS/rest/codelist/IT1/CL_TIPO_DATO22/1.0"
```

```xml
<structure:Code id="KILLINJ">
  <common:Name xml:lang="en">killed and injured</common:Name>
  <common:Name xml:lang="it">morti e feriti</common:Name>
</structure:Code>
```

La codelist ha 7 codici. opensdmx li elenca e, nella colonna `in_dataflow`, indica quali compaiono davvero nel dataset:

```bash
opensdmx -o csv values 41_983 DATA_TYPE --provider istat
```

```
id,name,in_dataflow
INJUREDINDX,feriti in incidenti stradali - rispetto al totale degli incidenti (valori per cento),false
KILLEDINDX,morti in incidenti stradali - rispetto al totale degli incidenti (valori per cento),false
KILLINJ,morti e feriti,true
ROADACC,incidenti stradali con lesioni alle persone,true
VEHICFLEET,parco veicolare,false
VEHICINV,veicoli coinvolti in incidenti stradali,false
VEHICNEW,veicoli nuovi di fabbrica,false
```

Lo stesso vale per la frequenza. La codelist `CL_FREQ` ([risposta completa](esempi/CL_FREQ.xml)) contiene questi codici:

| ID  | Descrizione               |
| --- | ------------------------- |
| A   | annuale                   |
| B   | business (non supportato) |
| D   | giornaliero               |
| E   | event (non supportato)    |
| H   | semestrale                |
| M   | mensile                   |
| Q   | trimestrale               |
| W   | settimanale               |

Nel dataset `41_983` però c'è solo `A`, annuale.

**4. Il constraint dice quali codici ci sono davvero**

```bash
curl -kL -H "Accept: application/vnd.sdmx.structure+xml;version=2.1" \
  "https://esploradati.istat.it/SDMXWS/rest/availableconstraint/41_983/all/all/DATA_TYPE"
```

```xml
<common:KeyValue id="DATA_TYPE">
  <common:Value>KILLINJ</common:Value>
  <common:Value>ROADACC</common:Value>
</common:KeyValue>
```

```bash
opensdmx -o csv constraints 41_983 DATA_TYPE --provider istat
```

```
id,name
KILLINJ,morti e feriti
ROADACC,incidenti stradali con lesioni alle persone
```

Senza indicare la dimensione (`availableconstraint/41_983`) si ottengono i codici presenti per tutte le dimensioni ([risposta completa](esempi/availableconstraint.xml)). Dei 7 codici della codelist, nel dataset ce ne sono 2. Un filtro con `VEHICINV` (`data/41_983/A.082053.VEHICINV.`) è scritto bene, ma la risposta è `404` con il testo `NoRecordsFound`: per i filtri vanno usati i codici del constraint, non quelli della codelist.

**5. I dati**

Il filtro si costruisce con i codici del constraint, nell'ordine delle dimensioni della DSD: `A` per `FREQ`, `082053` per `REF_AREA`, i due codici presenti `KILLINJ+ROADACC` per `DATA_TYPE`, nessun filtro su `RESULT`.

```bash
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ+ROADACC.?lastNObservations=1"
```

```
DATAFLOW,FREQ,REF_AREA,DATA_TYPE,RESULT,TIME_PERIOD,OBS_VALUE,OBS_STATUS,...
IT1:41_983(1.0),A,082053,KILLINJ,F,2025,2488,,...
IT1:41_983(1.0),A,082053,KILLINJ,M,2025,28,,...
IT1:41_983(1.0),A,082053,ROADACC,9,2025,1908,,...
```

Con l'opzione `--explain`, opensdmx mostra la catena di chiamate che farebbe, senza eseguirle. Quelle segnate `[cached]` sono già nella cache locale, e cambiano da un computer all'altro:

```bash
opensdmx get 41_983 --provider istat --REF_AREA 082053 --last-n 1 --explain
```

```
[cached]      GET https://esploradati.istat.it/SDMXWS/rest/dataflow/IT1
[cached]      GET https://esploradati.istat.it/SDMXWS/rest/datastructure/ALL/DCIS_INCIDMORFER_COM
[would fetch] GET https://esploradati.istat.it/SDMXWS/rest/data/41_983/.082053..?lastNObservations=1
```

Sono gli stessi passaggi: prima il dataflow, poi la DSD per conoscere l'ordine delle dimensioni, infine i dati con il filtro costruito su quell'ordine.

### Accedere ai metadati

Questa è la struttura dell'URL per accedere ai **metadati**:

```
https://esploradati.istat.it/SDMXWS/rest/resource/agencyID/resourceID/version/itemID?queryStringParameters
```

Alcune note:

- `resource` (**obbligatorio**), tipo di risorsa strutturale. Valori principali:
  - `dataflow`, `datastructure`: flussi dati e schemi
  - `codelist`, `conceptscheme`: liste codici e concetti
  - `categoryscheme`, `categorisation`: categorizzazioni
  - `contentconstraint`: vincoli disponibilità dati
- `agencyID`, identificativo agenzia (qui è `IT1`). Multipli con `+` (es. `IT1+ECB`), `all` per tutte
- `resourceID`, ID risorsa. Multipli con `+` (es. `CL_FREQ+CL_CONF_STATUS`), `all` per tutte
- `version`, versione artefatto. Valori: `latest` (ultima produzione), `all` (tutte), o specifica (es. `1.0`)
- `itemID`, ID elemento/gerarchia da restituire
- `queryStringParameters`:
  - `detail`: livello dettaglio metadati (default `full`)
    - `full`: tutte le informazioni disponibili
    - `allstubs`: tutti gli artefatti come stub (solo ID e nome)
    - `referencestubs`: artefatti referenziati come stub
    - `referencepartial`: solo elementi usati (flag isPartial=true)
    - `allcompletestubs`: stub completi con descrizione e annotazioni
    - `referencecompletestubs`: stub completi per artefatti referenziati
  - `references`: artefatti correlati da restituire (default `none`)
    - `none`: nessun riferimento
    - `parents`: artefatti che usano quello richiesto
    - `parentsandsiblings`: parents + artefatti da loro referenziati
    - `children`: artefatti referenziati da quello richiesto
    - `descendants`: riferimenti ricorsivi (tutti i livelli)
    - `all`: combinazione parentsandsiblings + descendants
    - Tipo specifico: es. `codelist`, `datastructure`, `conceptscheme`


Un esempio è quello che restituisce i **`dataflow`**, ovvero l'elenco dei flussi di dati interrogabili.<br>Per averlo restituito l'URL è <https://esploradati.istat.it/SDMXWS/rest/dataflow/IT1>.

Si ottiene in risposta un file XML (qui [una copia salvata della risposta](rawdata/dataflow.xml)), che all'interno contiene dei blocchi come quello sottostante, in cui ai dati su "Incidenti, morti e feriti - comuni" è associato l'id `41_983`.

```xml
<structure:Dataflow id="41_983" agencyID="IT1" version="1.0" isFinal="true">
  <common:Name xml:lang="it">Incidenti, morti e feriti - comuni</common:Name>
  <common:Name xml:lang="en">Road accidents, killed and injured - municipalities</common:Name>
  <structure:Structure>
    <Ref id="DCIS_INCIDMORFER_COM" version="1.0" agencyID="IT1" package="datastructure" class="DataStructure" />
  </structure:Structure>
</structure:Dataflow>
```

Il 3 dicembre 2026 l'elenco dei dataset interrogabili è composto da 5051 elementi (erano circa 450 a maggio 2020), visualizzabili in [questo file CSV](https://github.com/ondata/guida-api-istat/blob/master/processing/dataflow.csv).

### Accedere ai dati

Questa è la struttura dell'URL per accedere ai **dati**:

```
https://esploradati.istat.it/SDMXWS/rest/data/flowRef/key/providerRef?queryStringParameters
```

Alcune note:

- `flowRef` (**obbligatorio**), l'ID del `dataflow` che si vuole interrogare. Formati possibili:
  - Semplice: `115_333` (solo ID)
  - Con agenzia: `IT1,115_333`
  - Con versione: `IT1,115_333,1.2`
- `key`, i parametri dimensionali per filtrare i dati. Sintassi:
  - Chiave completa: `M.DE.000000.ANR` (valori separati da punto)
  - Wildcard: `..000000.ANR` (punto doppio = tutti i valori)
  - OR logico: `A+M.DE.000000.ANR` (simbolo + = valori multipli)
- `providerRef`, l'identificativo dell'agenzia (qui è `IT1`);
- `queryStringParameters`, parametri di query disponibili:

  **Filtri temporali:**
  - `startPeriod`, `endPeriod`: filtro periodo (inclusivo). Formati supportati:
    - ISO 8601: `2020`, `2020-01`, `2020-01-15`
    - SDMX: `2020-Q1` (trimestre), `2020-W01` (settimana), `2020-S1` (semestre), `2020-D001` (giorno)
  - `updatedAfter`: solo dati modificati dopo timestamp (formato ISO 8601 date-time)

  **Limitazione osservazioni:**
  - `firstNObservations`: numero massimo osservazioni dalla più vecchia (es. `firstNObservations=100`)
  - `lastNObservations`: numero massimo osservazioni dalla più recente (es. `lastNObservations=50`)

  **Formato dati:**
  - `dimensionAtObservation`: struttura risposta
    - `TIME_PERIOD` (default): vista time-series
    - ID dimensione: vista cross-sectional
    - `AllDimensions`: vista flat
  - `detail`: quantità informazioni
    - `full` (default): tutti i dati e attributi
    - `dataonly`: solo osservazioni, senza attributi
    - `serieskeysonly`: solo chiavi serie (utile per overview senza scaricare dati)
    - `nodata`: solo metadati e attributi, senza osservazioni

  **Storico:**
  - `includeHistory`: se `true`, include versioni precedenti dei dati

Visto che l'unico parametro obbligatorio è l'ID del *dataflow*, per scaricare quello di sopra sugli incidenti stradali l'URL sarà (**OCCHIO CHE SUL BROWSER pesa**, sono 53 MB di file XML, meglio non fare click e leggerlo soltanto) <https://esploradati.istat.it/SDMXWS/rest/data/41_983>.

### Verificare disponibilità dati (availableconstraint)

Prima di scaricare grandi volumi di dati, è utile verificare quali combinazioni di dimensioni sono effettivamente disponibili.

Endpoint:

```
/availableconstraint/{flow}/{key}/{componentID}?mode={exact|available}
```

Parametri:

- `flow`, `key`: come per endpoint data
- `componentID`: ID dimensione per cui ottenere disponibilità (o `all` per tutte)
- `mode`: tipo di constraint
  - `exact`: valori presenti nei dati che corrispondono alla query
  - `available`: valori validi che possono essere aggiunti alla query corrente

Esempio - verificare disponibilità per tutte le dimensioni:

```bash
curl 'https://esploradati.istat.it/SDMXWS/rest/availableconstraint/115_333/all/all?mode=available'
```

Restituisce ContentConstraint con Cube Region contenente valori disponibili per ogni dimensione.

[`torna su`](#perché-questa-guida)

## Qualche esempio

Per gli esempi sottostanti verrà usata l'*utility* cURL, in quanto disponibile e utilizzabile su qualsiasi sistema operativo.

**NOTA BENE**: scaricando i file in blocco, senza alcun filtro, si ottengono file di **grandi dimensioni**. Pertanto - ove possibile - è consigliato applicare i filtri adeguati ai propri interessi, sia per non avere informazioni ridondanti, che per non stressare il servizio di ISTAT.

### Scaricare i dati in blocco

Il formato di output di default è l'XML.

```bash
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/41_983" >./41_983.xml
```

### Cambiare formato di output

Basta impostare in modo adeguato l'header `HTTP`.

In CSV:

```bash
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" "https://esploradati.istat.it/SDMXWS/rest/data/41_983" >./41_983.csv
```

Per il CSV dei dati si può usare anche il parametro `format=csv`, senza header. Così l'URL si apre direttamente nel browser, per esempio i feriti in incidenti stradali a Bari dal 2023:

<https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.072006.KILLINJ.F?startPeriod=2023&format=csv>

In JSON (dati):

```bash
curl -kL -H "Accept: application/json" "https://esploradati.istat.it/SDMXWS/rest/data/41_983" >./41_983.json
```

In JSON (metadati/strutture):

```bash
# Header specifico per strutture SDMX in JSON
curl -kL -H "Accept: application/vnd.sdmx.structure+json;version=1.0" "https://esploradati.istat.it/SDMXWS/rest/dataflow/IT1/115_333/1.0" >./dataflow.json
```

### Filtrare per periodo temporale

Usare `startPeriod` e `endPeriod` per limitare l'intervallo temporale.

⚠️ **ATTENZIONE BUG `endPeriod`**: il parametro `endPeriod` restituisce un anno in più. Per ottenere dati fino all'anno N, usare `endPeriod=N-1`. Dettagli in [Bug `endPeriod` (+1 anno)](#bug-endperiod-1-anno).

**Formati ISO 8601:**

```bash
# Anno - ATTENZIONE: endPeriod=2021 restituirà dati fino al 2022!
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/41_983?startPeriod=2020&endPeriod=2021" >./41_983_2020-2021.xml

# Mese
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/115_333?startPeriod=2020-01&endPeriod=2020-12" >./115_333_2020.xml

# Giorno
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/115_333?startPeriod=2020-01-01&endPeriod=2020-01-31" >./115_333_gen2020.xml
```

**Formati SDMX:**

```bash
# Trimestre (Q1-Q4)
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/115_333?startPeriod=2020-Q1&endPeriod=2020-Q4" >./115_333_2020_trimestri.xml

# Semestre (S1-S2)
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/115_333?startPeriod=2020-S1&endPeriod=2020-S2" >./115_333_2020_semestri.xml

# Settimana (W01-W53)
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/115_333?startPeriod=2020-W01&endPeriod=2020-W10" >./115_333_2020_settimane.xml
```

### Limitare numero osservazioni

**🚀 STRUMENTO FONDAMENTALE per esplorazione e sviluppo**

I parametri `firstNObservations` e `lastNObservations` sono essenziali per:

- **Test rapidi** prima di download completi (GB di dati)
- **Verifica struttura** senza attendere tempi lunghi
- **Anteprime** per capire se i filtri funzionano
- **Sviluppo** durante creazione query complesse

I limiti valgono **per ogni serie**, non per l'intera risposta. Una serie è una combinazione di valori delle dimensioni, per esempio "Palermo, morti e feriti, feriti". Su un dataset non filtrato le serie sono migliaia: `data/41_983?lastNObservations=5` restituisce le ultime 5 osservazioni di ogni comune, circa 6,7 MB (prova del 3 dicembre 2026). Per un test leggero i limiti vanno quindi usati insieme a un filtro.

```bash
# Prime 3 osservazioni (dalla più vecchia) di una sola serie: Palermo, feriti
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?firstNObservations=3"

# Ultime 10 osservazioni (dalla più recente) della stessa serie: dal 2016 al 2025
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?lastNObservations=10"

# Filtro solo sul comune: le serie di Palermo sono 3, quindi arrivano 3 x 10 osservazioni
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053..?firstNObservations=10"
```

**Best practice:**
1. **Sempre testare** con un filtro e `firstNObservations` o `lastNObservations` bassi prima di download completi
2. **Verificare filtri** con limiti per evitare download errati
3. **Usare `lastNObservations`** per controllare dati più recenti
4. **Rimuovere limiti** solo quando la query è verificata

⚠️ **Attenzione**: Dataset completi possono essere **centinaia di MB o GB** - usa sempre limiti per test!

### Ottenere solo chiavi serie (senza dati)

Parametro `detail=serieskeysonly` restituisce solo elenco serie senza osservazioni (utile per esplorare dataset grandi):

```bash
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/41_983?detail=serieskeysonly" >./41_983_keys.xml
```

### Applicare dei filtri

Per filtrare un *dataflow* bisogna conoscerne la struttura: quali dimensioni ha, in che ordine vanno scritte e quali codici sono presenti nei dati. Come ricavarla, partendo dal *dataflow* fino ai codici disponibili, è spiegato in [Come è fatto un dataset Istat](#come-è-fatto-un-dataset-istat). Qui si vede come usarla per costruire l'URL.

#### Costruire l'URL per filtrare un dataflow, fare una query per attributo

**Come costruire i filtri passo dopo passo:**

1. **Identifica le dimensioni** dal `datastructure` nell'ordine esatto
2. **Crea la stringa filtro** con valori separati da `.` (punto)
3. **Usa `.`** per dimensioni senza filtro, **valore specifico** per quelle filtrate

**Schema URL:**
```
https://esploradati.istat.it/SDMXWS/rest/data/flowRef/dim1.dim2.dim3.dim4.dim5/
```

**Esempio pratico - incidenti stradali:**

Dal `datastructure` `DCIS_INCIDMORFER_COM` abbiamo 4 dimensioni in questo ordine:
1. `FREQ` (frequenza) - posizione 1
2. `REF_AREA` (territorio/comune) - posizione 2
3. `DATA_TYPE` (tipo dato) - posizione 3
4. `RESULT` (esito) - posizione 4

**Caso 1 - Tutti i feriti a Palermo:**
- FREQ: `A` (annuale)
- REF_AREA: `082053` (Palermo)
- DATA_TYPE: `KILLINJ` (morti e feriti)
- RESULT: `F` (ferito; gli altri codici sono `M` morto e `9` totale)

```bash
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F" >palermo_feriti.csv
```

**Caso 2 - Tutti i dati di Palermo (senza filtro su RESULT):**
```bash
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ." >palermo_tutti.csv
```

**Caso 3 - Più comuni con `+`:**
```bash
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053+072006.KILLINJ.F" >palermo_bari_feriti.csv
```

**Regole importanti:**
- **Ordine fisso**: Rispetta sempre l'ordine delle dimensioni dal `datastructure`
- **Numero esatto**: Includi tutte le dimensioni con `.` se non filtrate
- **Valori multipli**: Usa `+` per OR logico nella stessa dimensione
- **Nessun filtro**: Usa `../` per dati completi senza filtri

Il grafico mostra i feriti in incidenti stradali a Palermo dal 2001 al 2018 (dati scaricati nel 2020 con il filtro `A.082053.KILLINJ.F`, file [esempi/filtro_esempio02.csv](esempi/filtro_esempio02.csv)): da 3764 nel 2001 a 2787 nel 2018, lo stesso valore del 2015.

<div id="vis" class="vl-responsive"></div>

<script>
  // carica definizione grafico
  const spec = "./esempi/ISTAT_01.json";
  // renderizza grafico, dopo il caricamento delle librerie Vega (defer)
  document.addEventListener('DOMContentLoaded', () => vegaEmbed('#vis', spec, {theme: "fivethirtyeight"}).then(() => {
    // il menu del grafico è un <summary> con la sola icona: gli serve un nome per i lettori di schermo
    const menu = document.querySelector('#vis summary');
    if (menu) menu.setAttribute('aria-label', 'Menu del grafico: esporta o apri in Vega Editor');
  }));

</script>

<br>

Prima di scaricare, conviene controllare i codici con `availableconstraint` e provare la query su poche osservazioni (vedi [Limitare numero osservazioni](#limitare-numero-osservazioni)). Un esempio completo:

```bash
# 1. Vedi valori disponibili per territorio
curl -kL "https://esploradati.istat.it/SDMXWS/rest/availableconstraint/41_983/all/all/REF_AREA"

# 2. 🔥 Test con pochi record (FONDAMENTALE)
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?firstNObservations=5"

# 3. Download completo se il test è corretto
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F" >palermo_feriti_completo.csv
```

**Filtro temporale aggiuntivo:**

Per limitare il periodo temporale, aggiungi `startPeriod` e/o `endPeriod`:

```bash
# Dati dal 2015 in poi
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?startPeriod=2015" >palermo_feriti_2015.csv

# Solo anno 2022-2023
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?startPeriod=2022&endPeriod=2023" >palermo_feriti_2022_23.csv
```

## Come interrogare le API con Postman

Un'altra modalità per interrogare le API SDMX di Istat potrebbe essere quella di usare [**Postman**](https://www.postman.com/), un *software* di API *development* e *testing*.

[Vincenzo Sciascia](https://www.linkedin.com/in/vincenzosciascia/) ha scritto una guida dedicata (grazie!), che trovate [**in una lunga e ricca sezione dedicata**](./postman.md).

[![Schermata di Postman con la finestra di importazione della collection ISTAT SDMX API](./postman/pics/01_Import_Collection_01.png)](https://ondata.github.io/guida-api-istat/postman.html)

## Usare le API Istat con un agente AI

Un modello linguistico capisce bene una domanda come "quanti feriti in incidenti stradali a Bari negli ultimi anni?", ma non conosce i numeri ufficiali: se glieli si chiede direttamente, può inventarli. Il modo corretto è dividere il lavoro. L'agente fa da bibliotecario: capisce cosa si cerca, trova lo scaffale giusto e compila la richiesta. Il numero però lo legge Istat, attraverso una chiamata alle API che si può controllare e ripetere.

Questa sezione presenta due strumenti pensati per questo, una CLI e un server MCP, e le regole da dare all'agente perché le chiamate siano corrette.

### Gli strumenti

**[opensdmx](https://github.com/ondata/opensdmx)** è una CLI per le API SDMX (Istat, Eurostat, OCSE, BCE e altre), progettata per l'uso agentico: secondo la sua [documentazione di progetto](https://github.com/ondata/opensdmx/blob/main/docs/architecture.md), l'utente principale è un agente AI che legge l'output e compone i comandi un passo alla volta. Funziona con qualsiasi agente in grado di eseguire comandi nel terminale. Si installa con:

```bash
uv tool install opensdmx
```

Le caratteristiche che la rendono adatta a un agente:

- l'help di ogni comando (`opensdmx --help`, `opensdmx get --help`) è scritto come guida d'uso, con esempi: l'agente lo legge prima di usare un comando;
- l'output è testo, CSV o JSON (opzione `-o`), facile da leggere per un modello;
- gli errori dicono cosa correggere. Con un codice che non è nel dataset, la risposta è:

  ```
  HTTP 404:
  https://esploradati.istat.it/SDMXWS/rest/data/41_983/.072006.VEHICINV.?lastNObservations=1
  Hint: check filter values with: opensdmx constraints 41_983
  Hint: no filter set on: FREQ, RESULT — those slots are left as wildcards; set them if the provider rejects the query.
  ```

- `--explain` mostra le chiamate che un comando farebbe, senza eseguirle (vedi [Come è fatto un dataset Istat](#come-è-fatto-un-dataset-istat));
- rispetta da sola il limite di richieste di Istat: aspetta 15 secondi tra una chiamata e l'altra, anche tra comandi lanciati separatamente;
- con `--query-file` salva la richiesta in un file YAML, che `opensdmx run` riesegue identica.

Per una conversazione guidata c'è la skill **[`sdmx-explorer`](https://github.com/ondata/opensdmx/blob/main/skills/sdmx-explorer/SKILL.md)**, che porta l'agente in quattro fasi: trovare i dataset candidati, esplorarne la struttura, spiegarla all'utente e scaricare i dati solo dopo la sua scelta. Si installa con `npx skills add ondata/opensdmx --skill sdmx-explorer` ([istruzioni](https://github.com/ondata/opensdmx/blob/main/docs/skill/README.md)).

**[ISTAT MCP Server](https://github.com/ondata/istat_mcp_server)** porta le API Istat dentro gli assistenti che supportano il protocollo MCP (*Model Context Protocol*), anche quelli che non eseguono comandi nel terminale. Il [README](https://github.com/ondata/istat_mcp_server#mcp-client-configuration) (c'è anche una [versione in italiano](https://github.com/ondata/istat_mcp_server/blob/main/README_IT.md)) ha le istruzioni per Claude Desktop, Claude Code, Gemini CLI, VS Code e Codex CLI. Si installa così (serve Python 3.11 o successivo):

```bash
git clone https://github.com/ondata/istat_mcp_server.git
cd istat_mcp_server
uv sync
```

Poi si registra il server nel client. In Claude Desktop, per esempio, si aggiunge questo blocco al file di configurazione, sostituendo `/path/to/istat_mcp_server` con la cartella in cui si è clonato il repository:

```json
{
  "mcpServers": {
    "istat": {
      "command": "/path/to/istat_mcp_server/.venv/bin/python",
      "args": ["-m", "istat_mcp_server"],
      "cwd": "/path/to/istat_mcp_server"
    }
  }
}
```

Le caratteristiche che lo rendono adatto a un agente:

- espone 8 strumenti; il flusso consigliato è `discover_dataflows` per trovare il dataset, `get_constraints` per i codici disponibili e `get_data` per i dati;
- `get_constraints` restituisce in una sola chiamata le dimensioni del dataset, i codici presenti nei dati e le loro descrizioni;
- `get_territorial_codes` trova i codici dei territori per nome, livello (comune, provincia, regione) o capoluogo: per esempio `Bari` restituisce `072006`;
- `get_data` restituisce i dati in tabella e, sotto, gli URL per ripetere la chiamata (CSV, XML e comando `curl`), così il numero si può controllare;
- con `start_period` ed `end_period` restituisce esattamente gli anni chiesti, anche se Istat ne manda uno in più (vedi [Bug `endPeriod` (+1 anno)](#bug-endperiod-1-anno)). L'URL proposto per ripetere la chiamata però contiene `endPeriod` così com'è, e aperto a mano include anche l'anno in più;
- rispetta il limite di Istat: secondo il README fa al massimo 4 chiamate al minuto e mette in coda le altre; tiene in cache su disco i metadati.

Anche il server MCP ha una skill, **[`istat-mcp`](https://github.com/ondata/istat_mcp_server/tree/main/skills/istat-mcp)**, che guida il modello nel flusso corretto passo per passo. Il README ne consiglia l'installazione ([istruzioni](https://github.com/ondata/istat_mcp_server#skill-recommended)).

### Un prompt per cominciare

Questo prompt, tradotto dall'"Agent quickstart" del README di opensdmx, si incolla in un agente che può eseguire comandi. Fa verificare l'installazione, leggere l'help e fare una prima ricerca, senza scaricare dati.

```text
Aiutami a usare opensdmx (https://github.com/ondata/opensdmx), una CLI Python per trovare e scaricare statistiche ufficiali da Eurostat, ISTAT, OCSE, BCE e altri fornitori SDMX.

1. Controlla `opensdmx --version`. Se è disponibile, usalo senza reinstallarlo. Se manca, controlla che ci siano Python 3.12+ e uv, spiegami cosa manca e chiedimi il permesso prima di installare o modificare qualcosa. L'installazione documentata della CLI è `uv tool install opensdmx`; dopo, controlla di nuovo la versione.
2. Leggi `opensdmx --help` e `opensdmx search --help`. L'help è pensato per gli agenti: usalo come guida principale e leggi l'help di ogni comando prima di usarlo. Per tutto il resto, consulta https://github.com/ondata/opensdmx/blob/main/README.md
3. Fai una prima ricerca limitata: `opensdmx search unemployment --provider eurostat --n 3`. Mostrami gli ID e i titoli reali dei dataset. Sono metadati del catalogo, non dati sulla disoccupazione; la ricerca usa una cache locale, quindi dimmi quanto è aggiornata solo se lo sai. Non scaricare ancora osservazioni.
4. In un unico messaggio, chiedimi quale paese, periodo e tema statistico voglio esplorare, suggerisci due o tre passi successivi utili e proponimi la skill facoltativa sdmx-explorer, se non è già installata: https://github.com/ondata/opensdmx/blob/main/skills/sdmx-explorer/SKILL.md. Non installarla senza la mia approvazione.

Prima di scaricare dati, esamina il dataset scelto con `info` e trova i codici validi per i filtri con `constraints`, non solo con le codelist generali di `values`. Se i constraints non sono disponibili, spiega il limite e segui la strada documentata per quel fornitore; non indovinare mai i codici. Conferma con me i filtri e tieni piccolo il primo download. Controlla unità, frequenza, territorio e destagionalizzazione; distingui le osservazioni mancanti dallo zero e i dati pubblicati dai risultati calcolati.

Mostrami i comandi usati e i loro risultati reali, il fornitore, le date disponibili ed eventuali limiti o errori parziali. Se documentazione, installazione, rete, credenziali o esecuzione non sono disponibili, spiega cosa è bloccato e indica passi manuali sicuri o comandi documentati, dove possibile. Non inventare mai risultati e non dire di aver eseguito un comando che non hai eseguito. Rispondi nella mia lingua.
```

Per partire da Istat, al punto 3 basta cambiare la ricerca, per esempio `opensdmx search "incidenti comuni" --provider istat --n 3`.

### Un esempio di sessione

Alla domanda "quanti feriti in incidenti stradali a Bari negli ultimi anni?", un agente con opensdmx procede così. Gli output sono reali, del 3 dicembre 2026.

Cerca il dataset:

```bash
opensdmx -o csv search "incidenti comuni" --provider istat --n 3
```

```
df_id,df_description,category,score
41_983_DF_DCIS_INCIDMORFER_COM_1,"Incidenti, morti e feriti - comuni",Incidenti stradali,19.66
41_983,"Incidenti, morti e feriti - comuni",CAT_729_995_97024,18.14
41_993_DCIS_VEICOLIPRA_COM_1,Veicoli - Pubblico registro automobilistico - comuni,Incidenti stradali,13.46
```

Due dataflow hanno lo stesso nome: è un caso frequente nel catalogo Istat, e l'agente deve dire quale usa e perché. Qui si usa `41_983`, quello degli esempi di questa guida.

Trova il codice di Bari tra quelli presenti nel dataset e i valori delle altre dimensioni con `info` e `constraints` (vedi [Come è fatto un dataset Istat](#come-è-fatto-un-dataset-istat)):

```bash
opensdmx -o csv values 41_983 REF_AREA --provider istat --grep '^072006$'
```

```
id,name,in_dataflow
072006,Bari,true
```

Scarica i dati e salva la query per poterla rieseguire:

```bash
opensdmx get 41_983 --provider istat --REF_AREA 072006 --DATA_TYPE KILLINJ --RESULT F \
  --start-period 2023 --query-file bari.yaml --out bari.csv
```

```
DATAFLOW,FREQ,REF_AREA,DATA_TYPE,RESULT,TIME_PERIOD,OBS_VALUE,...
IT1:41_983(1.0),A,072006,KILLINJ,F,2023-01-01,2238.0,...
IT1:41_983(1.0),A,072006,KILLINJ,F,2024-01-01,2528.0,...
IT1:41_983(1.0),A,072006,KILLINJ,F,2025-01-01,2676.0,...
```

opensdmx scrive il periodo annuale come data (`2023-01-01`) e il valore come numero decimale (`2238.0`); nella risposta CSV di Istat sono `2023` e `2238`.

Con il server MCP la stessa domanda passa per `get_territorial_codes` (nome `Bari`, livello `comune`, risposta `072006`) e `get_data` (dataflow `41_983`, filtri `REF_AREA=072006`, `DATA_TYPE=KILLINJ`, `RESULT=F`, periodo 2023-2025), che restituisce gli stessi valori: 2238, 2528 e 2676.

Il controllo finale è aprire la chiamata diretta, che dà gli stessi numeri: <https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.072006.KILLINJ.F?startPeriod=2023&format=csv>

### Le regole da dare all'agente

Queste regole valgono con qualsiasi strumento, e conviene scriverle nel prompt o nelle istruzioni dell'agente:

1. **Ogni numero deve venire da una chiamata.** L'agente mostra il comando o l'URL usato, così il dato si può verificare e ripetere.
2. **I codici dei filtri si prendono dal constraint del dataset, non dalla codelist.** Un codice della codelist che non compare nel dataset dà `404 NoRecordsFound` (vedi [Come è fatto un dataset Istat](#come-è-fatto-un-dataset-istat)).
3. **Filtrare sempre, e provare prima con poco.** `lastNObservations` vale per ogni serie: senza filtri, anche `lastNObservations=5` scarica i dati di tutti i comuni.
4. **Rispettare il limite di richieste di Istat.** opensdmx e il server MCP lo fanno da soli; con chiamate dirette va gestito a mano.
5. **Controllare l'ultimo anno quando si usa `endPeriod`.** Istat restituisce un anno in più di quello chiesto (vedi [Bug `endPeriod` (+1 anno)](#bug-endperiod-1-anno)). Il server MCP filtra il risultato e restituisce solo gli anni chiesti; opensdmx invece passa `endPeriod` così com'è, e con `--end-period 2020` restituisce anche il 2021 (prove del 3 dicembre 2026).
6. **Controllare cosa si sta leggendo:** unità di misura, frequenza, territorio, e la differenza tra un dato mancante e uno zero.

[`torna su`](#perché-questa-guida)

## Altre banche dati ISTAT accessibili allo stesso modo

L'Istat - come si legge nella [pagina Istat sul web service SDMX](https://www.istat.it/it/metodi-e-strumenti/web-service-sdmx) - espone nelle stesse modalità anche queste altre 3 banche dati:

- Censimento agricoltura 2010: <http://sdmx.istat.it/WS_CENSAGR/>
- Censimento popolazione e abitazioni 2011: <http://sdmx.istat.it/WS_CENSPOP/>
- Censimento industria e servizi 2011: <http://sdmx.istat.it/WS_CIS/>

A seguire, come esempio, gli *end-point* REST dell'elenco dei *dataflow* (le tabelle esposte) di ciascuna:

- Censimento agricoltura 2010:<http://sdmx.istat.it/WS_CENSAGR/rest/dataflow/IT1/>
- Censimento popolazione e abitazioni 2011: <http://sdmx.istat.it/WS_CENSPOP/rest/dataflow/IT1/>
- Censimento industria e servizi 2011: <http://sdmx.istat.it/WS_CIS/rest/dataflow/IT1/>

## Codici di risposta HTTP

Le API ISTAT SDMX restituiscono i seguenti codici di stato HTTP:

**Successo:**

- `200 OK`: richiesta completata con successo
- `304 Not Modified`: contenuto non modificato (con header `If-Modified-Since`)

**Errori client:**

- `400 Bad Request`: sintassi query non valida
- `404 Not Found`: nessun dato corrisponde alla richiesta; sui dati la risposta contiene il testo `NoRecordsFound` (vedi [Dati vuoti o nessun risultato](#dati-vuoti-o-nessun-risultato))
- `406 Not Acceptable`: formato richiesto non supportato
- `413 Request Entity Too Large`: risposta troppo grande (ridurre scope query)
- `414 URI Too Long`: URL troppo lungo (semplificare filtri)

**Errori server:**

- `500 Internal Server Error`: errore generico server
- `503 Service Unavailable`: servizio temporaneamente non disponibile

**Best practice:**

- Usare `If-Modified-Since` header per ridurre traffico (risposta 304 se nessun cambiamento)
- Limitare sempre query con filtri temporali e dimensionali per evitare 413/414
- In caso 503, implementare retry con backoff esponenziale

## 🔧 Troubleshooting

Questa sezione raccoglie i problemi più comuni nell'uso delle API e le relative soluzioni.

### Errore 413 (Request Entity Too Large)

**Sintomo**: La richiesta viene rifiutata perché la risposta sarebbe troppo grande.

```bash
curl: (22) The requested URL returned error: 413
```

**Causa**: Stai richiedendo troppi dati senza filtri adeguati.

**Soluzione**:

1. **Applica filtri temporali** per limitare il periodo:
   ```bash
   # ❌ EVITA: scarica tutto il dataset
   curl "https://esploradati.istat.it/SDMXWS/rest/data/41_983"

   # ✅ USA: limita agli ultimi 3 anni
   curl "https://esploradati.istat.it/SDMXWS/rest/data/41_983?startPeriod=2021"
   ```

2. **Usa parametri di limitazione** per test:
   ```bash
   # Prima testa con pochi record
   curl -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
     "https://esploradati.istat.it/SDMXWS/rest/data/41_983?firstNObservations=100"
   ```

3. **Applica filtri dimensionali** per selezionare solo i dati necessari:
   ```bash
   # Filtra per territorio specifico (es. solo Palermo)
   curl "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F"
   ```

### Errore 414 (URI Too Long)

**Sintomo**: L'URL costruito è troppo lungo.

```bash
curl: (22) The requested URL returned error: 414
```

**Causa**: Troppi filtri nell'URL (es. centinaia di comuni separati da `+`).

**Soluzione**:

1. **Riduci il numero di filtri OR**: invece di `comune1+comune2+comune3+...+comune200`, dividi in più richieste
2. **Usa filtri più ampi**: filtra per provincia/regione invece di singoli comuni
3. **Considera query multiple**: fai più richieste separate e aggrega i risultati

```bash
# ❌ EVITA: troppi comuni in una query
curl "...data/41_983/A.001001+001002+001003+...+008000.KILLINJ.F"

# ✅ USA: dividi in query multiple
curl "...data/41_983/A.001001+001002+001003.KILLINJ.F" > parte1.csv
curl "...data/41_983/A.002001+002002+002003.KILLINJ.F" > parte2.csv
```

### Errore 400 (Bad Request)

**Sintomo**: La sintassi della query non è valida.

```bash
curl: (22) The requested URL returned error: 400
```

**Cause comuni**:

1. **Ordine errato delle dimensioni** nel filtro
2. **Numero sbagliato di dimensioni** (troppo poche o troppe)
3. **Codici non validi** per le dimensioni
4. **Formato periodo errato**

**Soluzione**:

```bash
# 1. Verifica l'ordine corretto delle dimensioni dal datastructure
curl "https://esploradati.istat.it/SDMXWS/rest/datastructure/IT1/DCIS_INCIDMORFER_COM/"

# 2. Verifica i codici disponibili con availableconstraint
curl "https://esploradati.istat.it/SDMXWS/rest/availableconstraint/41_983"

# 3. Usa sempre il formato corretto: FREQ.REF_AREA.DATA_TYPE.RESULT
# ❌ ERRATO: dimensioni nell'ordine sbagliato
curl "...data/41_983/082053.A.F.KILLINJ"

# ✅ CORRETTO: ordine dal datastructure
curl "...data/41_983/A.082053.KILLINJ.F"
```

### Errore 406 (Not Acceptable)

**Sintomo**: Il formato richiesto non è supportato.

```bash
curl: (22) The requested URL returned error: 406
```

**Causa**: Header `Accept` non valido o formato non supportato dall'endpoint.

**Soluzione**:

```bash
# ❌ EVITA: formato non supportato
curl -H "Accept: application/xml+custom" "..."

# ✅ USA: formati supportati
# CSV (dati)
curl -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" "..."

# JSON semplificato (dati)
curl -H "Accept: application/json" "..."

# JSON strutture (metadati)
curl -H "Accept: application/vnd.sdmx.structure+json;version=1.0" "..."

# XML (default, ometti header Accept)
curl "..."
```

### Timeout o lentezza eccessiva

**Sintomo**: La richiesta impiega troppo tempo o va in timeout.

**Causa**: Dataset troppo grande o server sovraccarico.

**Soluzione**:

1. **Testa sempre prima con un filtro e pochi dati** (vedi [Limitare numero osservazioni](#limitare-numero-osservazioni)):
   ```bash
   # Una sola serie, ultima osservazione
   curl -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
     "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?lastNObservations=1"
   ```

2. **Usa `detail=serieskeysonly` per esplorare**:
   ```bash
   # Ottieni solo l'elenco delle serie senza dati (molto più veloce)
   curl "https://esploradati.istat.it/SDMXWS/rest/data/41_983?detail=serieskeysonly"
   ```

3. **Applica filtri prima di scaricare**:
   ```bash
   # Filtra per periodo e territorio prima del download completo
   curl "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053..?startPeriod=2020"
   ```

4. **Aumenta il timeout di curl**:
   ```bash
   # Timeout di 5 minuti invece dei 30 secondi default
   curl --max-time 300 "..."
   ```

### Dati vuoti o nessun risultato

**Sintomo**: La richiesta non restituisce dati. Sui dati il servizio risponde `404` con il testo `NoRecordsFound`, per esempio quando nel filtro c'è un codice che esiste nella codelist ma non nel dataset (vedi [Come è fatto un dataset Istat](#come-è-fatto-un-dataset-istat)). Su `availableconstraint`, con un header `Accept` sbagliato, la risposta arriva ma è vuota (vedi sotto).

**Causa**: I filtri applicati non corrispondono a dati esistenti, oppure è stato usato un header `Accept` errato.

> **Attenzione**: l'endpoint `availableconstraint` con header `Accept: application/json` generico restituisce `"data": {}` (vuoto). Per ottenere i dati in JSON, usare l'header specifico SDMX: `Accept: application/vnd.sdmx.structure+json; version=1.0`. Senza header `Accept`, la risposta è in XML (sempre funzionante).

**Soluzione**:

1. **Verifica la disponibilità** con `availableconstraint`:
   ```bash
   # XML (default, funziona sempre)
   curl "https://esploradati.istat.it/SDMXWS/rest/availableconstraint/41_983"

   # JSON (usare header SDMX specifico, NON application/json)
   curl -H "Accept: application/vnd.sdmx.structure+json; version=1.0" \
     "https://esploradati.istat.it/SDMXWS/rest/availableconstraint/41_983"
   ```

2. **Testa senza filtri dimensionali**:
   ```bash
   # Prima verifica che il dataset contenga dati
   # attenzione: lastNObservations vale per ogni serie, qui la risposta è di circa 6,7 MB
   curl -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
     "https://esploradati.istat.it/SDMXWS/rest/data/41_983?lastNObservations=5"
   ```

3. **Controlla il periodo temporale**:
   ```bash
   # ❌ Periodo troppo vecchio o futuro
   curl "...?startPeriod=1900&endPeriod=1910"

   # ✅ Usa lastNObservations per vedere i dati più recenti
   curl "...?lastNObservations=10"
   ```

### Errore SSL/certificato

**Sintomo**: Errore di verifica certificato SSL.

```bash
curl: (60) SSL certificate problem: certificate verify failed
```

**Soluzione**:

```bash
# Opzione -k per ignorare verifica certificato (solo per test)
curl -kL "https://esploradati.istat.it/SDMXWS/rest/data/41_983"

# NOTA: in produzione, meglio configurare certificati corretti
```

### Bug `endPeriod` (+1 anno)

**Sintomo**: Il parametro `endPeriod` restituisce un anno in più rispetto a quanto richiesto.

**Causa**: bug dell'endpoint ISTAT, segnalato dall'ISTAT Contact Centre a novembre 2025 e ancora presente il 3 dicembre 2026. Con i feriti in incidenti stradali a Palermo:

- `endPeriod=2020` restituisce i dati fino al 2021
- `endPeriod=2019` restituisce i dati fino al 2020
- `startPeriod=2018&endPeriod=2020` restituisce 2018, 2019, 2020 e 2021, anche scrivendo `endPeriod=2020-12-31`

**Soluzione - Workaround**:

```bash
# ❌ PROBLEMA: per ottenere dati fino al 2020, NON usare endPeriod=2020
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?endPeriod=2020"
# Restituisce dati fino al 2021! ⚠️

# ✅ WORKAROUND: per dati fino al 2020, usa endPeriod=2019
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?endPeriod=2019"

# ✅ ALTERNATIVA: per gli anni più recenti, usa lastNObservations invece di endPeriod
curl -kL -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" \
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?lastNObservations=10"
```

Dopo ogni download con `endPeriod` conviene controllare l'ultimo anno presente nei dati.

### Come ottenere aiuto

Se il problema persiste:

1. **Verifica gli esempi funzionanti** nel [Quick Start](#-quick-start-5-minuti)
2. **Esegui la suite di test** per verificare che le API siano raggiungibili:
   ```bash
   ./script/test_readme_examples.sh
   ```
   Questo script testa automaticamente gli esempi principali della guida (17 test in circa 6 minuti) e ti dice esattamente cosa funziona e cosa no.
3. **Crea una issue** su GitHub: <https://github.com/ondata/guida-api-istat/issues>
4. **Consulta la documentazione SDMX** ufficiale: <https://github.com/sdmx-twg/sdmx-rest>

[`torna su`](#perché-questa-guida)

## Note

Questa guida è stata redatta **leggendo** la **documentazione** - non di ISTAT - presente **in altri siti** che documentano l'accesso REST a servizi SDMX. Il primo da cui siamo partiti è la [guida delle API](https://data.oecd.org/api/sdmx-json-documentation/) di accesso ai dati de l'"Organisation for Economic Co-operation and Development" (OECD).<br>
Se userete queste API, l'invito è quello di approfondire tramite una o più delle risorse in [sitografia](#sitografia).

### ✅ Validazione e test

**Gli esempi principali di questa guida sono verificati da uno script automatico.**

È disponibile uno script automatico che testa tutti gli esempi del README:

```bash
./script/test_readme_examples.sh
```

**Lo script verifica**:
- ✅ Quick Start (3 esempi)
- ✅ Metadati (dataflow, datastructure, codelist, availableconstraint)
- ✅ Formati output (CSV, JSON, XML), compreso il parametro `format=csv`
- ✅ Filtri temporali (startPeriod, endPeriod), compreso il controllo che il bug di `endPeriod` sia ancora presente
- ✅ Parametri limitazione (firstN/lastN, detail=serieskeysonly)
- ✅ Filtri dimensionali (singoli e multipli con OR)

**Risultato atteso**: `17/17 test superati` in circa 6 minuti: prima di ogni chiamata lo script aspetta 15 secondi, per rispettare il limite di richieste di Istat

Questo strumento è utile per:
- 🔍 Verificare che le API ISTAT siano online e raggiungibili
- 🐛 Diagnosticare problemi di connessione o configurazione
- 📚 Vedere esempi concreti di chiamate funzionanti
- ✅ Validare modifiche alla guida

In ultimo, la cosa più importante: **chiediamo a ISTAT di documentare l'accesso alle loro API in modalità RESTful**.

## Sostieni le nostre attività

Se vuoi **sostenere** le nostre **attività**, puoi farlo [donando il tuo **5x1000**](https://sostieni.ondata.it/).

## Sitografia

**ISTAT e specifiche ufficiali:**

- Specifiche OpenAPI v3 ISTAT (HVD) <https://esploradati.istat.it/HVD/swagger/v2/sdmx-rest.yaml>
- Specifiche OpenAPI v3 ufficiali ISTAT SDMX REST API v2.0.0 (mirror Team Digitale) <https://raw.githubusercontent.com/teamdigitale/api-openapi-samples/master/external-apis/istat-sdmx-rest.yaml>
- I.Stat data warehouse <http://dati.istat.it/>
- Pagina dei Web Service di ISTAT <https://www.istat.it/it/metodi-e-strumenti/web-service-sdmx>
- Registro delle meta informazione dei dati statistici di diffusione di ISTAT in formato SDMX <http://sdmx.istat.it/sdmxMetaRepository/>

**Standard SDMX e guide:**

- SDMX RESTful web services specification <https://github.com/sdmx-twg/sdmx-rest>
- SDMX Technical Standards Working Group <https://github.com/sdmx-twg>
- sdmx-rest Tips for consumers <https://github.com/sdmx-twg/sdmx-rest/wiki/Tips-for-consumers>
- SDMX 2.1 Web services guidelines 2013 <https://sdmx.org/wp-content/uploads/SDMX_2-1-1-SECTION_07_WebServicesGuidelines_2013-04.pdf>
- How to build a rest query to retrieve eurostat data <https://ec.europa.eu/eurostat/web/sdmx-web-services/a-few-useful-points>

[`torna su`](#perché-questa-guida)

## Cheatsheet di riferimento

Lo **SDMX Technical Standards Working Group** ha creato un [*cheatsheet*](https://github.com/sdmx-twg/sdmx-rest/raw/master/v2_1/ws/rest/docs/rest_cheat_sheet.pdf) molto leggibile e didattico, da cui abbiamo preso fortemente spunto. Lo riportiamo a seguire.<br>
**NOTA BENE**: alcune delle opzioni di sotto potrebbero essere non attive presso l'*endpoint* di ISTAT.

**Structural metadata queries:**<br>`https://esploradati.istat.it/SDMXWS/rest/resource/agencyID/resourceID/version/itemID?queryStringParameters`

| Path parameter | Description | Default |
| --- | --- | --- |
| **resource** (mandatory) | The type of metadata to be returned. Values: datastructure, metadatastructure, categoryscheme, conceptscheme, codelist, hierarchicalcodelist, organisationscheme, agencyscheme, dataproviderscheme, dataconsumerscheme, organisationunitscheme, dataflow, metadataflow, reportingtaxonomy, provisionagreement, structureset, process, categorisation, contentconstraint, attachmentconstraint, actualconstraint, allowedconstraint, structure | |
| **agencyID** | Agency maintaining the artefact (e.g.: SDMX) | all |
| **resourceID** | Artefact ID (e.g.: CL\_FREQ) | all |
| **version** | Arterfact version (e.g.: 1.0) | latest |
| **itemID** | ID of the item (for item schemes) or hierarchy (for hierarchical codelists) to be returned. | all |
| **detail** | Desired amount of information. Values: allstubs, referencestubs, allcompletestubs, referencecompletestubs, referencepartial, full. | full |
| **references** | References to be returned with the artefact. Values: none, parents, parentsandsiblings, children, descendants, all, any type of resource. | none |

**Data queries:**<br>`https://esploradati.istat.it/SDMXWS/rest/data/flowRef/key/providerRef?queryStringParameters`

| Path parameter | Description | Default |
| --- | --- | --- |
| **flowRef** (mandatory) | Dataflow ref (e.g. 41_983, etc.) | |
| **key** | Key of the series to be returned (e.g: D.NOK.EUR.SP00.A). Wildcarding (e.g: D..EUR.SP00.A) and OR (e.g: D.NOK+RUB.EUR.SP00.A) supported. | all |
| providerRef | Data provider (e.g.: IT1) | all |
| **startPeriod** | Start period (inclusive). ISO8601 (e.g. 2014-01) or SDMX reporting period (e.g. 2014-Q3). | |
| **endPeriod** | ⚠️ **BUG**: restituisce sempre anno+1. Per anno N usare N-1. ISO8601 (e.g. 2014-01-01) or SDMX reporting period (e.g. 2014-W53). | |
| **updatedAfter** | Last time the query was performed. Used to retrieve deltas. Must be percent-encoded (e.g.: 2009-05-15T14%3A15%3A00%2B01%3A00) | |
| **firstNObservations** | Maximum number of observations starting from the first observation | |
| **lastNObservations** | Maximum number of observations counting back from the most recent observation | |
| **dimensionAtObservation** | Id of the dimension attached at the observation level | TIME_PERIOD |
| **detail** | Desired amount of information to be returned. Values: full, dataonly, serieskeysonly, nodata | full |
| **includeHistory** | Whether to return vintages | false |


**Useful HTTP headers**

| Headers | Description |
| --- | --- |
| If-Modified-Since | Get the data only if something has changed |
| Accept | Select the desired format |
| Accept-Encoding | Compress the response |

**Supported formats**

**Nota**: il formato si sceglie con l'header `Accept`; per il CSV dei dati funziona anche il parametro `format=csv` nell'URL (verificato il 3 dicembre 2026).

| Formats | Syntax | Testato ✅ |
| --- | --- | --- |
| SDMX-ML Generic Data | application/vnd.sdmx.genericdata+xml;version=2.1 | |
| SDMX-ML StructureSpecific Data | application/vnd.sdmx.structurespecificdata+xml;version=2.1 | |
| SDMX-JSON Data (semplificato) | application/json | ✅ |
| SDMX-JSON Data (completo) | application/vnd.sdmx.data+json;version=1.0.0 | |
| SDMX-CSV Data | application/vnd.sdmx.data+csv;version=1.0.0 | ✅ |
| SDMX-ML Structure | application/vnd.sdmx.structure+xml;version=2.1 | |
| SDMX-JSON Structure | application/vnd.sdmx.structure+json;version=1.0.0 | ✅ |
| SDMX-ML Schemas | application/vnd.sdmx.schema+xml;version=2.1 | |
| SDMX-ML Generic Metadata | application/vnd.sdmx.genericmetadata+xml;version=2.1 | |
| SDMX-ML StructureSpecific Meta | application/vnd.sdmx.structurespecificmetadata+xml;version=2.1 | |


**Period formats**

|Period|Format|
|--- |--- |
|Daily/Business|YYYY-MM-DD|
|Weekly|YYYY-W[01-53]|
|Monthly|YYYY-MM|
|Quarterly|YYYY-Q[1-4]|
|Semi-annual|YYYY-S[1-2]|
|Annual|YYYY|

**Useful response codes**

|Code| Description |
|--- |--- |
|200 (OK)|Life is good|
|304 (No change)|No change since the timestamp supplied in the If-Modified-Since header|
|400 (Syntax error)|Your query checking you must|
|401 (Login needed)|Only available on a need to know basis|
|403 (Semantic error)|The syntax of the query is OK but it makes no sense anyway. Tolerated only on April Fools|
|404 (Not found)|No results. Mostly harmless, especially if you used updatedAfter|
|406 (Invalid format)|Not a supported format. No worries, SDMX is all you need|
|413 (Results too large)|You know greed is a sin, right?|
|414 (URI too long)|Write short sentences|
|500 (Server error)|Someone somewhere is having a bad day|
|501 (Not implemented)|Feature coming soon in a web service near you|
|503 (Unavailable)|Try again later.|

---

<a rel="license" href="https://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licenza Creative Commons CC BY-SA 4.0" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />Questa guida è distribuita con Licenza <a rel="license" href="https://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribuzione - Condividi allo stesso modo 4.0 Internazionale</a>.

[`torna su`](#perché-questa-guida)

## Webinar dedicato

Il 14 maggio 2020 è stato organizzato un webinar dal titolo [Le API sui dati statistici di Istat e il progetto SDMX](https://www.youtube.com/watch?v=0OfsXybrweI), con Fabio Spagnuolo (Istat), Vincenzo Patruno (Istat e vicepresidente di onData) e Andrea Borruso (presidente di onData).

<iframe title="Webinar: Le API sui dati statistici di Istat e il progetto SDMX (video YouTube)" width="560" height="315" src="https://www.youtube.com/embed/0OfsXybrweI" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Le slide <https://docs.google.com/presentation/d/1pwGvIpynD6NbPyyodS7a_nUiUoAcwwaLc7H-NlVpnpk/present#slide=id.p1>
