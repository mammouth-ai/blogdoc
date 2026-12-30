# Connectors (MCPs)

Connectors allow Mammouth to interact with your external tools and services directly from the chat. Powered by the **Model Context Protocol (MCP)**, they let the AI read and act on your data in real time — no copy-pasting required.

---

## ✅ Pre-built Connectors

Mammouth offers multiple pre-built connectors you can activate with one click from [your connector settings](https://mammouth.ai/app/account/settings/connectors).

### Microsoft 365 {#microsoft-365}

Microsoft 365 lets Mammouth search, read, and act on your Outlook emails, calendar, contacts, and OneDrive files, plus SharePoint and Teams with a work or school account.

When you connect it, choose your **Account type** before clicking **Connect**:

| Account | What Mammouth can use |
|---|---|
| **Work or school account** | Outlook mail, calendar, contacts, OneDrive, SharePoint, and Teams |
| **Personal account** (Outlook.com, Hotmail, Live) | Outlook mail, calendar, contacts, and OneDrive |

- **Administrator approval (work or school accounts):** an administrator of your Microsoft 365 organization must approve Mammouth once for everyone before anyone can connect. Under **Work or school account**, click **Copy approval link** to send them the link, or **Open** if you are the administrator. If Microsoft blocks the connection, Mammouth shows **Administrator approval required** with the same link.
- **Actions that change your data** (sending an email, creating an event, uploading a file, posting in Teams…) ask for your approval each time by default. You can change this per action under **Tool permissions** in the connector's details.
- **Connected before SharePoint, Teams, and actions were available?** In the connector's details, turn off **Active in chats**, click **Disconnect**, then connect again (choose **Work or school account** for SharePoint and Teams).
- **Teams meeting transcripts** are only available if a Teams administrator has turned on transcription and the meeting was transcribed.

---

## 🛠️ Custom MCP Connectors {#custom-mcp}

To connect a tool or service that isn't available as a pre-built connector—such as [**Gmail**](./guides/google/) or **Google Drive**—or to connect your own services, set up your own **custom MCP server**.

::: tip Need help connecting a service?
Ask our [MCP Assistant](https://mammouth.ai/app/assistants/join/b7e4fe25-aa1e-4fa3-9548-31ddabdad524) for step-by-step guidance on setting up your connector.
:::

To configure a custom MCP:

1. Click **Add a connector** on the **connectors page**: [mammouth.ai/app/account/settings/connectors](https://mammouth.ai/app/account/settings/connectors)
2. Enter a **Name** and your **MCP URL**, then click **Continue**. Nothing runs yet: Mammouth only asks your server which tools it exposes.
3. If your server needs authentication, Mammouth picks the screen from its answer: a sign-in window for **OAuth**, an **API key** field, or an **OAuth client** form — see below
4. On **Tool permissions**, choose **Always allow**, **Ask** or **Block** for each tool, then click **Add MCP**. Your connector is available in your chats.

::: info Finding the URL (step 2)
Check the official MCP documentation for the tool or service you want to connect. For example, search for “MCP” followed by the tool's name, then copy the URL listed in its documentation. It is usually provided explicitly, for example `https://mcp.stripe.com` or `https://mapstools.googleapis.com/mcp`.
:::

::: tip
Your server must be publicly accessible: local addresses (`localhost`, `127.0.0.1`) and private IPs are refused. An active subscription is required to add a custom connector. Check the [Model Context Protocol documentation](https://modelcontextprotocol.io/) for more details on setting up your own server.
:::

### Server requirements

Mammouth uses the **Streamable HTTP** transport only and calls `initialize` then `tools/list`.

When you add it, Mammouth calls `tools/list` once. If your server answers, the connector is ready.

If your server answers 401 or 403, the connector is created and Mammouth looks for OAuth first, then asks for an API key if it finds none. Click **Later** to finish the connection another time: the connector stays in your list and its details offer **Connect**.

### Automatic connection (recommended)

**Automatic connection** covers most OAuth servers and needs no setup on your end. After **Continue**, Mammouth discovers your OAuth endpoints, registers itself as a client on the fly and opens a sign-in window.

Your server must be served over HTTPS, accept **dynamic client registration** ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)) and accept the user being sent back to the redirect URI Mammouth shows you (`https://mammouth.ai/api/mcp/oauth/callback`).

Mammouth first checks `/.well-known/oauth-protected-resource` on your MCP server. If your authorization server sits on another domain, publish this file: its `resource` field repeats your MCP server URL and `authorization_servers` points at that domain.

If that file isn't published, or doesn't name an authorization server, Mammouth treats your MCP server's own domain as the authorization server and looks for its metadata at `/.well-known/oauth-authorization-server` (falling back to `/.well-known/openid-configuration` if that file is absent).

```json
{
  "issuer": "https://example.com",
  "authorization_endpoint": "https://example.com/oauth/authorize",
  "token_endpoint": "https://example.com/oauth/token",
  "registration_endpoint": "https://example.com/oauth/register",
  "response_types_supported": ["code"]
}
```

If the metadata Mammouth finds lists no `registration_endpoint`, it shows **This MCP actually requires manual configuration.** and asks you for a client ID and secret instead — see **Manual connection** below. You don't need to start over.

If the automatic connection fails, the window closes and the connector's details open. Click the arrow next to **Reconnect** and choose **Use an API key** or **Use your own OAuth client**.

### API key

If your server authenticates requests with a static key, Mammouth asks for it after **Continue**: paste it in **API key** and click **Save the key**. If your server announces OAuth but also accepts a key, choose **Use an API key** from the arrow next to **Reconnect** in the connector's details. Mammouth sends it as a bearer token (`Authorization: Bearer <key>`) on every request to your server. A server given an API key must be served over HTTPS.

To replace the key, disconnect the connector: its details then ask for a new key.

### Manual connection (client ID and secret)

**Manual connection** is for servers that don't support dynamic client registration. Mammouth opens the OAuth client form on its own when your server asks for one. Otherwise, choose **Use your own OAuth client** from the arrow next to **Reconnect** in the connector's details. Register Mammouth yourself on your server's developer console with the **Redirect URI** shown in the form, then enter the **Client ID** and, if your server requires one, the **Client secret** (leave it blank for a public client), and click **Continue**.

To change the client ID or secret later, disconnect the connector (turn off **Active in chats**, then **Disconnect**), then open **Manage connection** › **OAuth client** › **Edit**. **Reconnect** reuses the saved client. If you keep the same client ID, leave the secret empty to keep the saved one.

### Removing a custom connector

In the connector's details, turn off **Active in chats** under **Manage connection**. A connector that needs no sign-in then shows **Delete**: click it, then **Confirm delete**. A connector you signed in to shows **Disconnect** instead: once it is disconnected, click **Delete connector instead** under its notice, then **Confirm delete**.

### If the connection is refused

When you add the connector:

| Message | Cause |
| --- | --- |
| This MCP URL is not allowed. | Local address, private IP, credentials in the URL, or a protocol other than `http` / `https` |
| An MCP URL used with an API key must use HTTPS. | You supplied an API key but the server URL uses `http` |
| This MCP took too long to respond. | More than 10 seconds to accept the connection or to answer `tools/list` |
| This MCP exposes N tools, the limit is 200. | More than 200 tools |
| The schema of the tool "name" on this MCP is too large. | A tool schema over 32 KB |
| This MCP has a tool name longer than 200 characters. | A tool name over 200 characters |
| Choose a different name for this MCP connector. | A name with no alphanumeric character, or one reserved by a built-in connector |
| MCP connector name is already in use. | You already have a connector with this name |
| Paid access required. Check your subscription state in your Account settings. | Your subscription is inactive |
| Your team does not allow personal custom MCP connectors. | Personal connectors have been disabled by your team |
| Too many custom MCP connection attempts. Please try again in a minute. | More than five additions in a minute |
| Could not connect to this MCP. | The server is unreachable or answered unexpectedly |
| Could not connect to this MCP. Check the URL and try again. | Default message for any other case, such as a URL with no scheme (`example.com/mcp`) |
| This MCP refused the API key. | Mammouth tested the key against your server and it was rejected |
| Could not save these credentials. | The client ID or client secret you submitted was rejected |
| No OAuth endpoint was found at this address. If this server takes an API key or an OAuth client you registered on it, use that instead. | Your server asks for authentication but publishes no OAuth metadata: use **Use an API key** or **Use your own OAuth client** |

When you connect with OAuth, Mammouth opens a window to your authorization server. If the requirements above are not met, that window never completes and Mammouth reports **Connection cancelled** once you close it. Go back through the requirements one by one.

---

## 💡 Example Use Cases

- **"Find the last email from Alice about the Q3 report"** — Microsoft 365 connector searches your inbox
- **"Draft a reply to Alice's last email, but don't send it"** — Microsoft 365 connector creates the draft, after your approval
- **"Summarize the open issues in the frontend repo"** — GitHub connector pulls issue data
- **"What does our product roadmap say about the next release?"** — Notion connector searches your workspace
- **"What's the status of ticket PROJ-1234?"** — Atlassian connector looks up the Jira issue

---

## 📚 Connection Guides

Step-by-step tutorials for connecting specific services as a [custom MCP connector](#custom-mcp):

- **[Google Gmail, Drive, Docs, Sheets, Slides, Calendar, Tasks, Chat](./guides/google/)**
- **[GitLab](./guides/gitlab/)**
- **[Canva](./guides/canva/)**
- **[Meta Ads](./guides/meta-ads/)**

More guides are coming.

---

## ⚠️ Good to Know

- Connectors only access data when you explicitly ask a question that requires it.
- You can disconnect a connector at any time from your account settings.
- For Teams: the **main owner** can configure and deploy connectors for all team members via the **Permissions** page. See [Teams & Business](../teams/).
- A team connector is added with **Add team connector** on the **Permissions** page. If its server takes a key, click **This MCP uses an API key** before **Continue**: a team connector only takes its key when it is created.

---

## ➡️ What's Next?

👉 **[Get Started with Mammouth](../introduction-to-mammouth/)**

👉 **[Choose the right AI model](../choosing-the-right-ai-model/)**