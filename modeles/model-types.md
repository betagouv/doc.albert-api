---
icon: list
---

# Types de modèles

L’énumération **`ModelType`** décrit le rôle d’un modèle exposé par `GET /v1/models`. Le tableau ci-dessous relie chaque valeur aux **endpoints principaux** qui l’utilisent.

| `ModelType`                    | Endpoint(s) typique(s)                      | Rôle                                                               |
| ------------------------------ | ------------------------------------------- | ------------------------------------------------------------------ |
| `text-generation`              | `POST /v1/chat/completions`                 | Génération de texte conversationnel, outils inclus.                |
| `text-embeddings-inference`    | `POST /v1/embeddings`                       | Vecteurs de texte pour recherche, clustering, features.            |
| `text-classification`          | `POST /v1/rerank`                           | Scoring de paires (requête, document) pour réordonnancement.       |
| `automatic-speech-recognition` | `POST /v1/audio/transcriptions`             | Transcription (et éventuelle traduction contrôlée via `language`). |
| `image-text-to-text`           | `POST /v1/chat/completions`                 | Type déprécié depuis la version 0.9.0, remplacé par `text-generation`. |
| `image-to-text`                | `POST /v1/ocr`                              | OCR de documents ou d'images (`mistral-ocr-4-1-1`).                |

{% hint style="info" %}
Les modèles qui analysent des images (par exemple `gemma-4-31b-it`, `ministral-3-8b-instruct-2512` ou `lightonocr-3-4b`) sont de type `text-generation` et s'utilisent avec `POST /v1/chat/completions`. Les entrées acceptées sont indiquées sur la fiche de chaque modèle, page [Modèles disponibles](available-models.md).
{% endhint %}

## Champs utiles sur `Model`

* **`max_context_length`** — borne haute **tokens** pour la fenêtre contextuelle ; requis pour dimensionner prompts + complétions ou embeddings massifs.
* **`aliases`** — raccourcis acceptés à la place de `id` dans les requêtes.
* **`costs`** — objet **`ModelCosts`** :
  * **`prompt_tokens`** — coût monétaire **par million de tokens** consommés en entrée ;
  * **`completion_tokens`** — coût **par million de tokens** générés en sortie.

Les unités monétaires et la décrémentation du **budget** utilisateur dépendent de la politique commerciale / interministérielle appliquée à votre compte.

Pour l’exploration dynamique : [Modèles disponibles](available-models.md).
