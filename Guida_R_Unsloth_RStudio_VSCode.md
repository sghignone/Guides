# Guida Operativa: Programmare in R con LLM Locali tramite Unsloth, RStudio e VS Code

*Manuale di configurazione per portatili Lenovo (o PC con componentistica analoga: processore Intel Core Ultra, grafica integrata e 32 GB di RAM) con Unsloth Desktop, RStudio e VS Code.*

> **Scopo della guida:** Questo documento descrive come configurare un server locale compatibile OpenAI tramite **Unsloth Desktop** e collegarlo contemporaneamente a **RStudio** e **VS Code**. Le spiegazioni sono in italiano, mentre tutto il codice, i commenti negli script e i prompt di sistema sono in inglese per garantire la massima precisione da parte dei modelli linguistici.

---

## Parte 1: Configurazione di Unsloth Desktop e Scelta dei Modelli

Su portatili equipaggiati con 32 GB di RAM e grafica integrata (senza GPU NVIDIA dedicata), la strategia migliore consiste nell'affiancare due modelli quantizzati GGUF della generazione **Qwen3.5** in formato dinamico Unsloth (**`UD-Q4_K_XL`**). Entrambi gli editor (RStudio e VS Code) si collegano allo stesso server locale: la scelta del modello dipende esclusivamente dal tipo di operazione che stai svolgendo.

| Modello nel Model Hub | Quantizzazione e Peso | Velocità attesa | Finalità d'uso consigliata |
| :--- | :--- | :--- | :--- |
| **`unsloth/Qwen3.5-4B-GGUF`** | `UD-Q4_K_XL` (~2,7 GB) | Molto rapida | **Lavoro interattivo quotidiano:** modifiche al volo, grafici `ggplot2`, filtraggi `dplyr` e completamenti rapidi. |
| **`unsloth/Qwen3.5-9B-GGUF`** | `UD-Q4_K_XL` (~6,0 GB) | Media (ragionata) | **Analisi statistica complessa:** debugging di funzioni articolate, refactoring di interi script e modelli multi-step. |

### Step 1.1 — Scaricare i due modelli nel Model Hub

1. Apri Unsloth Desktop e vai nella scheda **Model hub**.
2. Cerca **`unsloth/Qwen3.5-4B-GGUF`**, seleziona la variante **`UD-Q4_K_XL`** e avvia il download.
3. Cerca **`unsloth/Qwen3.5-9B-GGUF`**, seleziona la variante **`UD-Q4_K_XL`** e avvia il download.
4. Carica inizialmente il modello **`unsloth/Qwen3.5-4B-GGUF`** nella schermata di chat verificando che lo stato in alto riporti **Loaded**.

### Step 1.2 — Ottimizzare le prestazioni sull'hardware

* **Backend di calcolo:** Vai su **Settings → System and Engine → Compute backend** e verifica che sia selezionato **Vulkan** (accelerazione grafica integrata) anziché solo CPU.
* **Lunghezza del contesto:** Nelle impostazioni del modello, riduci la **Context length** a **`8192`** (oppure **`16384`**). Evita valori molto elevati come `262144`, che rallentano la valutazione del prompt sulla memoria condivisa.
* **Disattivazione Thinking e Server Tools:** Disattiva la modalità **Reasoning / Thinking** nelle impostazioni del modello per evitare che generi token di ragionamento invisibili prima di scrivere codice R. Disattiva inoltre gli strumenti lato server (**Web Search** e **Code Execution**) affinché non interferiscano con RStudio o VS Code.
* **Profilo energetico di Windows:** Mantieni il portatile collegato all'alimentazione e imposta **Settings → System → Power & battery → Power mode** su **Best performance**.

### Step 1.3 — Generare la chiave API locale

1. Clicca sull'**avatar di Unsloth** in basso a sinistra nella barra laterale e apri **Settings → API**.
2. Verifica che il **Base URL** riportato sia **`http://localhost:8888/v1`**.
3. Clicca su **Create**, assegna un nome alla chiave (es. `r-local-ide`) e copia subito la stringa **`sk-unsloth-...`** che viene mostrata **una sola volta**.

---

## Parte 2: Configurazione di RStudio (`ellmer` + `gander`)

Il collegamento tra RStudio e Unsloth sfrutta il pacchetto **`ellmer`** per la comunicazione API e il pacchetto **`gander`** per generare e modificare codice R tenendo conto dei data frame presenti nell'Environment attivo. Impostando un `system_prompt` in inglese e `temperature = 0` si ottengono risposte dirette, riproducibili e allineate a VS Code.

### Step 2.1 — Installare i pacchetti R necessari

Esegui questo comando una sola volta nella Console di RStudio:

```r
install.packages(c("ellmer", "gander", "usethis", "dplyr", "ggplot2", "tibble"))
```

### Step 2.2 — Configurare `.Renviron` e `.Rprofile` con cambio rapido tra 4B e 9B

