---
icon: rocket
---

# Démarrage rapide

Pour envoyer des requêtes à Albert API, vous devez créer une clé d'API depuis l'interface [Playground](https://albert.playground.etalab.gouv.fr/) d'Albert API.

{% hint style="warning" %}
Albert API est réservé aux agents des administrations de l'État et des organismes sous sa tutelle. Vous cherchez un assistant conversationnel plutôt qu'une API ? Voir [Accès et éligibilité](acces-et-eligibilite.md).
{% endhint %}

{% hint style="info" %}
Une clé d'API est un identifiant de connexion (_Bearer token_) permettant de vous authentifier lors de vos appels API. Elle commence par `sk-eyJhbG...`.
{% endhint %}

{% stepper %}
{% step %}
### Se connecter au playground

Rendez-vous sur [https://albert.playground.etalab.gouv.fr](https://albert.playground.etalab.gouv.fr/) et connectez-vous avec ProConnect ([en savoir plus](https://www.proconnect.gouv.fr/)), avec votre **adresse professionnelle**. Votre compte est créé à la première connexion.

Si vous êtes redirigé vers une page indiquant que votre accès est refusé, consultez [Accès et éligibilité](acces-et-eligibilite.md#your-account-is-not-authorized-que-faire). Pour les autres problèmes de connexion, voir [Connexion et compte](../compte-and-usage/connexion-et-compte.md).
{% endstep %}

{% step %}
### Créer une clé d'API

Une fois connecté à l'interface Playground, rendez-vous sur la page [_API Keys_](https://albert.playground.etalab.gouv.fr/keys) et créez une clé en lui attribuant un nom. La clé expire au bout d'un an au maximum ; vous pouvez choisir une durée plus courte.

{% hint style="info" %}
Après création, la clé est affichée **une seule fois**. Copiez-la immédiatement et conservez-la dans un gestionnaire de secrets (ou variable d’environnement), car **vous ne pourrez pas l'afficher** ensuite.

Pour en savoir plus sur les clés d'API, consultez la documentation dédiée [ici](../compte-and-usage/api-keys.md).
{% endhint %}
{% endstep %}

{% step %}
### Appeler un modèle

Pour cette première requête, nous allons appeler le modèle `openweight-small`. Ouvrez un terminal et exécutez le code ci-dessous.

{% hint style="info" %}
Définissez d'abord la variable d'environnement `ALBERT_API_KEY` avec votre clé, par exemple `export ALBERT_API_KEY="sk-..."` dans votre terminal.
{% endhint %}

{% tabs %}
{% tab title="Bash" icon="square-terminal" %}
```bash
curl -X POST "https://albert.api.etalab.gouv.fr/v1/chat/completions" \
  -H "Authorization: Bearer $ALBERT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openweight-small",
    "messages": [
      {"role": "system", "content": "Tu réponds en français, de façon concise."},
      {"role": "user", "content": "Explique ce qu’est une API compatible OpenAI en deux phrases."}
    ]
  }'
```
{% endtab %}

{% tab title="Python" icon="python" %}
```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://albert.api.etalab.gouv.fr/v1",
    api_key=os.environ["ALBERT_API_KEY"],
)

r = client.chat.completions.create(
    model="openweight-small",
    messages=[
        {"role": "system", "content": "Tu réponds en français, de façon concise."},
        {"role": "user", "content": "Explique ce qu’est une API compatible OpenAI en deux phrases."},
    ],
)
print(r.choices[0].message.content)
```
{% endtab %}

{% tab title="JavaScript" icon="js" %}
```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://albert.api.etalab.gouv.fr/v1",
  apiKey: process.env.ALBERT_API_KEY,
});

const r = await client.chat.completions.create({
  model: "openweight-small",
  messages: [
    { role: "system", content: "Tu réponds en français, de façon concise." },
    { role: "user", content: "Explique ce qu’est une API compatible OpenAI en deux phrases." }
  ],
});

console.log(r.choices[0].message.content);
```
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
### Explorer les fonctionnalités et les modèles disponibles

* [Consulter les endpoints disponibles](../api-reference/liste-des-endpoint/README.md)
* [Consulter les modèles disponibles](../modeles/available-models.md)
* [Consulter nos guides thématiques](../guides/chat-completions.md)
* [Comprendre vos quotas et comment les augmenter](../compte-and-usage/quotas.md)

{% hint style="success" icon="sparkles" %}
Bloqué ? Posez votre question à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=Comment%20faire%20mon%20premier%20appel%20%C3%A0%20Albert%20API%20%3F).
{% endhint %}
{% endstep %}
{% endstepper %}
