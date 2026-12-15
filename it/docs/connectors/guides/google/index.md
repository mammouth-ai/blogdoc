# Collegare i servizi Google a Mammouth

La stessa configurazione vale per Gmail, Drive, Calendar, Docs, Sheets, Slides, Chat e Tasks. I passaggi usano Gmail come esempio. La tabella alla fine di questa pagina indica l'URL del server e le API da abilitare per ogni servizio.

## 1. Aggiungere il connettore

- Apri le **impostazioni dei connettori** in Mammouth.
- Fai clic su **Aggiungi un server MCP personalizzato**.
- Inserisci **Gmail** come nome e `https://gmailmcp.googleapis.com/mcp/v1` come URL del server, quindi fai clic su **Continua**.
- Mammouth mostra **Questo server richiede effettivamente una configurazione manuale.** e apre il modulo del client OAuth. Lascialo aperto.

## 2. Configurare Google Cloud

Scegli una delle due configurazioni:

- **Modalità personale**: la più rapida. Google non la disconnette dopo 7 giorni e non mostra alcuna schermata di avviso, ma solo l'account Google che la crea può connettersi.
- **Progetto standard**: necessario se altre persone, come il tuo team, si connettono con il proprio account Google.

### Modalità personale

- Accedi a Google con l'account che collegherai a Mammouth, poi apri la [pagina di configurazione della modalità personale](https://console.cloud.google.com/auth/overview/personal).
- Inserisci un nome per l'app, ad esempio *Mammouth*, e scegli **Applicazione web**.
- Aggiungi questo URI di reindirizzamento autorizzato:  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Seleziona **Utilizza questo client per un agente basato sull'AI** (necessario per Gmail MCP).
- Crea il client, quindi copia il relativo **ID client** e **Client secret**. Google mostra il secret completo una sola volta.
- Nel progetto creato da Google, apri **API e servizi** e abilita **Gmail API** e **Gmail MCP API** (`gmailmcp.googleapis.com`).
- Passa direttamente alla sezione 5.

::: info
Qualsiasi altro account Google riceve un errore `client_user_mismatch` con questo client. In quella pagina, seleziona un progetto già in modalità personale oppure creane uno nuovo. Un progetto che non è in modalità personale non può passarci. Con un account Google Workspace, l'amministratore potrebbe dover ancora consentire l'accesso a Gmail.
:::

### Progetto standard

