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

### Nuova pagina "Prima di iniziare: curl sul tuo computer" (`primi-passi.md`)

- Per chi non ha mai usato il terminale: primo test solo con il browser (URL con `format=csv`), poi curl su Windows, macOS e Linux, e una tabella con le opzioni di curl usate nella guida
- Verificato su Windows 11 (build 26300): `curl.exe` 8.23.0 in `C:\Windows\system32`; in Windows PowerShell 5.1 `curl` è alias di `Invoke-WebRequest` (errore riportato nella pagina); in PowerShell 7.6 e nel Prompt dei comandi `curl` è curl; chiamata a Istat da PowerShell con `curl.exe` e a capo con l'accento grave ok; in PowerShell 5.1 `>` salva in UTF-16 con BOM, `-o` salva i byte originali, in PowerShell 7 `>` salva correttamente
- Fonti: annuncio Microsoft su curl in Windows 10 (build 17063, 2018), everything.curl.dev per macOS (curl incluso dal 2001)
- Collegata: `_config.yml`, link in fondo all'indice laterale, Quick Start e "Che strumenti usare" del README. Verifica in locale: 0 violazioni axe, nessuno scorrimento orizzontale a 1280 e 420 px

### Indice laterale fisso su desktop

- `overflow-x: hidden` su `html` e `body` (commit 113f0b4, per evitare lo scorrimento orizzontale su mobile) rendeva il `body` un contenitore di scorrimento: l'indice laterale e l'intestazione, `position: sticky`, scorrevano via con la pagina
- Aggiunto `overflow-x: clip` (taglia in orizzontale come `hidden`, ma non crea un contenitore di scorrimento); `hidden` resta come prima riga per i browser che non conoscono `clip`
- Verifica in locale a 1665, 1100 e 420 px: dopo 3.000 e 20.000 px di scorrimento indice a 60 px dall'alto, intestazione a 0, nessuno scorrimento orizzontale

### Layout: spazio bianco a destra

- Il layout era largo `sidebar + contenuto + 80px` con l'articolo allineato a sinistra: 56 px di bianco a sinistra del testo, 136 a destra. Tolti gli 80 px (fascia superiore, intestazione, layout) e articolo centrato (`margin-inline: auto`): 56/56 px a 1665, 1280 e 1100 px; 78/78 a 900 (prima 28/128); 16/16 a 420; nessuno scorrimento orizzontale
- Link "qui" nel riquadro in alto sostituito da "creare una nuova issue su GitHub"

### Server MCP Istat alla pari di opensdmx

- Paragrafo ampliato: installazione (`git clone` + `uv sync`), esempio di configurazione `mcpServers` (Claude Desktop), elenco delle caratteristiche, skill `istat-mcp`, link al README in italiano
- Verificato (13:18 UTC): `get_data` con 2018-2020 restituisce esattamente 2018-2020, ma l'URL di riproduzione che propone, aperto a mano, include il 2021; opensdmx con `--end-period 2020` restituisce anche il 2021. Regola 5 aggiornata
- Da segnalare a opensdmx: non compensa il bug `endPeriod` di Istat

### Accessibilità minima del sito

- Audit con axe-core 4.10.2 (regole WCAG 2.0/2.1 A e AA) sulla pagina pubblicata: 2 violazioni, `frame-title` (iframe del webinar senza titolo) e `summary-name` (menu "…" del grafico Vega, solo icona)
- Corretti: titolo all'iframe; `aria-label` al menu del grafico; `description` nella specifica `esempi/ISTAT_01.json` (diventa `aria-label` del grafico) e didascalia visibile; `accTitle`/`accDescr` nel diagramma Mermaid (titolo e descrizione accessibili, `aria-labelledby`); testo alternativo dell'immagine di Postman (era "image"); link "qui"/"questo" sostituiti da testo descrittivo
- Contrasto: `.brand-label` (bianco 60%) era 3,49:1 sul punto più chiaro della sfumatura dell'intestazione; portato all'80% (4,97:1). Gli altri casi che axe non valuta da solo sono sopra 4,5:1 (codice 10,04:1, etichette Mermaid 10,89:1, pulsante intestazione 5,84:1)
- Verifica su pagina ricostruita in locale (kramdown GFM + layout): 0 violazioni, 31 controlli superati, nessun errore in console
- Già presenti: `lang`, link "salta al contenuto", landmark, etichette ARIA sui pulsanti, focus visibile, `prefers-reduced-motion`

### Script di test

- `script/test_readme_examples.sh`: pausa di 15 s prima di ogni chiamata (variabile `PAUSA`); un test fallito non ferma più lo script (`set -e` lo interrompeva prima del riepilogo); test sui dati filtrati; tolto il doppione dell'elenco dataflow; aggiunti test per `format=csv` e per la presenza del bug `endPeriod`. Esito: 17/17 in 362 s. Descrizione nel README aggiornata

### Pulizia di duplicati e ridondanze nel README (verifiche 12:58-13:02 UTC)

- "Applicare dei filtri": tolte "Schema dati" e "Quali codici/valori disponibili" (dataflow, DSD, codelist e availableconstraint già spiegati in "Come è fatto un dataset Istat"); restano introduzione con rimando e "Costruire l'URL". Tabella `CL_FREQ` e link ai file in `esempi/` spostati nella sezione nuova
- Bug `endPeriod`: una sola spiegazione completa, nel troubleshooting, con esempi filtrati verificati (`endPeriod=2020` → fino al 2021, `endPeriod=2019` → fino al 2020); altrove una riga con link. Corretti 2 link rotti a `#importante---situazione-endpoint-aggiornamento-novembre-2025`
- "Limitare numero osservazioni": spiegato che il limite vale per ogni serie; esempi filtrati (le serie di Palermo sono 3: `firstNObservations=10` dà 30 osservazioni). Consigli ripetuti in "Prossimi passi", "Costruire l'URL" e "Timeout" ridotti a una riga con link; esempio di "Timeout" filtrato
- "Codici di risposta HTTP": aggiunto `404 Not Found` (`NoRecordsFound`)
- Passo 5 della sezione nuova: filtro con i codici del constraint (`KILLINJ+ROADACC`) invece della chiamata identica al Quick Start
- `script/test_readme_examples.sh`: test dell'Esempio 1 allineato al nuovo Quick Start. Da valutare: lo script fa 16 chiamate in 2-3 minuti, il banner della guida parla di un limite Istat di 5 query al minuto
- Tutti i 74 link interni del README puntano a un titolo esistente

### Nuova sezione "Usare le API Istat con un agente AI"

- L'agente costruisce le chiamate, il numero arriva da Istat; strumenti alla pari: opensdmx (CLI progettata per l'uso agentico, skill `sdmx-explorer`) e ISTAT MCP Server
- Prompt "Agent quickstart" di opensdmx tradotto in italiano; esempio di sessione Bari 2023-2025 (2238, 2528, 2676, uguali con opensdmx, MCP e chiamata diretta); sei regole per l'agente
- Verifiche (12:50-12:55 UTC): attesa automatica di 15 s di opensdmx anche tra comandi separati; messaggio d'errore su codice assente; `--query-file` + `run`; `get_territorial_codes` e `get_data` del server MCP
- Scoperto e corretto: il parametro `format=csv` funziona (200, CSV), mentre due note del README dicevano il contrario; esempio aggiunto in "Cambiare formato di output"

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
