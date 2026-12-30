# Connecteurs (MCP)

Les connecteurs permettent à Mammouth d'interagir avec vos outils et services externes directement depuis le chat. Propulsés par le **Model Context Protocol (MCP)**, ils permettent à l'IA de lire et d'utiliser vos données en temps réel, sans copier-coller.

---

## ✅ Connecteurs préconfigurés

Mammouth propose plusieurs connecteurs préconfigurés que vous pouvez activer en un clic depuis [les paramètres des connecteurs](https://mammouth.ai/app/account/settings/connectors).

### Microsoft 365 {#microsoft-365}

Microsoft 365 permet à Mammouth de rechercher, lire et agir sur vos emails Outlook, votre calendrier, vos contacts et vos fichiers OneDrive, ainsi que SharePoint et Teams avec un compte professionnel ou scolaire.

Au moment de le connecter, choisissez votre **Type de compte** avant de cliquer sur **Connecter** :

| Compte | Ce que Mammouth peut utiliser |
|---|---|
| **Compte professionnel ou scolaire** | Mails Outlook, calendrier, contacts, OneDrive, SharePoint et Teams |
| **Compte personnel** (Outlook.com, Hotmail, Live) | Mails Outlook, calendrier, contacts et OneDrive |

- **Approbation d'un administrateur (comptes professionnels ou scolaires) :** un administrateur de votre organisation Microsoft 365 doit approuver Mammouth une fois pour tout le monde avant que quiconque puisse se connecter. Sous **Compte professionnel ou scolaire**, cliquez sur **Copier le lien d’approbation** pour le lui transmettre, ou sur **Ouvrir** si vous êtes l'administrateur. Si Microsoft bloque la connexion, Mammouth affiche **Approbation de l’administrateur requise** avec le même lien.
- **Les actions qui modifient vos données** (envoyer un email, créer un événement, déposer un fichier, publier dans Teams…) vous sont soumises pour approbation à chaque fois par défaut. Vous pouvez changer ce réglage action par action sous **Autorisations des outils** dans le détail du connecteur.
- **Connecté avant l'arrivée de SharePoint, Teams et des actions ?** Dans le détail du connecteur, désactivez **Actif dans les chats**, cliquez sur **Déconnecter**, puis connectez-vous de nouveau (choisissez **Compte professionnel ou scolaire** pour SharePoint et Teams).
- **Les transcriptions de réunions Teams** ne sont disponibles que si un administrateur Teams a activé la transcription et que la réunion a été transcrite.

---

## 🛠️ Connecteurs MCP personnalisés {#custom-mcp}

Pour connecter un outil ou un service qui n’est pas proposé comme connecteur préconfiguré — par exemple [**Gmail**](./guides/google/) ou **Google Drive** — ou vos propres services, configurez votre propre **serveur MCP personnalisé**.

::: tip Besoin d’aide pour connecter un service ?
Demandez à notre [Assistant MCP](https://mammouth.ai/app/assistants/join/b7e4fe25-aa1e-4fa3-9548-31ddabdad524) de vous guider pas à pas dans la configuration de votre connecteur.
:::

Pour configurer un MCP personnalisé :

1. Cliquez sur **Ajouter un connecteur** sur la **page des connecteurs** : [mammouth.ai/app/account/settings/connectors](https://mammouth.ai/app/account/settings/connectors)
2. Saisissez un **Nom** et l'**URL du MCP**, puis cliquez sur **Continuer**. Rien ne s'exécute encore : Mammouth demande seulement à votre serveur quels outils il expose.
3. Si votre serveur nécessite une authentification, Mammouth choisit l'écran d'après sa réponse : une fenêtre de connexion pour **OAuth**, un champ **Clé API** ou un formulaire **Client OAuth** — voir ci-dessous
4. Dans **Autorisations des outils**, choisissez **Toujours autoriser**, **Demander** ou **Bloquer** pour chaque outil, puis cliquez sur **Ajouter un MCP**. Votre connecteur est disponible dans vos conversations.

::: info Trouver l'URL (étape 2)
Consultez la documentation MCP officielle de l'outil ou du service à connecter. Recherchez par exemple « MCP » suivi du nom de l'outil, puis copiez l'URL indiquée dans sa documentation. Elle est généralement fournie explicitement, par exemple `https://mcp.stripe.com` ou `https://mapstools.googleapis.com/mcp`.
:::

::: tip
Votre serveur doit être accessible publiquement : les adresses locales (`localhost`, `127.0.0.1`) et les IP privées sont refusées. Un abonnement actif est nécessaire pour ajouter un connecteur personnalisé. Consultez la [documentation du Model Context Protocol](https://modelcontextprotocol.io/) pour en savoir plus sur la configuration de votre propre serveur.
:::

### Prérequis du serveur

Mammouth utilise uniquement le transport **Streamable HTTP** et appelle `initialize`, puis `tools/list`.

Lors de l'ajout, Mammouth appelle `tools/list` une fois. Si votre serveur répond, le connecteur est prêt.

Si votre serveur répond 401 ou 403, le connecteur est créé et Mammouth cherche d'abord OAuth, puis vous demande une clé API s'il n'en trouve pas. Cliquez sur **Plus tard** pour terminer la connexion une autre fois : le connecteur reste dans votre liste et ses détails proposent **Connecter**.

### Connexion automatique (recommandée)

La **connexion automatique** fonctionne avec la plupart des serveurs OAuth et ne nécessite aucune configuration de votre part. Après **Continuer**, Mammouth découvre vos points de terminaison OAuth, s'enregistre comme client à la volée et ouvre une fenêtre de connexion.

Votre serveur doit être accessible en HTTPS, accepter l'**enregistrement dynamique de client** ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)) et autoriser le retour de l'utilisateur vers l'URI de redirection affichée par Mammouth (`https://mammouth.ai/api/mcp/oauth/callback`).

Mammouth vérifie d'abord `/.well-known/oauth-protected-resource` sur votre serveur MCP. Si votre serveur d'autorisation se trouve sur un autre domaine, publiez ce fichier : son champ `resource` reprend l'URL de votre serveur MCP et `authorization_servers` désigne ce domaine.

Si ce fichier n'est pas publié ou ne désigne aucun serveur d'autorisation, Mammouth considère le domaine de votre serveur MCP comme le serveur d'autorisation et recherche ses métadonnées à `/.well-known/oauth-authorization-server` (avec repli sur `/.well-known/openid-configuration` si le premier fichier est absent).

```json
{
  "issuer": "https://example.com",
  "authorization_endpoint": "https://example.com/oauth/authorize",
  "token_endpoint": "https://example.com/oauth/token",
  "registration_endpoint": "https://example.com/oauth/register",
  "response_types_supported": ["code"]
}
```

Si les métadonnées trouvées par Mammouth ne contiennent aucun `registration_endpoint`, il affiche **Ce MCP nécessite en fait une configuration manuelle.** et vous demande un ID client et un secret. Voir **Connexion manuelle** ci-dessous. Vous n'avez pas besoin de recommencer.

Si la connexion automatique échoue, la fenêtre se ferme et les détails du connecteur s'ouvrent. Cliquez sur la flèche à côté de **Reconnecter** et choisissez **Utiliser une clé API** ou **Utiliser votre propre client OAuth**.

### Clé API

Si votre serveur authentifie les requêtes avec une clé statique, Mammouth vous la demande après **Continuer** : collez-la dans **Clé API** et cliquez sur **Enregistrer la clé**. Si votre serveur annonce OAuth mais accepte aussi une clé, choisissez **Utiliser une clé API** depuis la flèche à côté de **Reconnecter** dans les détails du connecteur. Mammouth l'envoie à chaque requête vers votre serveur sous forme de jeton porteur (`Authorization: Bearer <key>`). Un serveur auquel une clé API est fournie doit être accessible en HTTPS.

Pour remplacer la clé, déconnectez le connecteur : ses détails vous demandent alors une nouvelle clé.

### Connexion manuelle (ID client et secret)

La **connexion manuelle** s'adresse aux serveurs qui ne prennent pas en charge l'enregistrement dynamique de client. Mammouth ouvre de lui-même le formulaire du client OAuth lorsque votre serveur en demande un. Sinon, choisissez **Utiliser votre propre client OAuth** depuis la flèche à côté de **Reconnecter** dans les détails du connecteur. Enregistrez vous-même Mammouth dans la console développeur de votre serveur avec l'**URI de redirection** affichée dans le formulaire, puis saisissez l'**ID client** et, si votre serveur en exige un, le **secret client** (laissez le champ vide pour un client public), et cliquez sur **Continuer**.

Pour modifier plus tard l'ID ou le secret client, déconnectez le connecteur (désactivez **Actif dans les chats**, puis **Déconnecter**), puis ouvrez **Gérer la connexion** › **Client OAuth** › **Modifier**. **Reconnecter** réutilise le client enregistré. Si vous gardez le même ID client, laissez le secret vide pour conserver celui qui est enregistré.

### Supprimer un connecteur personnalisé

Dans les détails du connecteur, désactivez **Actif dans les chats** sous **Gérer la connexion**. Un connecteur sans connexion à un compte affiche alors **Supprimer** : cliquez dessus, puis sur **Confirmer la suppression**. Un connecteur auquel vous vous êtes connecté affiche plutôt **Déconnecter** : une fois déconnecté, cliquez sur **Supprimer le connecteur à la place** sous son avertissement, puis sur **Confirmer la suppression**.

### Si la connexion est refusée

Lorsque vous ajoutez le connecteur :

| Message | Cause |
| --- | --- |
| This MCP URL is not allowed. | Adresse locale, IP privée, identifiants dans l'URL ou protocole autre que `http` / `https` |
| An MCP URL used with an API key must use HTTPS. | Vous avez fourni une clé API, mais l'URL du serveur utilise `http` |
| This MCP took too long to respond. | Plus de 10 secondes pour accepter la connexion ou répondre à `tools/list` |
| This MCP exposes N tools, the limit is 200. | Plus de 200 outils |
| The schema of the tool "name" on this MCP is too large. | Un schéma d'outil de plus de 32 Ko |
| This MCP has a tool name longer than 200 characters. | Un nom d'outil de plus de 200 caractères |
| Choose a different name for this MCP connector. | Nom sans caractère alphanumérique ou réservé par un connecteur intégré |
| MCP connector name is already in use. | Vous avez déjà un connecteur portant ce nom |
| Paid access required. Check your subscription state in your Account settings. | Votre abonnement est inactif |
| Your team does not allow personal custom MCP connectors. | Votre équipe a désactivé les connecteurs MCP personnalisés personnels |
| Too many custom MCP connection attempts. Please try again in a minute. | Plus de cinq ajouts en une minute |
| Could not connect to this MCP. | Le serveur est injoignable ou a répondu de manière inattendue |
| Could not connect to this MCP. Check the URL and try again. | Message par défaut pour tout autre cas, par exemple une URL sans schéma (`example.com/mcp`) |
| This MCP refused the API key. | Mammouth a testé la clé auprès de votre serveur, qui l'a rejetée |
| Could not save these credentials. | L'ID client ou le secret client fourni a été rejeté |
| No OAuth endpoint was found at this address. If this server takes an API key or an OAuth client you registered on it, use that instead. | Votre serveur demande une authentification mais ne publie aucune métadonnée OAuth : choisissez **Utiliser une clé API** ou **Utiliser votre propre client OAuth** |

Lorsque vous vous connectez avec OAuth, Mammouth ouvre une fenêtre vers votre serveur d'autorisation. Si les prérequis ci-dessus ne sont pas réunis, le processus n'aboutit pas et Mammouth affiche **Connection cancelled** lorsque vous fermez la fenêtre. Vérifiez les prérequis un par un.

---

## 💡 Exemples d'utilisation

- **« Trouve le dernier email d'Alice à propos du rapport Q3 »** — Le connecteur Microsoft 365 recherche dans votre boîte de réception
- **« Prépare une réponse au dernier email d'Alice, sans l'envoyer »** — Le connecteur Microsoft 365 crée le brouillon, après votre approbation
- **« Résume les tickets ouverts dans le dépôt frontend »** — Le connecteur GitHub récupère les données des tickets
- **« Que dit notre feuille de route produit à propos de la prochaine version ? »** — Le connecteur Notion recherche dans votre espace de travail
- **« Quel est le statut du ticket PROJ-1234 ? »** — Le connecteur Atlassian recherche le ticket Jira

---

## 📚 Tutoriels de connexion

Des tutoriels pas à pas pour connecter des services spécifiques en tant que [connecteur MCP personnalisé](#custom-mcp) :

- **[Google : Gmail, Drive, Docs, Sheets, Slides, Calendar, Tasks et Chat](./guides/google/)**
- **[GitLab](./guides/gitlab/)**
- **[Canva](./guides/canva/)**
- **[Meta Ads](./guides/meta-ads/)**

D'autres tutoriels arrivent bientôt.

---

## ⚠️ Bon à savoir

- Les connecteurs n'accèdent aux données que lorsque vous posez explicitement une question qui le nécessite.
- Vous pouvez déconnecter un connecteur à tout moment depuis les paramètres de votre compte.
- Pour les équipes : le **propriétaire principal** peut configurer et déployer des connecteurs pour tous les membres de l'équipe via la page **Permissions**. Voir [Équipes et entreprises](../teams/).
- Un connecteur d'équipe s'ajoute avec **Ajouter un connecteur d’équipe** sur la page **Permissions**. Si son serveur utilise une clé, cliquez sur **Ce MCP utilise une clé API** avant **Continuer** : un connecteur d'équipe ne reçoit sa clé qu'à sa création.

---

## ➡️ Et ensuite ?

👉 **[Premiers pas avec Mammouth](../introduction-to-mammouth/)**

👉 **[Choisir le bon modèle d'IA](../choosing-the-right-ai-model/)**