- Apri la [Google Cloud Console](https://console.cloud.google.com/) e crea un nuovo progetto per Mammouth, poi selezionalo nel selettore dei progetti in alto nella console. Evita di riutilizzare un progetto esistente: pubblicarlo nella sezione 3 vale per tutti i suoi client OAuth.
- In **API e servizi**, abilita **Gmail API** e **Gmail MCP API** (`gmailmcp.googleapis.com`).

## 3. Configurare la schermata di consenso

- Apri **Google Auth Platform** e fai clic su **Inizia** (se il progetto ha già una schermata di consenso, controlla invece questi valori in **Branding** e **Pubblico**):
  - **Informazioni sull'app**: inserisci un nome per l'app, ad esempio *Mammouth*, e la tua email di assistenza.
  - **Pubblico**: scegli **Esterno**.
  - **Dati di contatto**: inserisci la tua email.
  - **Fine**: accetta le norme, quindi fai clic su **Crea**.
- Apri **Branding** e compila:
  - **Home page dell'applicazione** e **Link alle norme sulla privacy dell'applicazione**. Se non hai un sito web, usa `https://mammouth.ai` e `https://info.mammouth.ai/docs/privacy-policy/`. Vanno bene finché non richiedi la verifica di Google, che richiede un dominio di tua proprietà.
  - **Domini autorizzati**: aggiungi il dominio di questi link, ad esempio `mammouth.ai`.
  - Lascia vuoto il **Logo dell'app**: un logo obbliga Google a verificare la tua app.
  - Fai clic su **Salva**.
- Apri **Pubblico**, fai clic su **Pubblica app**, quindi su **Conferma**. Lo stato di pubblicazione diventa **In produzione**. Non serve la verifica di Google: fino a 100 utenti possono connettersi, accettando ciascuno una schermata di avviso (vedi la sezione 5).

::: warning
Finché l'app è in **Test**, Google disconnette Mammouth dopo 7 giorni. Pubblicala per restare connesso.
:::

::: tip
Con un account Google Workspace usato solo all'interno della tua organizzazione, e un progetto che appartiene a quell'organizzazione, scegli invece **Interno** in **Pubblico**: nessuna verifica, nessuna schermata di avviso, nessuna pubblicazione.
:::

## 4. Creare le credenziali OAuth

- Vai a **API e servizi → Credenziali → Crea credenziali → ID client OAuth**.
- Scegli **Applicazione web** e assegnale un nome, ad esempio *Mammouth Gmail*.
- Aggiungi questo URI di reindirizzamento autorizzato:  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Seleziona **Utilizza questo client per un agente basato sull'AI** (necessario per Gmail MCP).
- Crea il client, quindi copia il relativo **ID client** e **Client secret**.

## 5. Connettersi a Mammouth

- Torna al modulo del client OAuth e inserisci l'ID client e il Client secret.
- Fai clic su **Continua**, quindi autorizza Gmail nella finestra di Google.
- Con un progetto standard impostato su **Esterno**, Google mostra **Google non ha verificato questa app**: fai clic su **Avanzate**, quindi su **Vai a [nome della tua app] (non sicura)**. È la tua app, quindi puoi continuare senza rischi. La modalità personale e le app **Interno** non mostrano questa schermata.
- In **Autorizzazioni degli strumenti**, scegli **Consenti sempre**, **Chiedi** o **Blocca** per ogni strumento, quindi fai clic su **Aggiungi MCP**.
- Prova con: «Trova l'ultima email di [nome]».

**Mantieni privato il Client secret. Inseriscilo solo in Mammouth.**

::: info
Se il tuo connettore Google si disconnette dopo circa un'ora, è stato connesso prima di una correzione di questo flusso. Disconnettilo nelle **impostazioni dei connettori** e ricollegalo una volta.
:::

## Altri servizi Google disponibili tramite MCP

Le sezioni da 2 a 4 valgono per tutti i servizi: lo stesso progetto e lo stesso client OAuth possono servire per tutti. Per ogni servizio che vuoi usare, abilita **sia** la relativa API del prodotto sia l'API MCP in **[Google Cloud Console](https://console.cloud.google.com/) → API e servizi**. Usa in Mammouth l'URL del server MCP corrispondente.

| Servizio | URL del server MCP | API da abilitare |
|---|---|---|
| Gmail | `https://gmailmcp.googleapis.com/mcp/v1` | Gmail API (`gmail.googleapis.com`); Gmail MCP API (`gmailmcp.googleapis.com`) |
| Drive | `https://drivemcp.googleapis.com/mcp/v1` | Google Drive API (`drive.googleapis.com`); Drive MCP API (`drivemcp.googleapis.com`) |
| Docs | `https://docsmcp.googleapis.com/mcp/v1` | Google Docs API (`docs.googleapis.com`); Docs MCP API (`docsmcp.googleapis.com`) |
| Sheets | `https://sheetsmcp.googleapis.com/mcp/v1` | Google Sheets API (`sheets.googleapis.com`); Sheets MCP API (`sheetsmcp.googleapis.com`) |
| Slides | `https://slidesmcp.googleapis.com/mcp/v1` | Google Slides API (`slides.googleapis.com`); Slides MCP API (`slidesmcp.googleapis.com`) |
| Calendar | `https://calendarmcp.googleapis.com/mcp/v1` | Google Calendar API (`calendar-json.googleapis.com`); Calendar MCP API (`calendarmcp.googleapis.com`) |
| Chat | `https://chatmcp.googleapis.com/mcp/v1` | Google Chat API (`chat.googleapis.com`); Chat MCP API (`chatmcp.googleapis.com`) |
| Tasks | `https://tasksmcp.googleapis.com/mcp/v1` | Tasks MCP API (`tasksmcp.googleapis.com`) |

**Nota:** Tasks non richiede un'API del prodotto separata. Google elenca anche People API, Classroom e Universal Search come anteprime per sviluppatori; la disponibilità può variare. [Guida alla configurazione di Google](https://developers.google.com/workspace/guides/configure-mcp-servers).

**Chat:** per inviare messaggi, [configura anche un'app Chat](https://developers.google.com/workspace/guides/configure-mcp-servers#configure-chat-app) nello stesso progetto. Per leggere le conversazioni non serve.
