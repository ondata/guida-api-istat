# Changelog

## 2026-12-03

### Nuova sezione "Come è fatto un dataset Istat"

**README:**

- Nuova sezione prima di "Accedere ai metadati": catena dataflow -> DSD -> dimensioni -> concept scheme/codelist -> constraint, esempio `41_983`
- Ogni passaggio in doppio: chiamata `cURL` e comando opensdmx, con output reali del 2026-12-03
- Schema in Mermaid

**Layout:**

- `_layouts/default.html`: script che disegna i blocchi ```` ```mermaid ```` con `mermaid@12.3.0` (jsDelivr), caricato solo se la pagina ne contiene

**Test eseguiti (2026-12-03, 12:08-12:18 UTC):**

- `dataflow/IT1/41_983`, `datastructure/IT1/DCIS_INCIDMORFER_COM`, `conceptscheme/IT1/TERRIT_DOMAIN/1.0`, `codelist/IT1/CL_TIPO_DATO22/1.0`, `availableconstraint/41_983/all/all/DATA_TYPE`, `data/41_983/A.082053..?lastNObservations=1` → 200
- `data/41_983/A.082053.VEHICINV.?lastNObservations=1` → 404 `NoRecordsFound` (codice nella codelist ma non nel dataset)
- Rendering Mermaid: sezione convertita con kramdown GFM + rouge e aperta in browser a 420 e 1280 px, diagramma disegnato, nessun errore in console, nessuno scorrimento orizzontale. Non ancora verificato sul sito pubblicato

### Grafico Vega-Lite e sezione SDMX 3.0 / HVD (verifiche 12:45-12:47 UTC)

- Grafico in "Costruire l'URL": `vegaEmbed` partiva prima delle librerie caricate con `defer` (`ReferenceError`); ora parte su `DOMContentLoaded`. Provato su copia locale della pagina pubblicata: grafico disegnato, nessun errore in console. I dati del grafico (`esempi/filtro_esempio02.csv`) sono fermi al 2018
- `/rest/v2` attivo: `v2/data/.../41_983/1.0/A.082053.KILLINJ.F` (200, SDMX-CSV 2.0), `lastNObservations`, `v2/structure/dataflow`, `v2/structure/codelist` (200, JSON 2.0.0). Tolto "non ancora implementato"; esempio dati v2 filtrato (era `/1.0/*`, tutto il dataset)
- `v2/availability`: con Accept JSON risponde 200 ma `"data": {}`; con `application/vnd.sdmx.structure+xml;version=3.0.0` risponde 200 con i valori (9,8 s). Esempio aggiornato all'header XML
- Bug `endPeriod` ancora presente: `startPeriod=2018&endPeriod=2020` restituisce anche il 2021, pure con `endPeriod=2020-12-31`
- Nota sulle prestazioni aggiornata con i tempi misurati

### Mermaid sul sito pubblicato (verifica dopo il push, build 57dd247 alle 12:35 UTC)

- Il pulsante "Copia" del sito sta dentro il `<pre>`: il suo testo finiva nel sorgente del diagramma e veniva disegnato come nodo. Ora lo script legge solo il `<code>`
- `overflow-wrap: anywhere` su `.content-article p` (commit 606d80f) spezzava a metà gli identificativi nelle etichette Mermaid, che sono `<p>`: eccezione in `assets/css/style.css` per `.content-article .mermaid p`
- Errore già presente prima di queste modifiche: `ReferenceError: vegaEmbed is not defined` nel grafico Vega-Lite di "Costruire l'URL" (lo script inline parte prima delle librerie Vega caricate con `defer`)

### Correzioni collegate (verificate dal vivo il 2026-12-03, 12:22-12:26 UTC)

- Indice in testa al README: aggiunte le due voci della nuova sezione
- Snippet XML del dataflow (2 occorrenze): tolto `urn=`, `isFinal="true"`, come nella risposta di oggi
- "Schema dati": sostituita la DSD del 2020 (`ESITO`, `ITTER107`, `TIPO_DATO`, `SELECT_TIME`) con quella attuale (`FREQ`, `REF_AREA`, `DATA_TYPE`, `RESULT`, `TIME_PERIOD`); rimando alla nuova sezione
- `esempi/DCIS_INCIDMORFER_COM.xml`, `esempi/availableconstraint.xml`, `esempi/CL_FREQ.xml`: sostituiti con le risposte di oggi (erano del maggio 2020)
- Quick Start, Esempio 1: `data/41_983?lastNObservations=5` risponde 200 ma pesa 6,7 MB (`lastNObservations` vale per ogni serie); sostituito con `data/41_983/A.082053..?lastNObservations=1`, con nota
- Quick Start, Esempio 2: URL spezzato da un a capo (`.../dataflow` + `/IT1`), ricomposto; numero dataset 5051 (erano circa 450)
- Quick Start, Esempio 3: output aggiornato al 2025
- "Costruire l'URL": `KILLINJ` è "morti e feriti" (non "incidenti"), `RESULT` è l'esito (`M` morto, `F` ferito, `9` totale, da `CL_ESITO`)
- Esplorazione: `availableconstraint/41_983/REF_AREA` dà 500 ("Not enough key values in query, expecting 4 got 1"), corretto in `availableconstraint/41_983/all/all/REF_AREA` (200)
- Troubleshooting "Dati vuoti": il sintomo è `404 NoRecordsFound`; nota sul peso della chiamata senza filtri

## 2026-01-08

### HVD/OpenAPI: aggiornamento riferimenti e esempi

**README:**

- Aggiunta risorsa OpenAPI HVD (`https://esploradati.istat.it/HVD/swagger/v2/sdmx-rest.yaml`)
- Inserita sezione esempi HVD (SDMX 3.0 / OpenAPI)
- Nota su parametri disponibili (no startPeriod/endPeriod in HVD)

**Note endpoint:**

- Aggiornata nota `processing/note-endpoint-esploradati.md` con link HVD e data (gennaio 2026)

**Test eseguiti:**

- `https://esploradati.istat.it/HVD/rest/v2` (HEAD) → 405 (Allow: GET)
- `https://esploradati.istat.it/HVD/rest/v2/structure/dataflow/IT1/41_983/1.0` → 404
- `https://esploradati.istat.it/HVD/rest/v2/data/dataflow/IT1/41_983/1.0/*` → 404

## 2025-11-17 (sera - parte 2)

### Aggiunta sezione Quick Start

**Obiettivo UX:** Permettere a nuovo utente di testare API in 5 minuti

**Contenuto Quick Start (righe 36-123):**

- 3 esempi pratici copy-paste pronti all'uso:
  1. Primo dato ISTAT (ultimi 5 record incidenti, CSV)
  2. Elenco tutti dataset disponibili (dataflow)
  3. Dati specifici filtrati (Palermo, feriti, 10 anni)
- Output esempio per ogni comando
- Spiegazione "Cosa hai fatto" dopo ogni esempio
- Link navigazione "Prossimi passi" a sezioni approfondimento
- Consiglio best practice su uso `firstNObservations`/`lastNObservations`

**Modifiche struttura:**

- TOC: aggiunta voce "🚀 Quick Start (5 minuti)" in prima posizione
- Posizionamento: subito dopo TOC, prima di "Perché questa guida"
- Emoji 🚀 per visibilità immediata

**Test eseguiti:**

- ✅ Esempio 1: restituisce CSV con ultimi 5 record
- ✅ Esempio 2: restituisce XML dataflow list
- ✅ Esempio 3: restituisce CSV filtrato Palermo feriti 10 anni

**Impatto UX:** Utente può vedere API funzionanti immediatamente senza leggere teoria

**File documentazione:**

- `docs/suggerimenti-ux-readme.md`: analisi completa UX con altri suggerimenti

## 2025-11-17 (sera - parte 1)

### Test e correzioni README

**Test endpoint eseguiti:**

- ✅ Endpoint metadati (dataflow) - funzionante
- ✅ Formato CSV per dati - funzionante
- ✅ Formato JSON per dati (`application/json`) - funzionante
- ✅ Formato JSON per metadati (`application/vnd.sdmx.structure+json`) - funzionante
- ✅ Parametri `firstNObservations` / `lastNObservations` - funzionanti
- ✅ Filtri dimensionali con chiavi - funzionanti
- ✅ Operatore OR con `+` - funzionante
- ❌ **Bug critico confermato**: `endPeriod` restituisce sempre anno+1

**Correzioni applicate README:**

- Sezione "Situazione endpoint": descrizione dettagliata bug `endPeriod` con esempi pratici
- Sezione "Filtrare per periodo temporale": aggiunto avviso prominente sul bug
- Cheatsheet: aggiunto warning su parametro `endPeriod` nella tabella
- Cheatsheet: corretta colonna formati con indicazione formati testati ✅
- Cheatsheet: aggiunta nota su selezione formato solo via header `Accept`

**File creati:**

- `processing/test-report-2025-11-17.md`: report completo test con metodologia e risultati

**Raccomandazione workaround bug:** Per dati fino anno N usare `endPeriod=N-1`

## 2025-11-17 (mattina)

### Aggiornamento guida con specifiche OpenAPI v2.0.0

**Documentazione:**

- Aggiunta sezione "Specifiche OpenAPI ufficiali" con link spec YAML Team Digitale
- Documentato endpoint v2.0.0: `https://esploradati.istat.it/SDMXWS/rest`
- Aggiunta sezione SEP (Single Exit Point) con caratteristiche
- Aggiunta nota implementazione: parametro `format` non supportato, solo header `Accept`

**Parametri query espansi:**

- Metadati: detail (allstubs, referencepartial, ecc.), references (none, parents, children, descendants)
- Dati: flowRef (formati), key (wildcarding .. e +)
- Filtri temporali: startPeriod, endPeriod (ISO 8601 + SDMX Q1, W01, S1)
- Limitazione: firstNObservations, lastNObservations
- Formato: dimensionAtObservation, detail (full, dataonly, serieskeysonly, nodata)
- Storico: includeHistory

**Nuovi endpoint:**

- Documentato availableconstraint (verificare disponibilità dati)

**Codici HTTP:**

- Documentati codici successo (200, 304) ed errori (400, 406, 413, 414, 500, 503)
- Aggiunte best practice

**Esempi pratici:**

- Filtrare per periodo temporale (ISO 8601 e SDMX)
- Limitare numero osservazioni (firstN, lastN)
- Ottenere solo chiavi serie (serieskeysonly)
- Selezione formato con header Accept

**Script:**

- Aggiornato endpoint in apiRestISTAT.sh (2 occorrenze)
- Aggiornato endpoint in script/aggiornamenti.sh
- Aggiornato endpoint in script/aggiornamenti_next.sh
- jiku_istat.sh già aggiornato

**Sitografia:**

- Aggiunto link spec OpenAPI in testa
- Riorganizzata in sezioni (ISTAT/Standard SDMX)

**File aggiunti:**

- docs/istat-openapi.yaml (spec ufficiale, 745 righe)
