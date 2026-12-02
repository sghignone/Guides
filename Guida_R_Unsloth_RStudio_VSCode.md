# Guida Operativa: Utilizzo di Unsloth Desktop per la Programmazione in R con RStudio e VS Code

Questa guida descrive come configurare **Unsloth Desktop** come server AI locale su un portatile **Lenovo (o su un PC con componentistica simile: processore Intel Core Ultra, grafica integrata e 32 GB di RAM)** in cui siano già installati **Unsloth Desktop**, **RStudio** e **VS Code**.

---

## Parte 1: Configurazione e Ottimizzazione di Unsloth Desktop

Prima di collegare gli editor, prepara i modelli e ottimizza il motore di Unsloth per sfruttare al meglio la grafica integrata e la memoria condivisa del sistema.

### Step 1.1 — Scaricare i Due Modelli Consigliati dal Model Hub

La scelta del modello non dipende dall'editor utilizzato, ma dalla finalità del compito che stai svolgendo in quel momento. Scarica entrambi i seguenti modelli in quantizzazione dinamica **`UD-Q4_K_XL`** dal **Model hub** di Unsloth:

| Modello | Quantizzazione | RAM stimata | Finalità d'uso consigliata |
| :--- | :--- | :--- | :--- |
| **`unsloth/Qwen3.5-4B-GGUF`** | `UD-Q4_K_XL` | ~2,7 GB | **Lavoro interattivo rapido:** completamenti al volo, grafici `ggplot2`, filtri `dplyr` e controlli sintattici istantanei. |
| **`unsloth/Qwen3.5-9B-GGUF`** | `UD-Q4_K_XL` | ~6,0 GB | **Ragionamento statistico complesso:** debugging articolato, modelli statistici avanzati e refactoring di interi script. |

### Step 1.2 — Ottimizzare Motore e Parametri del Modello

* **Compute Backend:** Vai su **Settings → System and Engine → Compute backend** e assicurati che sia selezionato **Vulkan** (accelerazione GPU integrata) anziché la sola CPU.
* **Context Length:** Imposta la lunghezza del contesto a **`8192`** o **`16384`** token. Evita valori molto elevati (come 262.144) che rallentano l'elaborazione dei prompt sulla memoria condivisa.
* **Disattivare Thinking Mode e Server Tools:** Nelle impostazioni del modello/chat, disattiva la modalità **Reasoning / Thinking** (per evitare che il modello generi token di ragionamento invisibili prima di restituire il codice R) e disattiva gli strumenti lato server (**Web Search** e **Code Execution**) affinché non interferiscano con le estensioni degli IDE.
* **Modalità Alimentazione Windows:** Mantieni il portatile collegato all'alimentatore e imposta **Impostazioni Windows → Sistema → Alimentazione e batteria → Modalità di alimentazione** su **Prestazioni ottimali**.

### Step 1.3 — Generare la Chiave API Locale

* Clicca sul tuo **avatar Unsloth** in basso a sinistra → **Settings → API** → clicca su **Create** e copia subito la stringa **`sk-unsloth-...`**.
* Mantieni Unsloth Desktop aperto in background con uno dei due modelli in stato **Loaded**.

---

## Parte 2: Configurazione di RStudio (`ellmer` + `gander`)

Questa configurazione collega RStudio all'endpoint locale verificato **`http://localhost:8888/v1`** e consente all'assistente AI di leggere automaticamente la struttura dei data frame presenti nel tuo Environment.

### Step 2.1 — Installare i Pacchetti Necessari

Esegui una sola volta nella Console di RStudio:

```r
install.packages(c("ellmer", "gander", "usethis", "dplyr", "ggplot2"))
```

### Step 2.2 — Configurare `.Rprofile` con Cambio Rapido 4B / 9B

Apri il file di profilo eseguendo `usethis::edit_r_profile()` nella Console di RStudio, incolla il codice seguente sostituendo `sk-unsloth-YOUR_KEY_HERE` con la tua chiave API e salva (`Ctrl+S`):

```r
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
      credentials = function() "sk-unsloth-YOUR_KEY_HERE",
      system_prompt = "You are an expert R programmer. Output concise, runnable R code using tidyverse and ggplot2 idioms without unnecessary filler.",
      params = ellmer::params(temperature = 0)
    )
  )
  message("Active R model set to: ", model_id)
}

# Set the fast 4B model as default at startup
use_r_model("4B")
```

*(Nota: usa sempre `localhost` al posto di `127.0.0.1` per evitare troncamenti durante il copia-incolla. Quando passi a `9B` con `use_r_model("9B")`, verifica che il modello `Qwen3.5-9B` sia caricato in Unsloth Desktop.)*

### Step 2.3 — Riavviare R e Verificare la Connessione con le Librerie Richieste

Premi **`Ctrl+Shift+F10`** per riavviare la sessione R, quindi carica le librerie richieste ed esegui il test di verifica nella Console:

```r
library(ellmer)
library(gander)
library(dplyr)
library(ggplot2)

chat <- getOption("gander.chat")
chat$chat("Write a 1-line dplyr pipeline to compute mean mpg by cyl from mtcars.")
```

**Output atteso:**

```r
mtcars |> dplyr::group_by(cyl) |> dplyr::summarise(mean_mpg = mean(mpg))
```

### Step 2.4 — Esempio Pratico in uno Script R (`gander`)