**1. Salvare la chiave API in `.Renviron`.** Esegui `usethis::edit_r_environ()` nella Console di RStudio, aggiungi la riga seguente (sostituendo `sk-unsloth-YOUR_KEY_HERE` con la tua chiave API) e salva il file (`Ctrl+S`):

```text
UNSLOTH_API_KEY=sk-unsloth-YOUR_KEY_HERE
```

*(La chiave resta in un file separato: `.Rprofile` non contiene credenziali e può essere condiviso con i colleghi.)*

**2. Configurare `.Rprofile`.** Apri il file di configurazione utente eseguendo `usethis::edit_r_profile()` nella Console di RStudio, incolla il blocco seguente e salva il file (`Ctrl+S`):

```r
# Helper function to switch between the fast 4B model and the 9B reasoning model
use_r_model <- function(size = c("4B", "9B")) {
  size <- match.arg(size)
  model_id <- if (size == "4B") {
    "unsloth/Qwen3.5-4B-GGUF"
  } else {
    "unsloth/Qwen3.5-9B-GGUF"
  }

  options(
    gander.chat = ellmer::chat_openai_compatible(
      base_url = "http://localhost:8888/v1",
      model = model_id,
      credentials = function() Sys.getenv("UNSLOTH_API_KEY"),
      system_prompt = paste(
        "You are an expert R programmer.",
        "Output concise, runnable R code using tidyverse and ggplot2 idioms",
        "without unnecessary conversational filler."
      ),
      params = ellmer::params(temperature = 0)
    )
  )
  message("Active Unsloth model in RStudio: ", model_id)
}

# Set the fast 4B model as default on startup
use_r_model("4B")
```

> **Nota sull'URL:** Utilizza sempre `http://localhost:8888/v1` anziché l'indirizzo numerico `127.0.0.1` per evitare troncamenti accidentali durante le operazioni di copia e incolla.

> **Nota sul 9B:** Prima di passare al modello 9B con `use_r_model("9B")`, verifica che `Qwen3.5-9B` sia caricato (**Loaded**) in Unsloth Desktop.

### Step 2.3 — Riavviare R e verificare il collegamento con le librerie

Premi **`Ctrl+Shift+F10`** in RStudio per riavviare la sessione R e caricare il nuovo `.Renviron` e il nuovo `.Rprofile`. Esegui quindi il seguente script di verifica nella Console per caricare le librerie richieste, interrogare il modello attivo e testare il cambio rapido verso il 9B:

```r
# Load required libraries
library(ellmer)
library(gander)
library(dplyr)
library(ggplot2)

# Retrieve the configured chat object
chat <- getOption("gander.chat")

# Test 1: Check dplyr pipeline generation
chat$chat("Write a 1-line dplyr pipeline to compute mean mpg by cyl from mtcars.")

# Test 2: Check ggplot2 code generation
chat$chat("Write a concise ggplot2 snippet to plot Sepal.Length vs Sepal.Width colored by Species in iris.")

# Test 3 (Optional): Switch on the fly to the 9B model for complex statistical tasks
use_r_model("9B")
```

**Output atteso del Test 1 (indicativo, la formulazione può variare):**

```r
mtcars |> dplyr::group_by(cyl) |> dplyr::summarise(mean_mpg = mean(mpg))
```

### Step 2.4 — Esempio pratico in uno script R con `gander`

1. Assegna una scorciatoia da tastiera una sola volta: vai su **Tools → Modify Keyboard Shortcuts**, cerca `gander` e imposta **gander assistant** su **`Ctrl+Alt+G`**.
2. Apri un nuovo script R (`Ctrl+Shift+N`), incolla il codice seguente ed esegui le prime tre righe affinché `df_sales` sia presente nell'Environment:

```r
library(dplyr)
library(tibble)
df_sales <- tibble(
  region = c("North", "South", "North", "South"),
  revenue = c(120, 85, 200, 140),
  cost = c(70, 50, 110, 80)
)

# Compute total revenue, total profit, and profit margin percentage by region
```

3. Seleziona la riga di commento `# Compute total revenue...`, premi **`Ctrl+Alt+G`** e poi **Invio**. `gander` ispezionerà automaticamente i nomi e i tipi delle colonne di `df_sales` e inserirà il codice `dplyr` subito sotto il commento.

---

## Parte 3: Configurazione Multi-Modello di VS Code (`Continue`)

In VS Code l'estensione open-source **Continue** consente di configurare entrambi i modelli di Unsloth nello stesso file `config.yaml` e di alternarli con un clic dal menu a tendina della chat, mantenendo lo stesso `systemMessage` e `temperature: 0` impostati su RStudio.

### Step 3.1 — Installare le estensioni in VS Code

Premi **`Ctrl+Shift+X`** in VS Code e installa:

1. **Continue** (`Continue.continue`) — per chat contestuale e modifiche inline.
2. **R** (`REditorSupport.r`) — per evidenziazione della sintassi ed esecuzione degli script R.

### Step 3.2 — Configurare `config.yaml` con selezione rapida 4B / 9B

