# Connettori (MCP)

I connettori permettono a Mammouth di interagire con i tuoi strumenti e servizi esterni direttamente dalla chat. Basati sul **Model Context Protocol (MCP)**, consentono all'IA di leggere e utilizzare i tuoi dati in tempo reale, senza doverli copiare e incollare.

---

## ✅ Connettori preconfigurati

Mammouth offre diversi connettori preconfigurati, attivabili con un clic dalle [impostazioni dei connettori](https://mammouth.ai/app/account/settings/connectors).

### Microsoft 365 {#microsoft-365}

Microsoft 365 permette a Mammouth di cercare, leggere e agire su email di Outlook, calendario, contatti e file di OneDrive, più SharePoint e Teams con un account aziendale o dell'istituto di istruzione.

Quando lo colleghi, scegli il tuo **Tipo di account** prima di cliccare su **Connetti**:

| Account | Cosa può usare Mammouth |
|---|---|
| **Account aziendale o dell'istituto di istruzione** | Email di Outlook, calendario, contatti, OneDrive, SharePoint e Teams |
| **Account personale** (Outlook.com, Hotmail, Live) | Email di Outlook, calendario, contatti e OneDrive |

- **Approvazione di un amministratore (account aziendali o dell'istituto di istruzione):** un amministratore della tua organizzazione Microsoft 365 deve approvare Mammouth una volta per tutti prima che chiunque possa collegarsi. Sotto **Account aziendale o dell'istituto di istruzione**, clicca su **Copia il link di approvazione** per inviarglielo, oppure su **Apri** se sei tu l'amministratore. Se Microsoft blocca il collegamento, Mammouth mostra **Approvazione dell'amministratore richiesta** con lo stesso link.
- **Le azioni che modificano i tuoi dati** (inviare un'email, creare un evento, caricare un file, pubblicare in Teams…) richiedono per impostazione predefinita la tua approvazione ogni volta. Puoi cambiarlo azione per azione in **Autorizzazioni degli strumenti**, nei dettagli del connettore.
- **Collegato prima dell'arrivo di SharePoint, Teams e delle azioni?** Nei dettagli del connettore, disattiva **Attivo nelle chat**, clicca su **Disconnetti**, poi collegalo di nuovo (scegli **Account aziendale o dell'istituto di istruzione** per SharePoint e Teams).
- **Le trascrizioni delle riunioni Teams** sono disponibili solo se un amministratore di Teams ha attivato la trascrizione e la riunione è stata trascritta.

---

## 🛠️ Connettori MCP personalizzati {#custom-mcp}

Per collegare uno strumento o un servizio non disponibile come connettore preconfigurato, ad esempio [**Gmail**](./guides/google/) o **Google Drive**, oppure i tuoi servizi, configura il tuo **server MCP personalizzato**.

::: tip Ti serve aiuto per collegare un servizio?
Chiedi al nostro [Assistente MCP](https://mammouth.ai/app/assistants/join/b7e4fe25-aa1e-4fa3-9548-31ddabdad524) una guida passo passo per configurare il connettore.
:::

Per configurare un MCP personalizzato:

1. Fai clic su **Aggiungi un connettore** nella **pagina dei connettori**: [mammouth.ai/app/account/settings/connectors](https://mammouth.ai/app/account/settings/connectors)
2. Inserisci un **Nome** e l'**URL MCP**, quindi fai clic su **Continua**. Non viene ancora eseguito nulla: Mammouth chiede soltanto al server quali strumenti espone.
3. Se il server richiede l'autenticazione, Mammouth sceglie la schermata in base alla sua risposta: una finestra di accesso per **OAuth**, un campo **Chiave API** oppure un modulo **Client OAuth** — vedi sotto
4. In **Autorizzazioni degli strumenti**, scegli **Consenti sempre**, **Chiedi** o **Blocca** per ogni strumento, quindi fai clic su **Aggiungi MCP**. Il connettore è disponibile nelle tue chat.

::: info Trovare l'URL (passaggio 2)
Consulta la documentazione MCP ufficiale dello strumento o del servizio che vuoi collegare. Ad esempio, cerca «MCP» insieme al nome dello strumento e copia l'URL indicato nella documentazione. Di solito è riportato esplicitamente, ad esempio `https://mcp.stripe.com` o `https://mapstools.googleapis.com/mcp`.
:::

::: tip
Il server deve essere accessibile pubblicamente: gli indirizzi locali (`localhost`, `127.0.0.1`) e gli IP privati vengono rifiutati. Per aggiungere un connettore personalizzato è necessario un abbonamento attivo. Consulta la [documentazione del Model Context Protocol](https://modelcontextprotocol.io/) per ulteriori informazioni sulla configurazione del tuo server.
:::

### Requisiti del server

Mammouth utilizza esclusivamente il trasporto **Streamable HTTP** e chiama prima `initialize`, poi `tools/list`.

Quando aggiungi il connettore, Mammouth chiama `tools/list` una volta. Se il server risponde, il connettore è pronto.

Se il server risponde con 401 o 403, il connettore viene creato e Mammouth cerca prima OAuth, poi, se non lo trova, chiede una chiave API. Fai clic su **Più tardi** per completare la connessione in un altro momento: il connettore resta nel tuo elenco e i suoi dettagli propongono **Connetti**.

### Connessione automatica (consigliata)

La **connessione automatica** funziona con la maggior parte dei server OAuth e non richiede configurazioni da parte tua. Dopo **Continua**, Mammouth individua i tuoi endpoint OAuth, si registra automaticamente come client e apre una finestra di accesso.

Il server deve essere raggiungibile tramite HTTPS, supportare la **registrazione dinamica dei client** ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)) e consentire di reindirizzare l'utente all'URI visualizzato da Mammouth (`https://mammouth.ai/api/mcp/oauth/callback`).

Per prima cosa Mammouth controlla `/.well-known/oauth-protected-resource` sul server MCP. Se il server di autorizzazione si trova su un altro dominio, pubblica questo file: il campo `resource` deve contenere di nuovo l'URL del server MCP, mentre `authorization_servers` rimanda a quel dominio.

Se il file non è pubblicato o non specifica un server di autorizzazione, Mammouth considera il dominio del server MCP come server di autorizzazione e cerca i relativi metadati in `/.well-known/oauth-authorization-server` (oppure, se il primo file non esiste, in `/.well-known/openid-configuration`).

```json
{
  "issuer": "https://example.com",
  "authorization_endpoint": "https://example.com/oauth/authorize",
  "token_endpoint": "https://example.com/oauth/token",
  "registration_endpoint": "https://example.com/oauth/register",
  "response_types_supported": ["code"]
}
```

Se i metadati trovati da Mammouth non contengono alcun `registration_endpoint`, mostra **Questo MCP in realtà richiede una configurazione manuale.** e ti chiede un ID client e un secret. Consulta la sezione **Connessione manuale** qui sotto. Non dovrai ricominciare da capo.

Se la connessione automatica non riesce, la finestra si chiude e si aprono i dettagli del connettore. Fai clic sulla freccia accanto a **Riconnetti** e scegli **Usa una chiave API** oppure **Usa il tuo client OAuth**.

### Chiave API

Se il server autentica le richieste con una chiave statica, Mammouth te la chiede dopo **Continua**: incollala in **Chiave API** e fai clic su **Salva la chiave**. Se il server annuncia OAuth ma accetta anche una chiave, scegli **Usa una chiave API** dalla freccia accanto a **Riconnetti** nei dettagli del connettore. Mammouth la invia al server a ogni richiesta come token Bearer (`Authorization: Bearer <key>`). Un server a cui viene fornita una chiave API deve essere raggiungibile tramite HTTPS.

Per sostituire la chiave, scollega il connettore: i suoi dettagli ti chiederanno una nuova chiave.

### Connessione manuale (ID client e secret)

La **connessione manuale** è pensata per i server che non supportano la registrazione dinamica dei client. Mammouth apre da solo il modulo del client OAuth quando il server ne richiede uno. Altrimenti, scegli **Usa il tuo client OAuth** dalla freccia accanto a **Riconnetti** nei dettagli del connettore. Registra Mammouth nella console per sviluppatori del server con l'**URI di reindirizzamento** mostrato nel modulo, poi inserisci l'**ID client** e, se richiesto dal server, il **Segreto client** (lascia il campo vuoto per un client pubblico) e fai clic su **Continua**.

Per modificare in seguito l'ID o il secret del client, disconnetti il connettore (disattiva **Attivo nelle chat**, poi **Disconnetti**), poi apri **Gestisci connessione** › **Client OAuth** › **Modifica**. **Riconnetti** riutilizza il client salvato. Se mantieni lo stesso ID client, lascia vuoto il secret per mantenere quello salvato.

### Rimuovere un connettore personalizzato

Nei dettagli del connettore, disattiva **Attivo nelle chat** in **Gestisci connessione**. Un connettore che non richiede l'accesso mostra quindi **Elimina**: fai clic su di esso, poi su **Conferma eliminazione**. Un connettore a cui hai effettuato l'accesso mostra invece **Disconnetti**: una volta disconnesso, fai clic su **Elimina invece il connettore** sotto il relativo avviso, poi su **Conferma eliminazione**.

### Se la connessione viene rifiutata

Quando aggiungi il connettore:

| Messaggio | Causa |
| --- | --- |
| This MCP URL is not allowed. | Indirizzo locale, IP privato, credenziali nell'URL o protocollo diverso da `http` / `https` |
| An MCP URL used with an API key must use HTTPS. | Hai indicato una chiave API, ma l'URL del server usa `http` |
| This MCP took too long to respond. | Oltre 10 secondi per accettare la connessione o rispondere a `tools/list` |
| This MCP exposes N tools, the limit is 200. | Più di 200 strumenti |
| The schema of the tool "name" on this MCP is too large. | Uno schema di strumento superiore a 32 KB |
| This MCP has a tool name longer than 200 characters. | Un nome di strumento superiore a 200 caratteri |
| Choose a different name for this MCP connector. | Il nome non contiene caratteri alfanumerici oppure è riservato a un connettore integrato |
| MCP connector name is already in use. | Esiste già un connettore con quel nome |
| Paid access required. Check your subscription state in your Account settings. | L'abbonamento non è attivo |
| Your team does not allow personal custom MCP connectors. | Il team ha disattivato i connettori MCP personalizzati personali |
| Too many custom MCP connection attempts. Please try again in a minute. | Più di cinque tentativi di aggiunta in un minuto |
| Could not connect to this MCP. | Il server non è raggiungibile o ha risposto in modo inatteso |
| Could not connect to this MCP. Check the URL and try again. | Messaggio predefinito per qualsiasi altro caso, ad esempio un URL senza schema (`example.com/mcp`) |
| This MCP refused the API key. | Mammouth ha verificato la chiave sul server, che l'ha rifiutata |
| Could not save these credentials. | L'ID client o il secret inviato è stato rifiutato |
| No OAuth endpoint was found at this address. If this server takes an API key or an OAuth client you registered on it, use that instead. | Il server richiede l'autenticazione ma non pubblica metadati OAuth: usa **Usa una chiave API** oppure **Usa il tuo client OAuth** |

Quando ti colleghi con OAuth, Mammouth apre una finestra sul server di autorizzazione. Se i requisiti indicati sopra non sono soddisfatti, il flusso non si completa; quando chiudi la finestra, Mammouth segnala **Connection cancelled**. Verifica i requisiti uno per uno.

---

## 💡 Esempi di utilizzo

- **«Trova l'ultima email di Alice sul rapporto Q3»** — Il connettore Microsoft 365 cerca nella posta in arrivo
- **«Prepara una risposta all'ultima email di Alice, senza inviarla»** — Il connettore Microsoft 365 crea la bozza, dopo la tua approvazione
- **«Riassumi le issue aperte nel repository frontend»** — Il connettore GitHub recupera i dati delle issue
- **«Cosa dice la nostra roadmap di prodotto sulla prossima versione?»** — Il connettore Notion cerca nel tuo spazio di lavoro
- **«Qual è lo stato del ticket PROJ-1234?»** — Il connettore Atlassian recupera l'issue Jira

---

## 📚 Guide di connessione

Guide dettagliate per collegare servizi specifici come [connettori MCP personalizzati](#custom-mcp):

- **[Google: Gmail, Drive, Docs, Sheets, Slides, Calendar, Tasks e Chat](./guides/google/)**
- **[GitLab](./guides/gitlab/)**
- **[Canva](./guides/canva/)**
- **[Meta Ads](./guides/meta-ads/)**

Altre guide saranno disponibili in seguito.

---

## ⚠️ Da sapere

- I connettori accedono ai dati solo quando poni esplicitamente una domanda che li richiede.
- Puoi scollegare un connettore in qualsiasi momento dalle impostazioni del tuo account.
- Per i team, il **proprietario principale** può configurare e distribuire i connettori a tutti i membri dalla pagina **Autorizzazioni**. Consulta [Team e aziende](../teams/).
- Un connettore del team si aggiunge con **Aggiungi connettore del team** nella pagina **Autorizzazioni**. Se il server usa una chiave, fai clic su **Questo MCP usa una chiave API** prima di **Continua**: un connettore del team accetta la chiave solo al momento della creazione.

---

## ➡️ E adesso?

👉 **[Per iniziare con Mammouth](../introduction-to-mammouth/)**

👉 **[Scegliere il modello di IA giusto](../choosing-the-right-ai-model/)**
