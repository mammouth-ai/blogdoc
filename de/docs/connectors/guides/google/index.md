# Google-Dienste mit Mammouth verbinden

Die Einrichtung ist für Gmail, Drive, Calendar, Docs, Sheets, Slides, Chat und Tasks gleich. Die Schritte verwenden Gmail als Beispiel. Die Tabelle am Ende dieser Seite nennt für jeden Dienst die Server-URL und die zu aktivierenden APIs.

## 1. Konnektor hinzufügen

- Öffne die **Konnektor-Einstellungen** in Mammouth.
- Klicke auf **Benutzerdefinierten MCP-Server hinzufügen**.
- Gib **Gmail** als Namen und `https://gmailmcp.googleapis.com/mcp/v1` als Server-URL ein und klicke dann auf **Weiter**.
- Mammouth zeigt **Dieser Server erfordert tatsächlich eine manuelle Konfiguration.** an und öffnet das Formular für den OAuth-Client. Lass es geöffnet.

## 2. Google Cloud einrichten

Wähle eine von zwei Varianten:

- **Persönlicher Modus**: die schnellste. Google trennt die Verbindung nicht nach 7 Tagen und zeigt keinen Warnbildschirm, aber nur das Google-Konto, das sie erstellt, kann sich verbinden.
- **Standardprojekt**: nötig, wenn sich andere Personen, etwa dein Team, mit ihrem eigenen Google-Konto verbinden.

### Persönlicher Modus

