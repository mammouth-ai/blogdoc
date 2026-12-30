# Connect Canva to Mammouth

You need a Canva account and an active Mammouth subscription.

## A. Create your Canva credentials

1. In the [Canva Developer Portal](https://www.canva.dev/docs/apps/quickstart/), open **Your apps** and click **Create an app**.
2. Give your app a name of up to 18 characters, for example `Mammouth`.
3. Under **Who can use your app?**, choose **Anyone on Canva** for regular use. **Restricted to your Canva team** is for Enterprise teams. This choice is permanent. Then click **Create app**.
4. Go to **Outside Canva** and click **Start integrating**.
5. Under **Configuration → Integration methods**, enable **Canva MCP**.
6. Under **Credentials**, copy the **Client ID**, then click **Generate secret** and copy the **Client secret**. ⚠️ The secret is shown only once.
7. Under **Outside Canva → Redirect URLs**, add this exact URL:
   ```
   https://mammouth.ai/api/mcp/oauth/callback
   ```

## B. Add the connector in Mammouth

8. Open [connector settings](https://mammouth.ai/app/account/settings/connectors) and click **Add a connector**.
9. Enter a name, for example `Canva` (if it is rejected, try `My Canva`), and this **MCP URL**:
   ```
   https://api.canva.com/connect/v1/mcp
   ```
10. Click **Continue**, then paste the **Client ID** and **Client secret** into the OAuth form.
    - If a sign-in window opens and fails, close it. In the connector details, click the arrow next to **Reconnect**, then **Use your own OAuth client**.
11. Click **Continue** and authorize access in the Canva window.
12. Under **Tool permissions**, choose **Always allow**, **Ask** or **Block** for each tool (**Ask** is recommended for changes), then click **Add MCP**.

## C. Test it

13. In a chat, ask: “Show me my most recently edited Canva design.”

Keep your **Client secret** private and never paste it into a chat. If you get an error, send me the message shown (without the secret).

---

👉 **[Back to Connectors (MCPs)](../../)**
