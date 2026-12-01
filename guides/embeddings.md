---
icon: "draw-polygon"
---
# Embeddings

Les **embeddings** sont des vecteurs numériques qui représentent le sens d'un contenu. Ils servent notamment à faire de la recherche sémantique, du clustering, de la déduplication, du RAG ou de la classification. Pour en savoir plus sur le RAG, voir la documentation dédiée [ici](rag.md).

Albert API expose l'endpoint **`POST /v1/embeddings`**, compatible avec le format OpenAI, qui permet de transformer du texte en vecteurs.

{% hint style="info" %}
**Quel modèle choisir ?**

`bge-m3` (`openweight-embeddings`) est le seul modèle d'embeddings disponible sur Albert API. Utilisez-le pour vectoriser du texte.

Pour des contenus visuels, transformez d'abord les images en texte avec un LLM multimodal, puis vectorisez ce texte avec `openweight-embeddings` (voir [Vectorisation d'images](#vectorisation-d-images)).

En savoir plus sur [la page des modèles disponibles](../modeles/available-models.md).
{% endhint %}


{% hint style="warning" %}
⚠️ Il faut toujours vectoriser avec **le même modèle** ce que vous souhaitez comparer. Les vecteurs produits par des modèles différents ne vivent pas dans le même espace et ne sont pas comparables.
{% endhint %}

## Vectorisation de texte

L'endpoint **`POST /v1/embeddings`** calcule un vecteur pour une chaîne unique ou pour une liste de chaînes. La réponse suit le format OpenAI classique : vous recevez un objet par entrée dans `data[]`, avec son `embedding` et son `index`, ainsi qu'un objet `usage` pour le suivi de consommation.

Pour le détail complet des clés et schémas, voir la [page de l'endpoint Embeddings](https://doc.incubateur.net/alliance/albert-api/api-reference/liste-des-endpoint/embeddings).

### Modèles recommandés

Les modèles qui supportent la vectorisation de texte sont ceux de type **`text-embeddings-inference`**. Vous pouvez les lister avec `GET /v1/models` (en savoir plus [ici](models.md)).

**Exemple de requête :**

{% tabs %}
{% tab title="curl" %}
```bash
curl -sS "https://albert.api.etalab.gouv.fr/v1/embeddings" \
  -H "Authorization: Bearer $ALBERT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openweight-embeddings",
    "input": [
      "Le chat est un animal domestique.",
      "La France a pour capitale Paris."
    ]
  }'
```
{% endtab %}

{% tab title="Python" %}
```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://albert.api.etalab.gouv.fr/v1",
    api_key=os.environ["ALBERT_API_KEY"],
)

response = client.embeddings.create(
    model="openweight-embeddings",
    input=[
        "Le chat est un animal domestique.",
        "La France a pour capitale Paris.",
    ],
    encoding_format="float",
)

for item in response.data:
    print("index=", item.index, "dim=", len(item.embedding))
```
{% endtab %}

{% tab title="JavaScript" %}
```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://albert.api.etalab.gouv.fr/v1",
  apiKey: process.env.ALBERT_API_KEY,
});

const response = await client.embeddings.create({
  model: "openweight-embeddings",
  input: [
    "Le chat est un animal domestique.",
    "La France a pour capitale Paris.",
  ],
  encoding_format: "float",
});

for (const item of response.data) {
  console.log("index=", item.index, "dim=", item.embedding.length);
}
```
{% endtab %}
{% endtabs %}

## Vectorisation d'images

Aucun modèle d'embeddings multimodal n'est disponible sur Albert API. Pour rapprocher des textes et des images, transformez d'abord l'image en texte avec un LLM multimodal, puis vectorisez ce texte avec `openweight-embeddings`.

La chaîne de traitement est la suivante :

1. un LLM multimodal décrit l'image ou en extrait les informations utiles (ex. `openweight-medium`) ;
2. le texte produit est ensuite vectorisé avec `openweight-embeddings`.

{% hint style="info" %}
Pour en savoir plus sur les LLM multimodaux disponibles, voir [la documentation des modèles disponibles](../modeles/available-models.md).
{% endhint %}

{% hint style="warning" %}
Si vous indexiez précédemment des images avec un modèle d'embeddings multimodal (retiré le 1er décembre 2026), les vecteurs (4096 dimensions) ne sont pas compatibles avec `bge-m3` (1024 dimensions) : une réindexation est nécessaire.
{% endhint %}

**Exemple de requête :**

{% tabs %}
{% tab title="curl" %}
```bash
IMAGE_BASE64=$(curl -sS "https://raw.githubusercontent.com/AtharvaTaras/Cat-Images-Dataset/refs/heads/master/cute%20cat/Image_102.jpg" | base64 | tr -d '\n')

curl -sS "https://albert.api.etalab.gouv.fr/v1/chat/completions" \
  -H "Authorization: Bearer $ALBERT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openweight-medium",
    "messages": [
      {
        "role": "user",
        "content": [
          {"type": "text", "text": "Décris l'\''image en quelques phrases."},
          {
            "type": "image_url",
            "image_url": {"url": "data:image/jpeg;base64,'"${IMAGE_BASE64}"'"}
          }
        ]
      }
    ]
  }'
```
{% endtab %}

{% tab title="Python" %}
```python
import base64
import os

import requests

image_url = "https://raw.githubusercontent.com/AtharvaTaras/Cat-Images-Dataset/refs/heads/master/cute%20cat/Image_102.jpg"
image_base64 = base64.b64encode(requests.get(image_url).content).decode("utf-8")

response = requests.post(
    url="https://albert.api.etalab.gouv.fr/v1/chat/completions",
    headers={"Authorization": f"Bearer {os.environ['ALBERT_API_KEY']}"},
    json={
        "model": "openweight-medium",
        "messages": [
            {"role": "system", "content": "Décris l'image en quelques phrases."},
            {
                "role": "user",
                "content": [
                    {
                        "type": "image_url",
                        "image_url": {"url": f"data:image/jpeg;base64,{image_base64}"},
                    }
                ],
            },
        ],
    },
)
response.raise_for_status()
data = response.json()

print(data["choices"][0]["message"]["content"])
```
{% endtab %}

{% tab title="JavaScript" %}
```javascript
const imageUrl = "https://raw.githubusercontent.com/AtharvaTaras/Cat-Images-Dataset/refs/heads/master/cute%20cat/Image_102.jpg";
const imageBuffer = await (await fetch(imageUrl)).arrayBuffer();
const imageBase64 = Buffer.from(imageBuffer).toString("base64");

const response = await fetch("https://albert.api.etalab.gouv.fr/v1/chat/completions", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.ALBERT_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "openweight-medium",
    messages: [
      { role: "system", content: "Décris l'image en quelques phrases." },
      {
        role: "user",
        content: [
          { type: "image_url", image_url: { url: `data:image/jpeg;base64,${imageBase64}` } },
        ],
      },
    ],
  }),
});

if (!response.ok) throw new Error(await response.text());
const data = await response.json();

console.log(data.choices[0].message.content);
```
{% endtab %}
{% endtabs %}

Vous pouvez ensuite envoyer la description produite vers `openweight-embeddings` comme pour n'importe quel texte.

Cette approche convient lorsque la pertinence dépend du contenu sémantique explicitable de l'image. En contrepartie, la qualité finale dépend aussi de la description produite par le LLM : validez-la en mesurant la similarité cosinus sur des extraits représentatifs de votre corpus.