- Melde dich bei Google mit dem Konto an, das du mit Mammouth verbinden willst, und öffne dann die [Einrichtungsseite für den persönlichen Modus](https://console.cloud.google.com/auth/overview/personal).
- Gib einen App-Namen ein, zum Beispiel *Mammouth*, und wähle **Webanwendung**.
- Füge diese autorisierte Weiterleitungs-URI hinzu:  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Aktiviere **Diesen Client für einen KI-basierten Agenten verwenden** (für Gmail MCP erforderlich).
- Erstelle den Client und kopiere die **Client-ID** und das **Client-Secret**. Google zeigt das vollständige Secret nur einmal an.
- Öffne im von Google erstellten Projekt **APIs & Dienste** und aktiviere die **Gmail API** und die **Gmail MCP API** (`gmailmcp.googleapis.com`).
- Fahre direkt mit Abschnitt 5 fort.

::: info
Jedes andere Google-Konto erhält mit diesem Client den Fehler `client_user_mismatch`. Wähle auf dieser Seite ein Projekt aus, das bereits im persönlichen Modus ist, oder erstelle ein neues. Ein Projekt, das nicht im persönlichen Modus ist, kann nicht dorthin wechseln. Bei einem Google-Workspace-Konto muss dein Administrator den Zugriff auf Gmail eventuell noch erlauben.
:::

### Standardprojekt

- Öffne die [Google Cloud Console](https://console.cloud.google.com/) und erstelle ein neues Projekt für Mammouth. Wähle es danach in der Projektauswahl oben in der Konsole aus. Verwende kein bestehendes Projekt: Die Veröffentlichung in Abschnitt 3 gilt für alle seine OAuth-Clients.
- Aktiviere unter **APIs & Dienste** die **Gmail API** und die **Gmail MCP API** (`gmailmcp.googleapis.com`).

## 3. Zustimmungsbildschirm konfigurieren

- Öffne **Google Auth Platform** und klicke auf **Jetzt starten** (hat das Projekt bereits einen Zustimmungsbildschirm, prüfe diese Werte stattdessen unter **Branding** und **Zielgruppe**):
  - **App-Informationen**: Gib einen App-Namen ein, zum Beispiel *Mammouth*, und deine Support-E-Mail.
  - **Zielgruppe**: Wähle **Extern**.
  - **Kontaktdaten**: Gib deine E-Mail ein.
  - **Fertigstellen**: Akzeptiere die Richtlinie und klicke auf **Erstellen**.
- Öffne **Branding** und fülle aus:
  - **Startseite der App** und **Link zur Datenschutzerklärung der App**. Wenn du keine Website hast, verwende `https://mammouth.ai` und `https://info.mammouth.ai/docs/privacy-policy/`. Das genügt, solange du keine Überprüfung durch Google beantragst, denn diese verlangt eine Domain, die dir gehört.
  - **Autorisierte Domains**: Füge die Domain dieser Links hinzu, zum Beispiel `mammouth.ai`.
  - Lass das **App-Logo** leer: Ein Logo verlangt eine Überprüfung deiner App durch Google.
  - Klicke auf **Speichern**.
- Öffne **Zielgruppe**, klicke auf **App veröffentlichen** und dann auf **Bestätigen**. Der Veröffentlichungsstatus wird zu **In Produktion**. Eine Überprüfung durch Google ist nicht nötig: Bis zu 100 Nutzer können sich verbinden, wenn sie jeweils einen Warnbildschirm bestätigen (siehe Abschnitt 5).

::: warning
Solange die App im Status **Testen** ist, trennt Google Mammouth nach 7 Tagen. Veröffentliche sie, um verbunden zu bleiben.
:::

::: tip
Mit einem Google-Workspace-Konto, das nur in deiner Organisation genutzt wird, und einem Projekt, das zu dieser Organisation gehört, wähle unter **Zielgruppe** stattdessen **Intern**: keine Überprüfung, kein Warnbildschirm, keine Veröffentlichung.
:::

## 4. OAuth-Anmeldedaten erstellen

- Gehe zu **APIs & Dienste → Anmeldedaten → Anmeldedaten erstellen → OAuth-Client-ID**.
- Wähle **Webanwendung** und gib einen Namen ein, zum Beispiel *Mammouth Gmail*.
- Füge diese autorisierte Weiterleitungs-URI hinzu:  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Aktiviere **Diesen Client für einen KI-basierten Agenten verwenden** (für Gmail MCP erforderlich).
- Erstelle den Client und kopiere anschließend die **Client-ID** und das **Client-Secret**.

## 5. Mit Mammouth verbinden

- Kehre zum Formular für den OAuth-Client zurück und gib die Client-ID und das Client-Secret ein.
- Klicke auf **Weiter** und autorisiere Gmail im Google-Fenster.
- Bei einem Standardprojekt mit **Extern** zeigt Google **Google hat diese App nicht überprüft** an: Klicke auf **Erweitert** und dann auf **Weiter zu [Name deiner App] (unsicher)**. Es ist deine eigene App, du kannst also gefahrlos fortfahren. Im persönlichen Modus und bei **Intern**-Apps erscheint dieser Bildschirm nicht.
- Wähle unter **Tool-Berechtigungen** für jedes Tool **Immer erlauben**, **Fragen** oder **Blockieren** und klicke dann auf **MCP hinzufügen**.
- Teste die Verbindung mit: „Finde die neueste E-Mail von [Name].“

**Halte dein Client-Secret geheim. Gib es nur in Mammouth ein.**

::: info
Wenn dein Google-Konnektor nach etwa einer Stunde getrennt wird, wurde er vor einer Korrektur dieses Ablaufs verbunden. Trenne ihn in den **Konnektor-Einstellungen** und verbinde ihn einmal neu.
:::

## Weitere Google-Dienste, die über MCP verfügbar sind

Die Abschnitte 2 bis 4 gelten für alle Dienste: Ein Projekt und ein OAuth-Client können für alle verwendet werden. Aktiviere für jeden gewünschten Dienst **sowohl** die Produkt-API als auch die MCP-API in der **[Google Cloud Console](https://console.cloud.google.com/) → APIs & Dienste**. Verwende in Mammouth die passende MCP-Server-URL.

| Dienst | MCP-Server-URL | Zu aktivierende APIs |
|---|---|---|
| Gmail | `https://gmailmcp.googleapis.com/mcp/v1` | Gmail API (`gmail.googleapis.com`); Gmail MCP API (`gmailmcp.googleapis.com`) |
| Drive | `https://drivemcp.googleapis.com/mcp/v1` | Google Drive API (`drive.googleapis.com`); Drive MCP API (`drivemcp.googleapis.com`) |
| Docs | `https://docsmcp.googleapis.com/mcp/v1` | Google Docs API (`docs.googleapis.com`); Docs MCP API (`docsmcp.googleapis.com`) |
| Sheets | `https://sheetsmcp.googleapis.com/mcp/v1` | Google Sheets API (`sheets.googleapis.com`); Sheets MCP API (`sheetsmcp.googleapis.com`) |
| Slides | `https://slidesmcp.googleapis.com/mcp/v1` | Google Slides API (`slides.googleapis.com`); Slides MCP API (`slidesmcp.googleapis.com`) |
| Calendar | `https://calendarmcp.googleapis.com/mcp/v1` | Google Calendar API (`calendar-json.googleapis.com`); Calendar MCP API (`calendarmcp.googleapis.com`) |
| Chat | `https://chatmcp.googleapis.com/mcp/v1` | Google Chat API (`chat.googleapis.com`); Chat MCP API (`chatmcp.googleapis.com`) |
| Tasks | `https://tasksmcp.googleapis.com/mcp/v1` | Tasks MCP API (`tasksmcp.googleapis.com`) |

**Hinweis:** Für Tasks ist keine separate Produkt-API erforderlich. Google führt außerdem People API, Classroom und Universal Search als Entwicklervorschauen auf; die Verfügbarkeit kann variieren. [Googles Einrichtungsanleitung](https://developers.google.com/workspace/guides/configure-mcp-servers).

**Chat:** Um Nachrichten zu senden, [konfiguriere zusätzlich eine Chat-App](https://developers.google.com/workspace/guides/configure-mcp-servers#configure-chat-app) im selben Projekt. Zum Lesen von Unterhaltungen ist keine nötig.
