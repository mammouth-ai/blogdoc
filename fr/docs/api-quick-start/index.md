# Documentation API

Une API LLM compatible OpenAI pour intégrer facilement l'IA dans vos applications.

::: info [➡️ Obtenez votre clé API et vos crédits](https://mammouth.ai/app/account/settings/api).
:::

## Démarrage rapide

- Achetez des crédits API à l'unité [depuis les paramètres de l'API](https://mammouth.ai/app/account/settings/api).

- Les abonnés Mammouth bénéficient de crédits mensuels inclus (Starter 3 $, Standard 9 $, Expert 30 $), avec une limite d’utilisation sur 3 h de 1 $, 3 $ et 10 $, respectivement. L’achat de crédits supplémentaires permet d’augmenter ces deux limites.

- L'API peut également être utilisée sans abonnement en [achetant des crédits directement](https://mammouth.ai/app/account/settings/api).

💡 Pour un usage intensif (Mammouth Code, Cline), préférez Starter + ~50 $ de crédits API plutôt que Expert.

[➡️ Obtenez votre clé API et vos crédits](https://mammouth.ai/app/account/settings/api).

## Gérer votre budget API

Les paramètres de l’API vous permettent de maîtriser vos dépenses et d’éviter les interruptions de service :

- Définissez une **limite mensuelle** pour contrôler votre budget.
- Configurez une **limite d’utilisation sur 3 heures** pour encadrer la consommation à court terme et limiter les mauvaises surprises.
- Activez la **recharge automatique** pour ajouter des crédits lorsque votre solde baisse et continuer à utiliser l’API sans interruption.

Les crédits API sont indépendants du quota de chat Mammouth. [Gérez vos crédits et vos limites dans les paramètres de l’API](https://mammouth.ai/app/account/settings/api).

### Avec l'API Mammouth directement

Génère une réponse de complétion de chat basée sur votre prompt.

<div class="tab-box">
    <!-- Onglets (Labels) -->
    <input type="radio" name="tabs" id="tab1" class="tab-input" checked>
    <label for="tab1">Python</label>
    <input type="radio" name="tabs" id="tab2" class="tab-input">
    <label for="tab2">JavaScript</label>
    <input type="radio" name="tabs" id="tab3" class="tab-input">
    <label for="tab3">cURL</label>

<!-- Contenu des onglets -->
<div class="tab-content">
  <div class="tab-panel" id="content1">

```python
import requests
url = "https://api.mammouth.ai/v1/chat/completions"
headers = {
    "Authorization": "Bearer VOTRE_CLE_API",
    "Content-Type": "application/json"
}
data = {
    "model": "gpt-4.1",
    "messages": [
        {
            "role": "user",
            "content": "Explique les bases de l'apprentissage automatique"
        }
    ]
}
response = requests.post(url, headers=headers, json=data)
print(response.json())
```

</div>
<div class="tab-panel" id="content2">

```javascript
const fetch = require("node-fetch");

async function callMammouth() {
  const url = "https://api.mammouth.ai/v1/chat/completions";
  const headers = {
    Authorization: "Bearer VOTRE_CLE_API",
    "Content-Type": "application/json",
  };

  const data = {
    model: "gpt-4.1",
    messages: [
      {
        role: "user",
        content: "Crée un exemple de fonction JavaScript",
      },
    ],
  };

  try {
    const response = await fetch(url, {
      method: "POST",
      headers: headers,
      body: JSON.stringify(data),
    });

    const result = await response.json();
    console.log(result.choices[0].message.content);
  } catch (error) {
    console.error("Erreur:", error);
  }
}

callMammouth();
```

</div>
  <div class="tab-panel" id="content3">

```bash
curl -X POST https://api.mammouth.ai/v1/chat/completions \
  -H "Authorization: Bearer VOTRE_CLE_API" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4.1",
    "messages": [
      {
        "role": "user",
        "content": "Salut, comment allez-vous ?"
      }
    ]
  }'
```

  </div>
  </div>
</div>

<style>
/* Définition de variables CSS */
:root {
    --active-tab-color: #673ab7; /* Une couleur violet/bleu pour la barre active */
    --inactive-tab-color: #6c757d; /* Gris pour le texte inactif */
    --active-text-color: #343a40; /* Couleur de texte foncée pour l'actif */
    --inactive-text-color: #a0a0a0; /* Gris plus clair pour le texte inactif */
    --border-color-light: #dee2e6; /* Couleur de bordure très légère */
    --background-white: #fff; /* Fond blanc */
    --shadow-color: rgba(0, 0, 0, 0.08); /* Ombre légère */
}

.dark {
    --active-tab-color: #b39ddb;
    --active-text-color: #e0e0e0;
    --inactive-text-color: #888;
    --border-color-light: #3a3a3a;
    --background-white: #1e1e1e;
    --shadow-color: rgba(0, 0, 0, 0.3);
}

/* Styles pour le conteneur global des onglets */
.tab-box {
    width: 100%; /* Ajustez la largeur si nécessaire */
    max-width: 700px; /* Limiter la largeur maximale */
    margin: 30px auto; /* Centre le bloc et ajoute de la marge */
    box-sizing: border-box;
    background-color: var(--background-white); /* Fond blanc */
    border: 1px solid var(--border-color-light); /* Bordure légère */
    border-radius: 8px; /* Arrondir les coins */
    box-shadow: 0 2px 5px var(--shadow-color); /* Ombre subtile */
    padding: 0; /* Pas de padding global */
    overflow: hidden; /* S'assure que le contenu arrondi est bien contenu */
    position: relative; /* Nécessaire pour positionner l'icône absolument à l'intérieur */
}

/* Cacher les boutons radio natifs */
.tab-box .tab-input {
    display: none;
}

/* Styliser les labels pour qu'ils ressemblent à des onglets */
.tab-box label {
    padding: 12px 20px; /* Espacement interne */
    cursor: pointer;
    display: inline-block; /* Permet aux labels de s'aligner côte à côte */
    color: var(--inactive-text-color); /* Couleur de texte par défaut (inactif) */
    font-weight: 500; /* Poids de police standard */
    position: relative; /* Nécessaire pour la barre de soulignement */
    z-index: 1; /* Assure que les labels sont au-dessus de la ligne de séparation */
    transition: color 0.3s ease, border-bottom-color 0.3s ease; /* Transition douce pour couleur et bordure */
    /* Pas de bordure visible par défaut, la ligne de séparation est sur le contenu */
    border-bottom: 2px solid transparent; /* Bordure transparente par défaut */
}

/* Styliser le label de l'onglet actif */
.tab-box .tab-input:checked + label {
    color: var(--active-text-color); /* Couleur de texte plus foncée pour l'actif */
    font-weight: 600; /* Rendre le texte actif plus épais */
    border-bottom-color: var(--active-tab-color); /* Ajouter la barre de soulignement colorée */
}

/* Ajouter un effet au survol des labels (peut-être juste changer la couleur du texte légèrement) */
.tab-box label:hover:not(.tab-input:checked + label) {
    color: var(--active-text-color); /* Rendre le texte un peu plus foncé au survol si inactif */
}


/* Conteneur pour le contenu des onglets */
.tab-box .tab-content {
    border-top: 1px solid var(--border-color-light); /* Ligne de séparation fine sous les onglets */
    background-color: var(--background-white);
    box-sizing: border-box;
    /* Les bordures inférieures et latérales sont celles de .tab-box */
    border-radius: 0 0 8px 8px; /* Arrondir les coins inférieurs */
    padding: 20px; /* Padding interne du contenu */
}

/* Styliser et cacher tous les panneaux de contenu par défaut */
.tab-box .tab-content .tab-panel {
    display: none; /* Cache tous les panneaux par défaut */
    /* Padding déjà sur .tab-content */
}

/* Afficher le panneau de contenu correspondant au bouton radio coché */
/* Utilise le sélecteur de frères généraux (~) */
#tab1:checked ~ .tab-content #content1,
#tab2:checked ~ .tab-content #content2,
#tab3:checked ~ .tab-content #content3 { /* Ajoutez les IDs des autres onglets ici */
    display: block; /* Affiche le panneau actif */
}

/* Styles pour le conteneur de l'icône */
.tab-icon-container {
    position: absolute; /* Position absolue par rapport à .tab-box */
    top: 0; /* Aligner en haut */
    right: 0; /* Aligner à droite */
    padding: 12px 20px; /* Ajouter du padding pour l'espace autour de l'icône */
    height: 100%; /* Prendre toute la hauteur de l'en-tête d'onglet */
    display: flex; /* Utiliser flexbox pour centrer l'icône verticalement si besoin */
    align-items: center; /* Centrer verticalement */
    z-index: 3; /* Assure que l'icône est au-dessus des onglets */
    color: var(--inactive-tab-color); /* Couleur de l'icône (peut être ajustée) */
}

/* Styliser l'icône SVG à l'intérieur */
.tab-icon-container .copy-icon {
    display: block; /* Assure que le SVG est un bloc pour un meilleur alignement */
    /* La couleur est héritée du parent .tab-icon-container */
}

/* Quelques styles de base pour le contenu */
.tab-box .tab-content .tab-panel h2 {
    margin-top: 0;
    color: var(--active-text-color);
    font-size: 1.4em;
    margin-bottom: 15px;
    border-bottom: 1px solid var(--border-color-light);
    padding-bottom: 10px;
}
.tab-box .tab-content .tab-panel p {
    margin-bottom: 10px;
    line-height: 1.6;
    color: var(--text-color-dark); /* Assurez-vous que --text-color-dark est définie ou utilisez une couleur */
}

</style>

[➡️ Obtenez votre clé API et vos crédits](https://mammouth.ai/app/account/settings/api).

### Avec la bibliothèque OpenAI

```python
import openai

# Configurer le client pour utiliser Mammouth.ai
openai.api_base = "https://api.mammouth.ai/v1"
openai.api_key = "VOTRE_CLE_API"

response = openai.ChatCompletion.create(
    model="gpt-4.1",
    messages=[
        {"role": "user", "content": "Quels sont les avantages des énergies renouvelables ?"}
    ]
)

print(response.choices[0].message.content)
```

## Format de réponse

### Réponse réussie

<div class="tab-box">
    <!-- Onglets (Labels) -->
    <input type="radio" name="response-tabs" id="response-tab1" class="tab-input" checked>
    <label for="response-tab1">Texte</label>
    <input type="radio" name="response-tabs" id="response-tab2" class="tab-input">
    <label for="response-tab2">Image</label>

<!-- Contenu des onglets -->
<div class="tab-content">
  <div class="tab-panel" id="response-content1">

```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gpt-4.1",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Bonjour ! Je vais très bien, merci de demander. Comment puis-je vous aider aujourd'hui ?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 12,
    "completion_tokens": 19,
    "total_tokens": 31
  }
}
```

### Réponse en streaming

Quand `stream: true` est défini, les réponses sont retournées sous forme de Server-Sent Events :

```
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"gpt-4.1","choices":[{"index":0,"delta":{"content":"Hello"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"gpt-4.1","choices":[{"index":0,"delta":{"content":"!"},"finish_reason":null}]}

data: [DONE]
```

</div>
  <div class="tab-panel" id="response-content2">

```json
{
  "id": "gen-1767710235-3VtWd1SuI9ilIspBmeWG",
  "created": 1767710235,
  "model": "google/gemini-2.5-flash-image",
  "object": "chat.completion",
  "choices": [
    {
      "finish_reason": "stop",
      "index": 0,
      "message": {
        "content": "Voici un magnifique couché de soleil pour vous!",
        "role": "assistant",
        "images": [
          {
            "image_url": {
              "url": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAABAAAAAQACAI..."
            }
          }
        ]
      }
    }
  ]
}
```

  </div>
  </div>
</div>

<style>
/* Styles pour les onglets de réponse */
#response-tab1:checked ~ .tab-content #response-content1,
#response-tab2:checked ~ .tab-content #response-content2 {
    display: block;
}
</style>

## Modèles et tarifs

### Mammouth Recommended

`mammouth-recommended` est un raccourci vers le modèle que Mammouth considère actuellement comme offrant le meilleur rapport qualité-prix.

Pointez vos requêtes vers lui et vous obtiendrez toujours notre choix du moment, sans avoir à suivre vous-même les nouvelles sorties.

- **Choix actuel :** `gpt-6-luna`, avec `glm-5.3-flash` en repli (fallback). Ce choix évoluera au fil du temps, à mesure que de nouveaux modèles sortent.
- **Comment l'utiliser :** appelez-le exactement comme n'importe quel autre modèle. Indiquez `mammouth-recommended` comme modèle, ou utilisez les raccourcis `mammouth` ou `recommended`.
- **Tarification :** vous payez le même prix que le modèle sous-jacent, sans majoration ; consultez donc sa ligne dans le tableau ci-dessous.

### Tous les modèles

Ce tableau présente les modèles les plus récents de chaque famille et gamme. Les prix sont indiqués en dollars américains par million de tokens. La liste complète et à jour est disponible dans le [Model Explorer](https://model-explorer.mammouth.ai).

| Modèle | Entrée ($/M tokens) | Sortie ($/M tokens) |
| ---------------------------------- | --------------------------------------------------------------------------------------- | -------------------- |
| `claude-fable-5.2`                 | 8.00                                                                                    | 40.00                |
| `claude-haiku-5-5`                 | 0.10                                                                                    | 0.50                 |
| `claude-opus-5-5`                  | 4.00                                                                                    | 20.00                |
| `claude-sonnet-5-5`                | 2.00                                                                                    | 10.00                |
| `deepseek-v4.1-flash`              | 0.22                                                                                    | 0.66                 |
| `deepseek-v4-pro`                  | 1.32                                                                                    | 3.96                 |
| `gemini-4-argon`                   | 4.00                                                                                    | 20.00                |
| `gemini-4-carbon`                  | 4.00                                                                                    | 20.00                |
| `gemini-4-hydrogen`                | 1.50                                                                                    | 7.50                 |
| `gemini-4-neon`                    | 3.00                                                                                    | 15.00                |
| `gemini-nano-banana-2.1`           | 1.50                                                                                    | 7.50                 |
| `glm-5.3`                          | 1.40                                                                                    | 4.40                 |
| `glm-5.3-flash`                    | 0.15                                                                                    | 0.50                 |
| `gpt-6.2-astra`                    | 8.00                                                                                    | 40.00                |
| `gpt-6.2-sol`                      | 2.00                                                                                    | 10.00                |
| `gpt-6-luna`                       | 0.10                                                                                    | 0.50                 |
| `gpt-image-2`                      | 1.50                                                                                    | 7.50                 |
| `grok-4.7`                         | 2.00                                                                                    | 6.00                 |
| `kimi-k3`                          | 3.00                                                                                    | 15.00                |
| `kimi-k3.1-pro`                    | 2.00                                                                                    | 10.00                |
| `kimi-k3-fast`                     | 4.50                                                                                    | 22.50                |
| `mistral-large-4`                  | 1.36                                                                                    | 4.18                 |
| `mistral-medium-3-5`               | 1.50                                                                                    | 7.50                 |
| `mistral-small-2603`               | 0.15                                                                                    | 0.60                 |
| `muse-spark-open`                  | 1.25                                                                                    | 4.25                 |
| `qwen3.8-27b`                      | 0.20                                                                                    | 2.50                 |
| `qwen3.8-2.4t-a95b`                | 2.00                                                                                    | 6.00                 |

::: info À propos des tarifs
Les prix indiqués ici sont des plafonds.

Ce que vous payez réellement est parfois inférieur, car le prix dépend de la disponibilité des fournisseurs.

Vous ne serez jamais facturé au-delà du prix affiché.
:::

## Embeddings

Générez des embeddings vectoriels pour du texte à utiliser dans la recherche sémantique, le clustering et d'autres tâches NLP.

### Modèles d'embedding et tarifs

| Modèle                   | Entrée ($/M tokens) |
| ------------------------ | ------------------- |
| `text-embedding-3-large` | 0.13                |
| `text-embedding-3-small` | 0.02                |

### Exemple d'embedding

```python
import requests

url = "https://api.mammouth.ai/v1/embeddings"
headers = {
    "Authorization": "Bearer VOTRE_CLE_API",
    "Content-Type": "application/json"
}
data = {
    "model": "text-embedding-3-large",
    "input": "Bonjour le monde !"
}
response = requests.post(url, headers=headers, json=data)
print(response.json())
```

### Réponse d'embedding

```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "index": 0,
      "embedding": [0.0023, -0.0091, 0.0152, ...]
    }
  ],
  "model": "text-embedding-3-large",
  "usage": {
    "prompt_tokens": 4,
    "total_tokens": 4
  }
}
```

📜 [L'utilisation et les coûts sont loggés dans vos paramètres](https://mammouth.ai/app/account/settings/api).

💡 Nous avons ajouté des alias alignés avec l'app Mammouth pour faciliter la sélection de modèles : si vous écrivez `claude`, cela utilisera `claude-sonnet-5-5` automatiquement.

## Codes d'erreur

| Code  | Description                                                |
| ----- | ---------------------------------------------------------- |
| `400` | Requête incorrecte - Paramètres manquants ou incorrects    |
| `401` | Non autorisé - Clé API invalide                            |
| `429` | Trop de requêtes - Limite de débit dépassée                |
| `500` | Erreur serveur interne - Problème côté serveur             |
| `503` | Service indisponible - Serveur temporairement indisponible |

## Suivre les dépenses

Si vous souhaitez savoir combien de crédits ont été dépensés pour une clé, utilisez :

```bash
curl -X GET "https://api.mammouth.ai/key/info" -H "Authorization: Bearer $MAMMOUTH_API_KEY"
```

## Paramètres

#### Paramètres requis

| Paramètre  | Type   | Description                             |
| ---------- | ------ | --------------------------------------- |
| `messages` | array  | Liste des messages dans la conversation |
| `model`    | string | Identificateur du modèle à utiliser     |

#### Paramètres optionnels

| Paramètre     | Type    | Défaut | Description                        |
| ------------- | ------- | ------ | ---------------------------------- |
| `temperature` | number  | 0.7    | Contrôle la créativité (0.0 à 2.0) |
| `max_tokens`  | integer | 2048   | Nombre maximum de tokens à générer |
| `top_p`       | number  | 1.0    | Contrôle la diversité des réponses |
| `stream`      | boolean | false  | Streaming de réponse en temps réel |

Notre API prend également en charge les paramètres et fonctionnalités propres aux fournisseurs, comme l'effort de raisonnement, les appels d'outils et de fonctions, ainsi que le mode thinking. Leur disponibilité dépend du fournisseur et du modèle.

## Conseils d'optimisation

### Structure des messages

```json
{
  "messages": [
    {
      "role": "system",
      "content": "Vous êtes un assistant IA spécialisé en programmation."
    },
    {
      "role": "user",
      "content": "Comment optimiser une boucle for en Python ?"
    }
  ]
}
```

### Types de rôles

- **`system`** : Définit le comportement et le contexte de l'assistant
- **`user`** : Représente les messages de l'utilisateur
- **`assistant`** : Représente les réponses précédentes de l'IA

## Migration depuis OpenAI

Si vous utilisez déjà l'API OpenAI, migrer vers Mammouth.ai est simple :

1. Changez l'URL de base de `https://api.openai.com/v1` à `https://api.mammouth.ai/v1`
2. Mettez à jour votre clé API
3. Gardez tous les autres paramètres identiques

### Bibliothèque Python OpenAI

```python
import openai

# Avant
openai.api_base = "https://api.openai.com/v1"
openai.api_key = "sk-openai-key"

# Après
openai.api_base = "https://api.mammouth.ai/v1"
openai.api_key = "votre-cle-mammouth"
```

## n8n, VS Code, Cline, OpenClaw, Make, CLI, etc.

Vous pouvez utiliser l'API Mammouth avec des outils tels que n8n, VS Code, Cline, Make et bien d'autres.

Assurez-vous d'utiliser l'URL correcte. En cas de doute, essayez chacune d'entre elles.

- Pour l'URL de base, https://api.mammouth.ai/v1 ou https://api.mammouth.ai/
- Pour les requêtes https, https://api.mammouth.ai/v1/chat/completions sera nécessaire.

### Tutoriels sur l'utilisation de l'API Mammouth dans vos outils préférés

**Pour les automatisations :**

- [**n8n**](./n8n/)
- [**Make**](https://public.mammouth.ai/how-to-use-mammouth-api-with-make)
- [**OpenClaw**](../openclaw/)

**Pour les IDE :**

- [**Cline (dans VS Code ou JetBrains ou Cursor)**](../cline/)
- [**Hermes**](../hermes-agent/)
- [**Extension VS Code**](../mammouth-code/vscode-extension/)
- [**XCode**](https://public.mammouth.ai/xcode)
- [**Zed**](https://public.mammouth.ai/zed)

**Pour CLI (équivalent de Claude Code) :**

- [**Mammouth Code !**](../mammouth-code/)

Ou via [Opencode](https://public.mammouth.ai/opencode)

**Autres**

- [**GitKraken**](https://public.mammouth.ai/gitkraken)

##

::: info [➡️ Obtenez votre clé API et vos crédits](https://mammouth.ai/app/account/settings/api)
:::