Clicca sull'icona di **Continue** nella barra laterale sinistra, clicca sull'icona dell'**ingranaggio (Settings)** in alto a destra nel pannello Continue, apri **`config.yaml`** e incolla questa configurazione (sostituendo `sk-unsloth-YOUR_KEY_HERE`):

```yaml
name: Unsloth Local R
version: 1.0.0
schema: v1
models:
  - name: Qwen3.5 4B - Fast (Unsloth)
    provider: openai
    model: unsloth/Qwen3.5-4B-GGUF
    apiBase: http://localhost:8888/v1
    apiKey: sk-unsloth-YOUR_KEY_HERE
    systemMessage: >-
      You are an expert R programmer. Output concise, runnable R code using
      tidyverse and ggplot2 idioms without unnecessary conversational filler.
    defaultCompletionOptions:
      temperature: 0
      maxTokens: 2048
    roles:
      - chat
      - edit

  - name: Qwen3.5 9B - Reasoning (Unsloth)
    provider: openai
    model: unsloth/Qwen3.5-9B-GGUF
    apiBase: http://localhost:8888/v1
    apiKey: sk-unsloth-YOUR_KEY_HERE
    systemMessage: >-
      You are an expert R programmer. Output concise, runnable R code using
      tidyverse and ggplot2 idioms without unnecessary conversational filler.
    defaultCompletionOptions:
      temperature: 0
      maxTokens: 4096
    roles:
      - chat
      - edit
```

> **Perché omettere `autocomplete` nei ruoli:** Limitare `roles` a `chat` ed `edit` evita che VS Code invii richieste continue a ogni tasto premuto, mantenendo fluido l'uso della GPU integrata.

> **Perché `maxTokens`:** Limita la lunghezza massima di ogni risposta (2048 token per il 4B, 4096 per il 9B), evitando che il modello occupi a lungo la GPU integrata con risposte prolisse. Se un refactoring molto lungo risulta troncato, aumenta il valore.

> **Sicurezza:** Il file `config.yaml` contiene la chiave API in chiaro: non condividerlo con la chiave reale.

### Step 3.3 — Esempi pratici in VS Code

Crea un nuovo file (`Ctrl+N`), premi `Ctrl+K M` e seleziona **R** come linguaggio:

* **Esempio 1 — Chat laterale (`Ctrl+L`):** Premi **`Ctrl+L`** per aprire la chat laterale, seleziona **`Qwen3.5 4B - Fast (Unsloth)`** dal menu a tendina in basso e invia questo prompt:

  ```text
  Write a concise ggplot2 snippet to plot Sepal.Length vs Sepal.Width colored by Species in iris.
  ```

  Clicca sull'icona **Insert at cursor** sul blocco restituito per inserirlo direttamente nello script `.R`.

* **Esempio 2 — Refactoring inline (`Ctrl+I`):** Incolla nell'editor il seguente codice Base R, seleziona entrambe le righe, premi **`Ctrl+I`**, scrivi il prompt di istruzione e premi **Invio**. Premi **`Ctrl+Shift+Enter`** per accettare le modifiche proposte:

  ```r
  # Starting Base R code in editor:
  sub_df <- mtcars[mtcars$hp > 110, c("mpg", "cyl", "hp")]
  sub_df <- sub_df[order(-sub_df$mpg), ]

  # Instruction to type in the Ctrl+I box:
  # Rewrite using dplyr filter, select, and arrange with native pipes
  ```

  **Risultato atteso (indicativo):**

  ```r
  sub_df <- mtcars |>
    dplyr::filter(hp > 110) |>
    dplyr::select(mpg, cyl, hp) |>
    dplyr::arrange(dplyr::desc(mpg))
  ```

---

## Parte 4: Risoluzione Rapida dei Problemi

| Sintomo | Causa probabile | Soluzione |
| :--- | :--- | :--- |
| `cannot open the connection` | Unsloth Desktop è chiuso oppure nessun modello è caricato in memoria. | Apri Unsloth Desktop e verifica che il modello risulti in stato **Loaded**. |
| `API endpoint not found` | Prefisso `/v1` mancante oppure barra finale (`/`) aggiunta all'URL. | Imposta `base_url` e `apiBase` esattamente su `http://localhost:8888/v1`. |
| Risposte lente (> 15–20 sec) | Modalità Thinking attiva, contesto a 256K oppure uso del 9B per task semplici. | Disattiva Thinking, imposta Context length a `8192` e usa `Qwen3.5-4B` per il lavoro quotidiano. |
| Output diversi tra RStudio e VS Code | Temperatura > 0 oppure system prompt differenti tra i due client. | Verifica che entrambi i file di configurazione includano `temperature = 0` e lo stesso system prompt. |

> **Memoria della conversazione:** L'oggetto `chat` di `ellmer` mantiene la cronologia della sessione in RStudio. Se cambi argomento, azzera il contesto richiamando `use_r_model("4B")` / `use_r_model("9B")` e poi `chat <- getOption("gander.chat")`.
