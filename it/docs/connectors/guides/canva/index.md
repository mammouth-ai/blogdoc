# Collegare Canva a Mammouth

Ti servono un account Canva e un abbonamento Mammouth attivo.

## A. Creare le credenziali Canva

1. Nel [portale sviluppatori di Canva](https://www.canva.dev/docs/), apri **Your apps** e fai clic su **Create an app**.
2. Assegna all'app un nome di massimo 18 caratteri, ad esempio `Mammouth`.
3. In **Who can use your app?**, scegli **Anyone on Canva** per l'uso normale. **Restricted to your Canva team** è destinato ai team Enterprise. La scelta è definitiva. Fai clic su **Create app**.
4. Vai su **Outside Canva** e fai clic su **Start integrating**.
5. In **Configuration → Integration methods**, attiva **Canva MCP**.
6. In **Credentials**, copia il **Client ID**, poi fai clic su **Generate secret** e copia il **Client secret**. ⚠️ Il secret viene mostrato una sola volta.
7. In **Outside Canva → Redirect URLs**, aggiungi esattamente questo URL:
   ```
   https://mammouth.ai/api/mcp/oauth/callback
   ```

## B. Aggiungere il connettore in Mammouth

8. Apri le [impostazioni dei connettori](https://mammouth.ai/app/account/settings/connectors) e aggiungi il connettore Canva.
9. Incolla il **Client ID** e il **Client secret** nel modulo OAuth.

10. Fai clic su **Continue** e autorizza l'accesso nella finestra Canva.
11. In **Tool permissions**, scegli **Always allow**, **Ask** o **Block** per ogni strumento (**Ask** è consigliato per le modifiche), quindi fai clic su **Add MCP**.

## C. Verificare il connettore

12. In una chat, chiedi: «Mostrami il design Canva modificato più di recente».

Per saperne di più, consulta la [documentazione di Canva](https://www.canva.dev/docs/).

---

👉 [**Torna ai connettori**](../../)
