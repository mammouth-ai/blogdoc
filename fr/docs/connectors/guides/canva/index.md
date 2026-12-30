# Connecter Canva à Mammouth

Il vous faut un compte Canva et un abonnement Mammouth actif.

## A. Créer les identifiants chez Canva

1. Dans le [portail développeur de Canva](https://www.canva.dev/docs/apps/quickstart/), ouvrez **Your apps** puis cliquez sur **Create an app**.
2. Donnez à votre application un nom de 18 caractères maximum, par exemple `Mammouth`.
3. Sous **Who can use your app?**, choisissez **Anyone on Canva** pour un usage classique. L'option **Restricted to your Canva team** concerne les équipes Enterprise. Ce choix est définitif. Cliquez ensuite sur **Create app**.
4. Allez dans **Outside Canva** et cliquez sur **Start integrating**.
5. Dans **Configuration → Integration methods**, activez **Canva MCP**.
6. Sous **Credentials**, copiez le **Client ID**, puis cliquez sur **Generate secret** et copiez le **Client secret**. ⚠️ Le secret ne s'affiche qu'une seule fois.
7. Dans **Outside Canva → Redirect URLs**, ajoutez exactement cette URL :
   ```
   https://mammouth.ai/api/mcp/oauth/callback
   ```

## B. Ajouter le connecteur dans Mammouth

8. Ouvrez les [paramètres des connecteurs](https://mammouth.ai/app/account/settings/connectors) et cliquez sur **Add a connector**.
9. Saisissez un nom, par exemple `Canva` (s'il est refusé, essayez `Mon Canva`), et cette **MCP URL** :
   ```
   https://api.canva.com/connect/v1/mcp
   ```
10. Cliquez sur **Continue**, puis collez le **Client ID** et le **Client secret** dans le formulaire OAuth.
    - Si une fenêtre de connexion s'ouvre et échoue, fermez-la. Dans les détails du connecteur, cliquez sur la flèche à côté de **Reconnect**, puis sur **Use your own OAuth client**.
11. Cliquez sur **Continue** et autorisez l'accès dans la fenêtre Canva.
12. Dans **Tool permissions**, choisissez **Always allow**, **Ask** ou **Block** pour chaque outil (**Ask** est conseillé pour les modifications), puis cliquez sur **Add MCP**.

## C. Tester

13. Dans un chat, demandez : « Montre-moi mon dernier design Canva modifié ».

Gardez votre **Client secret** privé et ne le collez jamais dans un chat. En cas d'erreur, envoyez-moi le message affiché, sans le secret.

---

👉 **[Retour à Connecteurs (MCP)](../../)**