1. Assegna una scorciatoia da tastiera una tantum: **Tools → Modify Keyboard Shortcuts** → cerca `gander` → imposta **gander assistant** su **`Ctrl+Alt+G`**.
2. Apri un nuovo script R (`Ctrl+Shift+N`) ed esegui le prime due righe affinché `df_sales` sia presente nell'Environment:

```r
library(dplyr)
df_sales <- tibble::tibble(
  region = c("North", "South", "North"),
  revenue = c(120, 85, 200),
  cost = c(70, 50, 110)
)

# Compute total revenue, total profit, and profit margin percentage by region
```

3. Seleziona la riga di commento `# Compute total revenue...`, premi **`Ctrl+Alt+G`** e poi **Invio**. `gander` ispeziona automaticamente i nomi delle colonne di `df_sales` e inserisce il codice `dplyr` direttamente sotto il commento.

---

## Parte 3: Configurazione Multi-Modello di VS Code (`Continue`)

In VS Code puoi configurare entrambi i modelli nello stesso file YAML e alternarli con un clic dal menu a tendina della chat.

### Step 3.1 — Installare le Estensioni

Premi **`Ctrl+Shift+X`** in VS Code e installa:

1. **Continue** (`Continue.continue`)
2. **R** (`REditorSupport.r`) — per l'evidenziazione della sintassi e l'esecuzione degli script nel terminale R.

### Step 3.2 — Configurare `config.yaml` Multi-Modello

Clicca sull'icona **Continue** nella barra laterale sinistra → clicca sull'icona **ingranaggio (Settings)** in alto a destra → apri **`config.yaml`** e incolla questa configurazione:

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
    systemMessage: You are an expert R programmer. Output concise, runnable R code using tidyverse and ggplot2 idioms without unnecessary filler.
    defaultCompletionOptions:
      temperature: 0
    roles:
      - chat
      - edit

  - name: Qwen3.5 9B - Reasoning (Unsloth)
    provider: openai
    model: unsloth/Qwen3.5-9B-GGUF
    apiBase: http://localhost:8888/v1
    apiKey: sk-unsloth-YOUR_KEY_HERE
    systemMessage: You are an expert R programmer. Output concise, runnable R code using tidyverse and ggplot2 idioms without unnecessary filler.
    defaultCompletionOptions:
      temperature: 0
    roles:
      - chat
      - edit
```

*(Nota: limitare `roles` a `chat` ed `edit` evita che il completamento automatico continuo a ogni tasto accodi richieste pesanti sulla GPU integrata.)*

### Step 3.3 — Esempi Operativi in VS Code

Crea un nuovo file (`Ctrl+N`), premi `Ctrl+K M` e seleziona **R**.

* **Esempio 1 — Chat Laterale (`Ctrl+L`):**
  Premi **`Ctrl+L`**, seleziona **`Qwen3.5 4B - Fast (Unsloth)`** dal menu in basso e invia:
  ```text
  Write a ggplot2 snippet to plot Sepal.Length vs Sepal.Width colored by Species in iris.
  ```
  Clicca sull'icona **Insert at cursor** sul blocco restituito per inserirlo direttamente nello script `.R`.

* **Esempio 2 — Refactoring Inline (`Ctrl+I`):**
  Incolla questo codice Base R nell'editor:
  ```r
  sub_df <- mtcars[mtcars$hp > 110, c("mpg", "cyl", "hp")]
  sub_df <- sub_df[order(-sub_df$mpg), ]
  ```
  Seleziona entrambe le righe, premi **`Ctrl+I`**, scrivi `Rewrite using dplyr filter, select, and arrange with native pipes` e premi **Invio**. Controlla il diff verde/rosso e premi **`Ctrl+Shift+Enter`** per accettare:
  ```r
  sub_df <- mtcars |>
    dplyr::filter(hp > 110) |>
    dplyr::select(mpg, cyl, hp) |>
    dplyr::arrange(dplyr::desc(mpg))
  ```

---

## Parte 4: Uniformità delle Risposte e Risoluzione Problemi

### Perché gli Editor Possono Dare Risposte Diverse (e Come Evitarlo)

1. **Campionamento Probabilistico:** Impostare `temperature = 0` (già incluso nelle configurazioni sopra) rende le risposte deterministiche e ripetibili.
2. **System Prompt Allineato:** L'inserimento dello stesso `system_prompt` / `systemMessage` in RStudio e VS Code garantisce che entrambi gli ambienti adottino lo stesso stile conciso orientato a `tidyverse` e `ggplot2`.
3. **Memoria della Conversazione:** L'oggetto `chat` di `ellmer` mantiene la cronologia della sessione in RStudio; se cambi argomento, puoi azzerare il contesto ricreando l'oggetto o cambiando modello con `use_r_model("4B")`.

### Tabella Rapida Risoluzione Problemi

| Sintomo | Causa probabile | Soluzione |
| :--- | :--- | :--- |
| `cannot open the connection` | Unsloth Desktop è chiuso o nessun modello è caricato | Apri Unsloth Desktop e verifica che il modello risulti **Loaded** |
| `API endpoint not found` | Manca `/v1` oppure c'è uno slash finale nell'URL | Verifica che `base_url` / `apiBase` sia esattamente `http://localhost:8888/v1` |
| Risposte lente (> 15–20 sec) | Modalità Thinking attiva o contesto a 256K token | Disattiva Thinking mode, imposta il contesto a `8192` e usa il modello `4B` |
