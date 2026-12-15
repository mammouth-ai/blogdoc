# Connecter les services Google à Mammouth

La même configuration vaut pour Gmail, Drive, Calendar, Docs, Sheets, Slides, Chat et Tasks. Les étapes prennent Gmail comme exemple. Le tableau en fin de page donne l'URL du serveur et les API à activer pour chaque service.

## 1. Ajouter le connecteur

- Ouvrez les **paramètres des connecteurs** dans Mammouth.
- Cliquez sur **Ajouter un serveur MCP personnalisé**.
- Saisissez **Gmail** comme nom et `https://gmailmcp.googleapis.com/mcp/v1` comme URL du serveur, puis cliquez sur **Continuer**.
- Mammouth affiche **Ce serveur nécessite en fait une configuration manuelle.** et ouvre le formulaire du client OAuth. Gardez-le ouvert.

## 2. Configurer Google Cloud

Deux configurations possibles :

- **Mode personnel** : la plus rapide. Google ne la déconnecte pas au bout de 7 jours et n'affiche aucun écran d'avertissement, mais seul le compte Google qui la crée peut se connecter.
- **Projet standard** : nécessaire si d'autres personnes, comme votre équipe, se connectent avec leur propre compte Google.

### Mode personnel

- Connectez-vous à Google avec le compte que vous allez relier à Mammouth, puis ouvrez la [page de configuration du mode personnel](https://console.cloud.google.com/auth/overview/personal).
- Saisissez un nom d'application, par exemple *Mammouth*, et choisissez **Application Web**.
- Ajoutez cet URI de redirection autorisé :  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Cochez **Utiliser ce client pour un agent basé sur l'IA** (requis pour Gmail MCP).
- Créez le client, puis copiez son **ID client** et son **secret client**. Google n'affiche le secret complet qu'une seule fois.
- Dans le projet créé par Google, ouvrez **API et services** et activez **Gmail API** et **Gmail MCP API** (`gmailmcp.googleapis.com`).
- Passez directement à la section 5.

::: info
Tout autre compte Google reçoit une erreur `client_user_mismatch` avec ce client. Sur cette page, sélectionnez un projet déjà en mode personnel ou créez-en un nouveau. Un projet qui n'est pas en mode personnel ne peut pas y passer. Avec un compte Google Workspace, votre administrateur devra peut-être encore autoriser l'accès à Gmail.
:::

### Projet standard

- Ouvrez la [console Google Cloud](https://console.cloud.google.com/) et créez un nouveau projet pour Mammouth, puis sélectionnez-le dans le sélecteur de projet en haut de la console. Évitez de réutiliser un projet existant : sa publication à la section 3 s'applique à tous ses clients OAuth.
- Dans **API et services**, activez **Gmail API** et **Gmail MCP API** (`gmailmcp.googleapis.com`).

## 3. Configurer l'écran de consentement

- Ouvrez **Google Auth Platform** et cliquez sur **Commencer** (si le projet a déjà un écran de consentement, vérifiez plutôt ces valeurs dans **Branding** et **Cible**) :
  - **Informations sur l'application** : saisissez un nom d'application, par exemple *Mammouth*, et votre e-mail d'assistance.
  - **Cible** : choisissez **Externe**.
  - **Coordonnées** : saisissez votre e-mail.
  - **Terminer** : acceptez le règlement, puis cliquez sur **Créer**.
- Ouvrez **Branding** et renseignez :
  - **Page d'accueil de l'application** et **Lien vers les règles de confidentialité de l'application**. Si vous n'avez pas de site, utilisez `https://mammouth.ai` et `https://info.mammouth.ai/docs/privacy-policy/`. Ils conviennent tant que vous ne demandez pas de validation à Google, qui exige un domaine qui vous appartient.
  - **Domaines autorisés** : ajoutez le domaine de ces liens, par exemple `mammouth.ai`.
  - Laissez le **Logo de l'application** vide : un logo oblige Google à valider votre application.
  - Cliquez sur **Enregistrer**.
- Ouvrez **Cible**, cliquez sur **Publier l'application**, puis sur **Confirmer**. L'état de la publication passe à **En production**. Pas besoin de validation Google : jusqu'à 100 utilisateurs peuvent se connecter, chacun en acceptant un écran d'avertissement (voir la section 5).

::: warning
Tant que l'application est en mode **Test**, Google déconnecte Mammouth au bout de 7 jours. Publiez-la pour rester connecté.
:::

::: tip
Avec un compte Google Workspace utilisé seulement dans votre organisation, et un projet qui appartient à cette organisation, choisissez plutôt **Interne** à l'étape **Cible** : pas de validation, pas d'écran d'avertissement, pas de publication.
:::

## 4. Créer les identifiants OAuth

- Accédez à **API et services → Identifiants → Créer des identifiants → ID client OAuth**.
- Choisissez **Application Web** et donnez-lui un nom, par exemple *Mammouth Gmail*.
- Ajoutez cet URI de redirection autorisé :  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Cochez **Utiliser ce client pour un agent basé sur l'IA** (requis pour Gmail MCP).
- Créez le client, puis copiez son **ID client** et son **secret client**.

## 5. Se connecter dans Mammouth

- Revenez au formulaire du client OAuth et saisissez l'ID client et le secret client.
- Cliquez sur **Continuer**, puis autorisez Gmail dans la fenêtre Google.
- Avec un projet standard en **Externe**, Google affiche **Google n'a pas validé cette application** : cliquez sur **Paramètres avancés**, puis sur **Accéder à [nom de votre application] (non sécurisé)**. C'est votre propre application, vous pouvez continuer sans risque. Le mode personnel et les applications **Interne** n'affichent pas cet écran.
- Dans **Autorisations des outils**, choisissez **Toujours autoriser**, **Demander** ou **Bloquer** pour chaque outil, puis cliquez sur **Ajouter un MCP**.
- Testez avec : « Trouve le dernier e-mail de [nom]. »

**Gardez votre secret client privé. Saisissez-le uniquement dans Mammouth.**

::: info
Si votre connecteur Google se déconnecte au bout d'environ une heure, il a été connecté avant une correction de ce parcours. Déconnectez-le dans les **paramètres des connecteurs**, puis reconnectez-le une fois.
:::

## Autres services Google disponibles via MCP

Les sections 2 à 4 valent pour tous les services : un même projet et un même client OAuth peuvent servir pour tous. Pour chaque service que vous souhaitez utiliser, activez **à la fois** son API produit et son API MCP dans la **[console Google Cloud](https://console.cloud.google.com/) → API et services**. Utilisez l'URL du serveur MCP correspondante dans Mammouth.

| Service | URL du serveur MCP | API à activer |
|---|---|---|
| Gmail | `https://gmailmcp.googleapis.com/mcp/v1` | Gmail API (`gmail.googleapis.com`) ; Gmail MCP API (`gmailmcp.googleapis.com`) |
| Drive | `https://drivemcp.googleapis.com/mcp/v1` | Google Drive API (`drive.googleapis.com`) ; Drive MCP API (`drivemcp.googleapis.com`) |
| Docs | `https://docsmcp.googleapis.com/mcp/v1` | Google Docs API (`docs.googleapis.com`) ; Docs MCP API (`docsmcp.googleapis.com`) |
| Sheets | `https://sheetsmcp.googleapis.com/mcp/v1` | Google Sheets API (`sheets.googleapis.com`) ; Sheets MCP API (`sheetsmcp.googleapis.com`) |
| Slides | `https://slidesmcp.googleapis.com/mcp/v1` | Google Slides API (`slides.googleapis.com`) ; Slides MCP API (`slidesmcp.googleapis.com`) |
| Calendar | `https://calendarmcp.googleapis.com/mcp/v1` | Google Calendar API (`calendar-json.googleapis.com`) ; Calendar MCP API (`calendarmcp.googleapis.com`) |
| Chat | `https://chatmcp.googleapis.com/mcp/v1` | Google Chat API (`chat.googleapis.com`) ; Chat MCP API (`chatmcp.googleapis.com`) |
| Tasks | `https://tasksmcp.googleapis.com/mcp/v1` | Tasks MCP API (`tasksmcp.googleapis.com`) |

**Remarque :** Tasks ne nécessite pas d'API produit distincte. Google répertorie également People API, Classroom et Universal Search en tant qu'aperçus développeur ; leur disponibilité peut varier. [Guide de configuration de Google](https://developers.google.com/workspace/guides/configure-mcp-servers).

**Chat :** pour envoyer des messages, [configurez aussi une app Chat](https://developers.google.com/workspace/guides/configure-mcp-servers#configure-chat-app) dans le même projet. La lecture des conversations n'en a pas besoin.
