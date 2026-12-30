# Canva mit Mammouth verbinden

Du benötigst ein Canva-Konto und ein aktives Mammouth-Abonnement.

## A. Canva-Zugangsdaten erstellen

1. Öffne im [Canva Developer Portal](https://www.canva.dev/docs/) **Your apps** und klicke auf **Create an app**.
2. Gib deiner App einen Namen mit höchstens 18 Zeichen, zum Beispiel `Mammouth`.
3. Wähle unter **Who can use your app?** für die normale Nutzung **Anyone on Canva**. **Restricted to your Canva team** ist für Enterprise-Teams vorgesehen. Diese Auswahl ist endgültig. Klicke anschließend auf **Create app**.
4. Gehe zu **Outside Canva** und klicke auf **Start integrating**.
5. Aktiviere unter **Configuration → Integration methods** die Option **Canva MCP**.
6. Kopiere unter **Credentials** die **Client ID**, klicke dann auf **Generate secret** und kopiere das **Client secret**. ⚠️ Das Secret wird nur einmal angezeigt.
7. Füge unter **Outside Canva → Redirect URLs** genau diese URL hinzu:
   ```
   https://mammouth.ai/api/mcp/oauth/callback
   ```

## B. Konnektor in Mammouth hinzufügen

8. Öffne die [Konnektoreinstellungen](https://mammouth.ai/app/account/settings/connectors) und füge den Canva-Konnektor hinzu.
9. Füge die **Client ID** und das **Client secret** in das OAuth-Formular ein.

10. Klicke auf **Continue** und erteile den Zugriff im Canva-Fenster.
11. Wähle unter **Tool permissions** für jedes Tool **Always allow**, **Ask** oder **Block** (**Ask** wird für Änderungen empfohlen) und klicke dann auf **Add MCP**.

## C. Verbindung testen

12. Frage in einem Chat: „Zeig mir mein zuletzt bearbeitetes Canva-Design.“

Weitere Informationen findest du in der [Canva-Dokumentation](https://www.canva.dev/docs/).

---

👉 [**Zurück zu Konnektoren**](../../)
