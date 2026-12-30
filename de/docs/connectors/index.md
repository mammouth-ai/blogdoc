# Konnektoren (MCPs)

Konnektoren ermöglichen Mammouth, direkt im Chat mit deinen externen Tools und Diensten zu interagieren. Sie basieren auf dem **Model Context Protocol (MCP)** und erlauben der KI, deine Daten in Echtzeit zu lesen und zu nutzen – ganz ohne Kopieren und Einfügen.

---

## ✅ Vorgefertigte Konnektoren

Mammouth bietet mehrere vorgefertigte Konnektoren, die du mit einem Klick in [deinen Konnektoreinstellungen](https://mammouth.ai/app/account/settings/connectors) aktivieren kannst.

### Microsoft 365 {#microsoft-365}

Mit Microsoft 365 kann Mammouth deine Outlook-E-Mails, deinen Kalender, deine Kontakte und OneDrive-Dateien durchsuchen, lesen und bearbeiten, mit einem Geschäfts-, Schul- oder Unikonto auch SharePoint und Teams.

Wähle beim Verbinden deinen **Kontotyp**, bevor du auf **Verbinden** klickst:

| Konto | Was Mammouth nutzen kann |
|---|---|
| **Geschäfts-, Schul- oder Unikonto** | Outlook-E-Mails, Kalender, Kontakte, OneDrive, SharePoint und Teams |
| **Persönliches Konto** (Outlook.com, Hotmail, Live) | Outlook-E-Mails, Kalender, Kontakte und OneDrive |

- **Freigabe durch einen Administrator (Geschäfts-, Schul- oder Unikonten):** Ein Administrator deiner Microsoft-365-Organisation muss Mammouth einmal für alle freigeben, bevor sich jemand verbinden kann. Klicke unter **Geschäfts-, Schul- oder Unikonto** auf **Genehmigungslink kopieren**, um ihm den Link zu schicken, oder auf **Öffnen**, wenn du selbst Administrator bist. Blockiert Microsoft die Verbindung, zeigt Mammouth **Administratorgenehmigung erforderlich** mit demselben Link an.
- **Aktionen, die deine Daten ändern** (E-Mail senden, Termin erstellen, Datei hochladen, in Teams posten …), musst du standardmäßig jedes Mal bestätigen. Du kannst das für jede Aktion unter **Tool-Berechtigungen** in den Details des Konnektors ändern.
- **Vor SharePoint, Teams und den Aktionen verbunden?** Deaktiviere in den Details des Konnektors **In Chats aktiv**, klicke auf **Trennen** und verbinde ihn erneut (wähle **Geschäfts-, Schul- oder Unikonto** für SharePoint und Teams).
- **Transkripte von Teams-Besprechungen** gibt es nur, wenn ein Teams-Administrator die Transkription aktiviert hat und die Besprechung transkribiert wurde.

---

## 🛠️ Eigene MCP-Konnektoren {#custom-mcp}

Um ein Tool oder einen Dienst zu verbinden, der nicht als vorgefertigter Konnektor verfügbar ist – zum Beispiel [**Gmail**](./guides/google/) oder **Google Drive** – oder deine eigenen Dienste anzubinden, richte deinen eigenen **MCP-Server** ein.

::: tip Hilfe beim Verbinden eines Dienstes?
Bitte unseren [MCP-Assistenten](https://mammouth.ai/app/assistants/join/b7e4fe25-aa1e-4fa3-9548-31ddabdad524) um eine Schritt-für-Schritt-Anleitung zur Einrichtung deines Konnektors.
:::

So richtest du einen eigenen MCP ein:

1. Klicke auf der **Konnektorenseite** auf **Connector hinzufügen**: [mammouth.ai/app/account/settings/connectors](https://mammouth.ai/app/account/settings/connectors)
2. Gib unter **Name** einen Namen und unter **MCP-URL** deine URL ein und klicke dann auf **Weiter**. Dabei wird noch nichts ausgeführt: Mammouth fragt deinen Server nur, welche Tools er bereitstellt.
3. Wenn dein Server eine Authentifizierung erfordert, wählt Mammouth den passenden Bildschirm anhand seiner Antwort: ein Anmeldefenster für **OAuth**, ein Feld für den **API-Schlüssel** oder ein Formular für den **OAuth-Client** – siehe unten
4. Wähle unter **Tool-Berechtigungen** für jedes Tool **Immer erlauben**, **Fragen** oder **Blockieren** und klicke dann auf **MCP hinzufügen**. Dein Konnektor steht in deinen Chats zur Verfügung.

::: info URL finden (Schritt 2)
Sieh in der offiziellen MCP-Dokumentation des Tools oder Dienstes nach, den du verbinden möchtest. Suche zum Beispiel nach „MCP“ zusammen mit dem Namen des Tools und kopiere die in der Dokumentation angegebene URL. Sie wird normalerweise ausdrücklich genannt, zum Beispiel `https://mcp.stripe.com` oder `https://mapstools.googleapis.com/mcp`.
:::

::: tip
Dein Server muss öffentlich erreichbar sein: Lokale Adressen (`localhost`, `127.0.0.1`) und private IP-Adressen werden abgelehnt. Zum Hinzufügen eines eigenen Konnektors ist ein aktives Abonnement erforderlich. Weitere Informationen zur Einrichtung eines eigenen Servers findest du in der [Dokumentation zum Model Context Protocol](https://modelcontextprotocol.io/).
:::

### Anforderungen an den Server

Mammouth verwendet ausschließlich den Transport **Streamable HTTP** und ruft zuerst `initialize` und dann `tools/list` auf.

Beim Hinzufügen ruft Mammouth `tools/list` einmal auf. Antwortet dein Server, ist der Konnektor einsatzbereit.

Wenn dein Server mit 401 oder 403 antwortet, wird der Konnektor erstellt und Mammouth sucht zuerst nach OAuth. Findet es keines, fragt es nach einem API-Schlüssel. Klicke auf **Später**, um die Verbindung ein anderes Mal abzuschließen: Der Konnektor bleibt in deiner Liste, und seine Details bieten **Verbinden** an.

### Automatische Verbindung (empfohlen)

Die **automatische Verbindung** funktioniert mit den meisten OAuth-Servern und erfordert keine Einrichtung deinerseits. Nach **Weiter** ermittelt Mammouth deine OAuth-Endpunkte, registriert sich automatisch als Client und öffnet ein Anmeldefenster.

Dein Server muss über HTTPS erreichbar sein, **dynamische Clientregistrierung** ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)) unterstützen und die Weiterleitung des Nutzers an die von Mammouth angezeigte Redirect-URI zulassen (`https://mammouth.ai/api/mcp/oauth/callback`).

Mammouth prüft zuerst `/.well-known/oauth-protected-resource` auf deinem MCP-Server. Liegt dein Autorisierungsserver auf einer anderen Domain, veröffentliche diese Datei: Ihr Feld `resource` enthält erneut die URL deines MCP-Servers, und `authorization_servers` verweist auf diese Domain.

Wurde diese Datei nicht veröffentlicht oder enthält sie keinen Autorisierungsserver, behandelt Mammouth die Domain deines MCP-Servers als Autorisierungsserver und sucht dessen Metadaten unter `/.well-known/oauth-authorization-server` (falls diese Datei fehlt, unter `/.well-known/openid-configuration`).

```json
{
  "issuer": "https://example.com",
  "authorization_endpoint": "https://example.com/oauth/authorize",
  "token_endpoint": "https://example.com/oauth/token",
  "registration_endpoint": "https://example.com/oauth/register",
  "response_types_supported": ["code"]
}
```

Führen die von Mammouth gefundenen Metadaten keinen `registration_endpoint` auf, zeigt Mammouth **Dieser MCP erfordert tatsächlich eine manuelle Konfiguration.** an und fragt dich stattdessen nach einer Client-ID und einem Secret. Siehe **Manuelle Verbindung** weiter unten. Du musst nicht von vorn anfangen.

Schlägt die automatische Verbindung fehl, schließt sich das Fenster und die Details des Konnektors öffnen sich. Klicke auf den Pfeil neben **Erneut verbinden** und wähle **API-Schlüssel verwenden** oder **Eigenen OAuth-Client verwenden**.

### API-Schlüssel

Wenn dein Server Anfragen mit einem statischen Schlüssel authentifiziert, fragt Mammouth nach **Weiter** danach: Füge ihn unter **API-Schlüssel** ein und klicke auf **Schlüssel speichern**. Kündigt dein Server OAuth an, akzeptiert aber auch einen Schlüssel, wähle in den Details des Konnektors über den Pfeil neben **Erneut verbinden** die Option **API-Schlüssel verwenden**. Mammouth sendet ihn bei jeder Anfrage an deinen Server als Bearer-Token (`Authorization: Bearer <key>`). Ein Server, für den ein API-Schlüssel angegeben wurde, muss über HTTPS erreichbar sein.

Um den Schlüssel zu ersetzen, trenne den Konnektor: Seine Details fragen dann nach einem neuen Schlüssel.

### Manuelle Verbindung (Client-ID und Secret)

Die **manuelle Verbindung** ist für Server gedacht, die keine dynamische Clientregistrierung unterstützen. Mammouth öffnet das Formular für den OAuth-Client von selbst, wenn dein Server danach verlangt. Andernfalls wähle in den Details des Konnektors über den Pfeil neben **Erneut verbinden** die Option **Eigenen OAuth-Client verwenden**. Registriere Mammouth selbst in der Entwicklerkonsole deines Servers mit der im Formular angezeigten **Weiterleitungs-URI**. Gib dann die **Client-ID** und – falls dein Server sie erfordert – das **Client-Secret** ein (bei einem öffentlichen Client lässt du das Feld leer) und klicke auf **Weiter**.

Um die Client-ID oder das Secret später zu ändern, trenne den Konnektor (**In Chats aktiv** deaktivieren, dann **Trennen**) und öffne anschließend **Verbindung verwalten** › **OAuth-Client** › **Bearbeiten**. **Erneut verbinden** verwendet den gespeicherten Client wieder. Behältst du dieselbe Client-ID, lass das Secret leer, um das gespeicherte beizubehalten.

### Eigenen Konnektor entfernen

Deaktiviere in den Details des Konnektors unter **Verbindung verwalten** die Option **In Chats aktiv**. Ein Konnektor ohne Anmeldung zeigt dann **Löschen**: Klicke darauf und anschließend auf **Löschen bestätigen**. Ein Konnektor, bei dem du dich angemeldet hast, zeigt stattdessen **Trennen**: Sobald er getrennt ist, klicke unter seinem Hinweis auf **Stattdessen Connector löschen** und dann auf **Löschen bestätigen**.

### Wenn die Verbindung abgelehnt wird

Beim Hinzufügen des Konnektors:

| Meldung | Ursache |
| --- | --- |
| This MCP URL is not allowed. | Lokale Adresse, private IP, Zugangsdaten in der URL oder anderes Protokoll als `http` / `https` |
| An MCP URL used with an API key must use HTTPS. | Du hast einen API-Schlüssel angegeben, aber die Server-URL verwendet `http` |
| This MCP took too long to respond. | Mehr als 10 Sekunden, um die Verbindung anzunehmen oder auf `tools/list` zu antworten |
| This MCP exposes N tools, the limit is 200. | Mehr als 200 Tools |
| The schema of the tool "name" on this MCP is too large. | Ein Tool-Schema mit mehr als 32 KB |
| This MCP has a tool name longer than 200 characters. | Ein Toolname mit mehr als 200 Zeichen |
| Choose a different name for this MCP connector. | Der Name enthält kein alphanumerisches Zeichen oder ist für einen integrierten Konnektor reserviert |
| MCP connector name is already in use. | Du hast bereits einen Konnektor mit diesem Namen |
| Paid access required. Check your subscription state in your Account settings. | Dein Abonnement ist inaktiv |
| Your team does not allow personal custom MCP connectors. | Dein Team hat persönliche eigene MCP-Konnektoren deaktiviert |
| Too many custom MCP connection attempts. Please try again in a minute. | Mehr als fünf Hinzufügungen innerhalb einer Minute |
| Could not connect to this MCP. | Der Server ist nicht erreichbar oder hat unerwartet geantwortet |
| Could not connect to this MCP. Check the URL and try again. | Standardmeldung für alle anderen Fälle, zum Beispiel eine URL ohne Schema (`example.com/mcp`) |
| This MCP refused the API key. | Mammouth hat den Schlüssel auf deinem Server getestet, der ihn jedoch abgelehnt hat |
| Could not save these credentials. | Die angegebene Client-ID oder das Client-Secret wurde abgelehnt |
| No OAuth endpoint was found at this address. If this server takes an API key or an OAuth client you registered on it, use that instead. | Dein Server verlangt eine Authentifizierung, veröffentlicht aber keine OAuth-Metadaten: Verwende **API-Schlüssel verwenden** oder **Eigenen OAuth-Client verwenden** |

Wenn du dich per OAuth verbindest, öffnet Mammouth ein Fenster zu deinem Autorisierungsserver. Sind die oben genannten Anforderungen nicht erfüllt, wird der Vorgang nicht abgeschlossen. Sobald du das Fenster schließt, meldet Mammouth **Connection cancelled**. Gehe die Anforderungen der Reihe nach durch.

---

## 💡 Beispiele für Anwendungsfälle

- **„Finde die letzte E-Mail von Alice zum Q3-Bericht“** – der Microsoft-365-Konnektor durchsucht deinen Posteingang
- **„Entwirf eine Antwort auf Alices letzte E-Mail, aber sende sie nicht“** – der Microsoft-365-Konnektor erstellt den Entwurf, nach deiner Bestätigung
- **„Fasse die offenen Issues im Frontend-Repository zusammen“** – der GitHub-Konnektor ruft die Issue-Daten ab
- **„Was steht in unserer Produkt-Roadmap zur nächsten Veröffentlichung?“** – der Notion-Konnektor durchsucht deinen Arbeitsbereich
- **„Wie ist der Status von Ticket PROJ-1234?“** – der Atlassian-Konnektor ruft das Jira-Issue ab

---

## 📚 Anleitungen zum Verbinden

Schritt-für-Schritt-Anleitungen zum Verbinden bestimmter Dienste als [eigener MCP-Konnektor](#custom-mcp):

- **[Google: Gmail, Drive, Docs, Sheets, Slides, Calendar, Tasks und Chat](./guides/google/)**
- **[GitLab](./guides/gitlab/)**
- **[Canva](./guides/canva/)**
- **[Meta Ads](./guides/meta-ads/)**

Weitere Anleitungen folgen.

---

## ⚠️ Gut zu wissen

- Konnektoren greifen nur auf Daten zu, wenn du ausdrücklich eine Frage stellst, für die diese Daten benötigt werden.
- Du kannst einen Konnektor jederzeit in deinen Kontoeinstellungen trennen.
- Für Teams gilt: Der **Hauptinhaber** kann Konnektoren auf der Seite **Berechtigungen** für alle Teammitglieder einrichten und bereitstellen. Siehe [Teams & Unternehmen](../teams/).
- Ein Team-Konnektor wird auf der Seite **Berechtigungen** mit **Team-Connector hinzufügen** hinzugefügt. Wenn sein Server einen Schlüssel verwendet, klicke vor **Weiter** auf **Dieser MCP verwendet einen API-Schlüssel**: Ein Team-Konnektor nimmt seinen Schlüssel nur bei der Erstellung entgegen.

---

## ➡️ Wie geht es weiter?

👉 **[Erste Schritte mit Mammouth](../introduction-to-mammouth/)**

👉 **[Das richtige KI-Modell wählen](../choosing-the-right-ai-model/)**
