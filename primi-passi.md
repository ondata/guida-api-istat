<p class="float-right"><a href="./">Apri la guida principale</a></p>

# Prima di iniziare: curl sul tuo computer

Questa pagina è per chi è curioso di interrogare le API di Istat ma non ha mai usato il terminale. Per seguire la guida servono due cose: un browser, che hai già, e `curl`, un piccolo programma che fa richieste web da riga di comando. È già installato su quasi tutti i computer: qui vediamo come controllarlo e come fare il primo test su Windows, macOS e Linux.

## Il primo test, solo con il browser

Prima ancora di aprire un terminale, apri questo indirizzo nel browser:

<https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.072006.KILLINJ.F?startPeriod=2023&format=csv>

Il browser scarica un piccolo file CSV con i feriti in incidenti stradali a Bari dal 2023. L'URL è una domanda scritta nella lingua delle API: dataset `41_983`, frequenza annuale `A`, comune di Bari `072006`, morti e feriti `KILLINJ`, solo i feriti `F`, dal 2023, in formato CSV. La guida spiega come si costruisce, a partire da [Come è fatto un dataset Istat](./#come-è-fatto-un-dataset-istat).

Il browser basta per guardare. Per automatizzare, salvare file, scegliere il formato con gli header e ripetere le chiamate serve `curl`.

## Windows

Su Windows 10 e 11 `curl` c'è già: Microsoft lo include dalla build 17063 di Windows 10, del 2018 ([annuncio](https://devblogs.microsoft.com/commandline/tar-and-curl-come-to-windows/)). Apri **PowerShell** (cerca "PowerShell" nel menu Start) e scrivi:

```powershell
curl.exe --version
```

Se risponde con una riga che comincia con `curl` e un numero di versione, è tutto pronto.

### Attenzione: in PowerShell scrivi `curl.exe`, non `curl`

Nella versione di PowerShell inclusa in Windows (Windows PowerShell 5.1), `curl` non è curl: è un altro nome di un comando di PowerShell, `Invoke-WebRequest`, che usa opzioni diverse. Copiando un esempio della guida si ottiene un errore come questo:

```
Invoke-WebRequest : Impossibile associare il parametro 'Headers'. Impossibile convertire il valore "Accept: text/csv"
di tipo "System.String" nel tipo "System.Collections.IDictionary".
```

La soluzione è scrivere sempre `curl.exe`. In PowerShell 7, che si installa a parte, e nel Prompt dei comandi (`cmd`) funziona anche `curl`.

### Andare a capo in PowerShell

Gli esempi della guida sono scritti per macOS e Linux, dove un comando lungo si spezza su più righe con `\` a fine riga. In PowerShell il carattere per andare a capo è l'accento grave `` ` ``. Questo è un esempio della guida, pronto per PowerShell:

```powershell
curl.exe -H "Accept: application/vnd.sdmx.data+csv;version=1.0.0" `
  "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.082053.KILLINJ.F?lastNObservations=2"
```

E questa è la risposta:

```
DATAFLOW,FREQ,REF_AREA,DATA_TYPE,RESULT,TIME_PERIOD,OBS_VALUE,...
IT1:41_983(1.0),A,082053,KILLINJ,F,2025,2488,...
IT1:41_983(1.0),A,082053,KILLINJ,F,2024,2576,...
```

In alternativa si scrive tutto il comando su una riga sola, senza `\`.

### Salvare in un file: meglio `-o` di `>`

Per salvare la risposta in un file, in Windows PowerShell 5.1 usa l'opzione `-o` di curl:

```powershell
curl.exe -o bari.csv "https://esploradati.istat.it/SDMXWS/rest/data/41_983/A.072006.KILLINJ.F?startPeriod=2023&format=csv"
```

Il simbolo `>`, molto usato negli esempi della guida, in Windows PowerShell 5.1 riscrive il file con la codifica UTF-16, e un CSV salvato così può aprirsi male in altri programmi. Con `-o` il file resta com'è arrivato. In PowerShell 7 anche `>` salva correttamente.

### Un'alternativa: Linux dentro Windows

Chi vuole usare gli esempi della guida così come sono può installare WSL (*Windows Subsystem for Linux*), che porta un terminale Linux dentro Windows ([istruzioni Microsoft](https://learn.microsoft.com/it-it/windows/wsl/install)). Dentro WSL valgono le istruzioni per Linux.

## macOS

Su macOS `curl` è incluso nel sistema dal 2001, in `/usr/bin/curl` ([everything curl](https://everything.curl.dev/install/macos)). Apri l'app **Terminale** (Applicazioni, poi Utility) e scrivi:

```bash
curl --version
```

Gli esempi della guida funzionano così come sono scritti.

## Linux

Quasi tutte le distribuzioni hanno `curl` già installato. Apri un terminale e controlla:

```bash
curl --version
```

Se il comando non c'è, si installa con il gestore di pacchetti della distribuzione. Il pacchetto si chiama `curl`:

```bash
# Debian, Ubuntu e derivate
sudo apt install curl

# Fedora
sudo dnf install curl

# Arch Linux
sudo pacman -S curl
```

## Leggere un comando della guida

Gli esempi della guida usano poche opzioni di curl, sempre le stesse:

| Opzione | Cosa fa |
| --- | --- |
| `-H "Accept: ..."` | aggiunge un header alla richiesta; con `Accept` si sceglie il formato della risposta (CSV, JSON, XML) |
| `-L` | segue i reindirizzamenti, se il server risponde che la risorsa è altrove |
| `-k` | non controlla il certificato HTTPS del server |
| `-s` | silenzioso: non mostra la barra di avanzamento |
| `-o file` | salva la risposta nel file indicato |
| `> file` | salva quello che il comando scrive a schermo nel file indicato (su Windows PowerShell 5.1, meglio `-o`) |

Un consiglio prima di partire: Istat limita il numero di richieste per indirizzo IP, e chi lo supera viene bloccato per un giorno o due (vedi l'avviso in cima alla [guida](./)). Quando provi, filtra sempre i dati e procedi con calma.

Da qui puoi passare al [Quick Start](./#-quick-start-5-minuti) della guida.
