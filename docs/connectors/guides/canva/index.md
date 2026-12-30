# Connect Canva to Mammouth

You need a Canva account and an active Mammouth subscription.

## A. Create your Canva credentials

1. In the [Canva Developer Portal](https://www.canva.dev/docs/), open **Your apps** and click **Create an app**.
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

8. Open [connector settings](https://mammouth.ai/app/account/settings/connectors) and **Add the canva connector**.
9. Paste the **Client ID** and **Client secret** into the OAuth form.

10. Click **Continue** and authorize access in the Canva window.
11. Under **Tool permissions**, choose **Always allow**, **Ask** or **Block** for each tool (**Ask** is recommended for changes), then click **Add MCP**.

## C. Test it

12. In a chat, ask: “Show me my most recently edited Canva design.”

For more details, see the [Canva documentation](https://www.canva.dev/docs/).

---

👉 [**Back to Connectors**](../../)