# Connect Google services to Mammouth

The same setup works for Gmail, Drive, Calendar, Docs, Sheets, Slides, Chat and Tasks. The steps use Gmail as the example. The table at the end of this page gives the server URL and the APIs to enable for each service.

## 1. Add the connector

- Open **Connector settings** in Mammouth.
- Click **Add a custom MCP server**.
- Enter **Gmail** as the name and `https://gmailmcp.googleapis.com/mcp/v1` as the server URL, then click **Continue**.
- Mammouth shows **This server actually requires manual configuration.** and opens the OAuth client form. Keep it open.

## 2. Set up Google Cloud

Choose one of two setups:

- **Personal mode**: the quickest. Google never disconnects it after 7 days and shows no warning screen, but only the Google account that creates it can connect.
- **Standard project**: needed if other people, such as your team, connect with their own Google accounts.

### Personal mode

- Sign in to Google with the account you will connect to Mammouth, then open the [Personal mode setup page](https://console.cloud.google.com/auth/overview/personal).
- Enter an app name, such as *Mammouth*, and choose **Web application**.
- Add this authorized redirect URI:  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Check **Use this client for an AI-powered agent** (required for Gmail MCP).
- Create the client, then copy its **Client ID** and **Client secret**. Google shows the full secret only once.
- In the project Google created, open **APIs & Services** and enable **Gmail API** and **Gmail MCP API** (`gmailmcp.googleapis.com`).
- Skip to section 5.

::: info
Any other Google account gets a `client_user_mismatch` error with this client. On that page, select an existing Personal-mode project or create a new one. A project that isn't in Personal mode can't switch to it. With a Google Workspace account, your administrator may still need to allow access to Gmail.
:::

### Standard project

- Open the [Google Cloud Console](https://console.cloud.google.com/) and create a new project for Mammouth, then select it in the project selector at the top of the console. Avoid reusing an existing project: publishing it in section 3 applies to all its OAuth clients.
- Under **APIs & Services**, enable **Gmail API** and **Gmail MCP API** (`gmailmcp.googleapis.com`).

## 3. Configure the consent screen

- Open **Google Auth Platform** and click **Get started** (if the project already has a consent screen, check these values in **Branding** and **Audience** instead):
  - **App Information**: enter an app name, such as *Mammouth*, and your support email.
  - **Audience**: choose **External**.
  - **Contact Information**: enter your email.
  - **Finish**: accept the policy, then click **Create**.
- Open **Branding** and fill in:
  - **App home page** and **App privacy policy link**. If you don't have a website, use `https://mammouth.ai` and `https://info.mammouth.ai/docs/privacy-policy/`. They work as long as you don't request Google verification, which requires a domain you own.
  - **Authorized domains**: add the domain of these links, such as `mammouth.ai`.
  - Leave the **App logo** empty: a logo requires Google to verify your app.
  - Click **Save**.
- Open **Audience**, click **Publish app**, then **Confirm**. The publishing status becomes **In production**. You don't need Google verification: up to 100 users can connect, each accepting a warning screen (see section 5).

::: warning
While the app is in **Testing**, Google disconnects Mammouth after 7 days. Publish it to stay connected.
:::

::: tip
With a Google Workspace account used only within your organization, and a project that belongs to that organization, choose **Internal** under **Audience** instead: no verification, no warning screen, and no publishing needed.
:::

## 4. Create OAuth credentials

- Go to **APIs & Services → Credentials → Create credentials → OAuth client ID**.
- Choose **Web application** and give it a name, such as *Mammouth Gmail*.
- Add this authorized redirect URI:  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Check **Use this client for an AI-powered agent** (required for Gmail MCP).
- Create the client, then copy its **Client ID** and **Client secret**.

## 5. Connect in Mammouth

- Return to the OAuth client form and enter the Client ID and Client secret.
- Click **Continue**, then authorize Gmail in the Google window.
- With a standard project set to **External**, Google shows **Google hasn't verified this app**: click **Advanced**, then **Go to [your app name] (unsafe)**. It is your own app, so this is safe. Personal mode and **Internal** apps skip this screen.
- On **Tool permissions**, choose **Always allow**, **Ask** or **Block** for each tool, then click **Add MCP**.
- Test it with: “Find the latest email from [name].”

**Keep your client secret private. Enter it only in Mammouth.**

::: info
If your Google connector disconnects after about an hour, it was connected before a fix to this flow. Disconnect it in **Connector settings**, then connect it again once.
:::

## Other Google services available via MCP

Sections 2 to 4 apply to every service: one project and one OAuth client can serve them all. For each service you want to use, enable **both** its product API and MCP API in **[Google Cloud Console](https://console.cloud.google.com/) → APIs & Services**. Use the matching MCP server URL in Mammouth.

| Service | MCP server URL | APIs to enable |
|---|---|---|
| Gmail | `https://gmailmcp.googleapis.com/mcp/v1` | Gmail API (`gmail.googleapis.com`); Gmail MCP API (`gmailmcp.googleapis.com`) |
| Drive | `https://drivemcp.googleapis.com/mcp/v1` | Google Drive API (`drive.googleapis.com`); Drive MCP API (`drivemcp.googleapis.com`) |
| Docs | `https://docsmcp.googleapis.com/mcp/v1` | Google Docs API (`docs.googleapis.com`); Docs MCP API (`docsmcp.googleapis.com`) |
| Sheets | `https://sheetsmcp.googleapis.com/mcp/v1` | Google Sheets API (`sheets.googleapis.com`); Sheets MCP API (`sheetsmcp.googleapis.com`) |
| Slides | `https://slidesmcp.googleapis.com/mcp/v1` | Google Slides API (`slides.googleapis.com`); Slides MCP API (`slidesmcp.googleapis.com`) |
| Calendar | `https://calendarmcp.googleapis.com/mcp/v1` | Google Calendar API (`calendar-json.googleapis.com`); Calendar MCP API (`calendarmcp.googleapis.com`) |
| Chat | `https://chatmcp.googleapis.com/mcp/v1` | Google Chat API (`chat.googleapis.com`); Chat MCP API (`chatmcp.googleapis.com`) |
| Tasks | `https://tasksmcp.googleapis.com/mcp/v1` | Tasks MCP API (`tasksmcp.googleapis.com`) |

**Note:** Tasks does not require a separate product API. Google also lists People API, Classroom, and Universal Search as developer previews; availability may vary. [Google’s setup guide](https://developers.google.com/workspace/guides/configure-mcp-servers).

**Chat:** to send messages, also [configure a Chat app](https://developers.google.com/workspace/guides/configure-mcp-servers#configure-chat-app) in the same project. Reading conversations doesn't need one.
