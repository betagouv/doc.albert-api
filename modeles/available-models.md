---
icon: album-collection
---

# Modèles disponibles

Albert API offre l’accès à une large gamme de modèles fondation open source d’IA générative. Nous mettons à jour régulièrement les modèles disponibles pour vous permettre d’utiliser les modèles qui font l’état de l’art.

{% hint style="info" %}
Chaque modèle est associé à un type de modèle. Pour en savoir plus sur les types de modèles, voir [Types de modèles](model-types.md).
{% endhint %}

## Choisir un modèle

Les **alias** `openweight-…` désignent le modèle recommandé pour chaque usage. Lors d'une mise à jour du catalogue, un alias peut pointer vers un nouveau modèle : utilisez l'alias pour suivre automatiquement les mises à jour, ou l'identifiant exact pour garder un comportement stable.

| Besoin | Modèle conseillé | Alias |
| --- | --- | --- |
| Tâches complexes, rédaction, agents et **appels d'outils** (_function calling_) | `gpt-oss-120b` | `openweight-large` |
| Tâches de complexité modérée, **analyse d'images** | `gemma-4-31b-it` | `openweight-medium` |
| Tâches simples et rapides : classification, correction, extraction | `ministral-3-8b-instruct-2512` | `openweight-small` |
| Génération de **code** (accès progressivement restreint, voir [Restrictions d'accès](#restrictions-dacces)) | `deepseek-v4-flash` | `openweight-code` |
| **OCR** de documents scannés | `lightonocr-3-4b` | `openweight-ocr` |
| **Embeddings** (recherche sémantique, RAG) | `bge-m3` | `openweight-embeddings` |
| **Reranking** | `bge-reranker-v2-m3` | `openweight-rerank` |
| **Transcription** audio | `whisper-large-v3` | `openweight-audio` |

{% hint style="info" %}
Pour des agents qui enchaînent des appels d'outils, `gpt-oss-120b` est le modèle le plus fiable (voir [Function calling & outils](../guides/function-calling.md)). Pour les outils de code, voir [Coder avec Albert API](../guides/code.md).
{% endhint %}

Albert API ne propose pas de génération d'images, de synthèse vocale (_text-to-speech_) ni de recherche web.

Les recommandations d'usage ci-dessous proviennent de l'expérience des utilisateurs et ne sont pas garanties. Nous vous recommandons de tester différents modèles et leurs paramètres pour trouver ceux qui s'adapteront le mieux à vos besoins.

Vos retours nous sont précieux pour améliorer les modèles et les recommandations d'usage. N'hésitez pas à nous les partager sur notre canal Tchap ou par mail (voir la page [Contact](https://ia.numerique.gouv.fr/outils-ia/albert-api/albert-api-contact/)).

<details>

<summary>bge-m3</summary>

Model d'embeddings de référence pour la vectorisation de texte.

<a href="https://huggingface.co/BAAI/bge-m3" class="button secondary">Model card</a>

|                                     |                                        |
| ----------------------------------- | -------------------------------------- |
| **Nombre de paramètres**            | 568M                                   |
| **Type**                            | `text-embeddings-inference`            |
| **Aliases**                         | `BAAI/bge-m3`, `openweight-embeddings` |
| **Licence**                         | MIT                                    |
| **Fenêtre de contexte**             | 8192                                   |
| **Dimension maximale des vecteurs** | 1024                                   |
| **Maximum de texte par batch**      | 64                                     |

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

| Tier               | RPM  | RPD     | TPM      | TPD      |
| ------------------ | ---- | ------- | -------- | -------- |
| Expérimentation    | 500  | 50 000  | illimité | illimité |
| Production limitée | 2000 | 200 000 | illimité | illimité |
| Production         | 4000 | 400 000 | illimité | illimité |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Text vectorisation</strong></td><td>/v1/embeddings</td><td><a href="../guides/embeddings.md">embeddings.md</a></td><td><a href="../.gitbook/assets/icons/arrow-up-1-9.svg">arrow-up-1-9.svg</a></td></tr></tbody></table>

</details>

<details>

<summary>bge-reranker-v2-m3</summary>

Modèle de reranking multilingue basé sur `bge-m3`. Il est le modèle de référence pour le reranking sur Albert API.

<a href="https://huggingface.co/BAAI/bge-reranker-v2-m3" class="button secondary">Model card</a>

|                                |                                                |
| ------------------------------ | ---------------------------------------------- |
| **Nombre de paramètres**       | 568M                                           |
| **Type**                       | `text-classification`                          |
| **Licence**                    | MIT                                            |
| **Aliases**                    | `BAAI/bge-reranker-v2-m3`, `openweight-rerank` |
| **Fenêtre de contexte**        | 8192                                           |
| **Maximum de texte par batch** | 64                                             |

{% hint style="success" icon="lightbulb" %}
La limite architecturale est de 8192 tokens, toutefois le modèle a été finetuné pour être utilisé avec des textes de longueur maximale de 1024 tokens. Nous recommandons de ne pas dépasser cette longueur lors de la construction des chunks pour le reranking.
{% endhint %}

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

| Tier               | RPM  | RPD     | TPM      | TPD      |
| ------------------ | ---- | ------- | -------- | -------- |
| Expérimentation    | 500  | 50 000  | illimité | illimité |
| Production limitée | 2000 | 200 000 | illimité | illimité |
| Production         | 4000 | 400 000 | illimité | illimité |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Reranking</strong></td><td>/v1/reranking</td><td><a href="../guides/reranking.md">reranking.md</a></td><td><a href="../.gitbook/assets/icons/ranking-star.svg">ranking-star.svg</a></td></tr></tbody></table>

</details>

<details>

<summary>deepseek-v4-flash</summary>

MoE spécialisé pour les tâches de code.

{% hint style="warning" %}
Stable. Accès progressivement restreint aux administrations partenaires. Alias `openweight-code` provisoire.

L'expérimentation s'est terminée le 1er décembre 2026. Le modèle est désormais derrière l'alias `openweight-code` **provisoirement**. L'accès sera progressivement restreint aux administrations partenaires ; l'alias `openweight-code` sera alors retiré (les utilisateurs seront prévenus au préalable). Un modèle de code plus léger, ouvert à tous, suivra.

Ce modèle extra-européen peut présenter certaines formes de censure des réponses. Nous recommandons de l'utiliser uniquement pour les cas d'usage de génération de code et non comme un modèle conversationnel généraliste.
{% endhint %}

<a href="https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731" class="button secondary">Model card</a> <a href="https://albert.playground.etalab.gouv.fr" class="button primary">Essayer dans Playground</a>

|                                 |                                                                                    |
| ------------------------------- | ---------------------------------------------------------------------------------- |
| **Nombre de paramètres**        | 284B                                                                               |
| **Nombre de paramètres actifs** | 13B                                                                                |
| **Licence**                     | MIT                                                                                |
| **Type**                        | `text-generation`                                                                  |
| **Aliases**                     | `deepseek-ai/DeepSeek-V4-Flash-0731`, `deepseek-v4-flash-0731`, `openweight-code` |
| **Fenêtre de contexte**         | 131072                                                                             |
| **Température recommandée**     | 1.0                                                                                |

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

| Tier               | RPM | RPD      | TPM     | TPD      |
| ------------------ | --- | -------- | ------- | -------- |
| Expérimentation    | 50  | illimité | 246 000 | illimité |
| Production limitée | 50  | illimité | 256 000 | illimité |
| Production         | 200 | 1 000 000 | illimité | illimité |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Code</strong></td><td>/v1/chat/completions</td><td><a href="../guides/code.md">code.md</a></td><td><a href="../.gitbook/assets/icons/terminal.svg">terminal.svg</a></td></tr><tr><td><strong>Reasoning</strong></td><td>/v1/chat/completions</td><td><a href="../guides/reasoning.md">reasoning.md</a></td><td><a href="../.gitbook/assets/icons/brain.svg">brain.svg</a></td></tr><tr><td><strong>Function calling</strong></td><td>/v1/chat/completions</td><td><a href="../guides/function-calling.md">function-calling.md</a></td><td><a href="../.gitbook/assets/icons/screwdriver-wrench.svg">screwdriver-wrench.svg</a></td></tr></tbody></table>

{% hint style="info" icon="screwdriver-wrench" %}
**Comportement du function calling**

Le paramètre `tool_choice` doit être explicitement défini à `auto` dans la requête pour que les appels d'outils fonctionnent avec ce modèle. Sans cela, le modèle n'émet pas de `tool_calls`, même si des `tools` sont fournis.\
\
Sans le streaming, modèle renvoie un tool call avec un content non vide. En streaming, les arguments sont fragmentés sur plusieurs chunks SSE, et le finish\_reason: "tool\_calls" arrive dans un chunk distinct qui ne contient plus de tool\_calls.
{% endhint %}

</details>

<details>

<summary>gemma-4-31b-it</summary>

Modèle de chat pour des tâches d'une complexité modérée et d'analyse d'images.

<a href="https://huggingface.co/google/gemma-4-31B-it" class="button secondary">Model card</a> <a href="https://albert.playground.etalab.gouv.fr" class="button primary">Essayer dans Playground</a>

|                                 |                                              |
| ------------------------------- | -------------------------------------------- |
| **Nombre de paramètres**        | 30.7B                                        |
| **Nombre de paramètres actifs** | 30.7B                                        |
| **Licence**                     | Apache 2.0                                   |
| **Type**                        | `text-generation`                            |
| **Aliases**                     | `google/gemma-4-31B-it`, `openweight-medium` |
| **Fenêtre de contexte**         | 131072                                       |
| **Température recommandée**     | 1.0                                          |

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

| Tier               | RPM | RPD      | TPM     | TPD       |
| ------------------ | --- | -------- | ------- | --------- |
| Expérimentation    | 25  | 500      | 128 000 | 2 460 000 |
| Production limitée | 50  | illimité | 246 000 | illimité  |
| Production         | 200 | 100 000  | illimité | illimité  |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="image">Cover image</th></tr></thead><tbody><tr><td><strong>Chat</strong></td><td>/v1/chat/completions</td><td><a href="../guides/code.md">code.md</a></td><td><a href="../.gitbook/assets/icons/message.svg">message.svg</a></td></tr><tr><td><strong>Reasoning</strong></td><td>/v1/chat/completions</td><td><a href="../guides/reasoning.md">reasoning.md</a></td><td><a href="../.gitbook/assets/icons/brain.svg">brain.svg</a></td></tr><tr><td><strong>Function calling</strong></td><td>/v1/chat/completions</td><td><a href="../guides/function-calling.md">function-calling.md</a></td><td><a href="../.gitbook/assets/icons/screwdriver-wrench.svg">screwdriver-wrench.svg</a></td></tr><tr><td><strong>Analyse d'image</strong></td><td>/v1/chat/completions</td><td></td><td><a href="../.gitbook/assets/icons/eye.svg">eye.svg</a></td></tr></tbody></table>

{% hint style="info" icon="screwdriver-wrench" %}
**Comportement du function calling**

Sans le streaming, le modèle renvoie un tool call avec un content vide. En streaming, les arguments sont fragmentés sur plusieurs chunks SSE, et le finish\_reason: "tool\_calls" arrive dans un chunk distinct qui ne contient plus de tool\_calls.
{% endhint %}

{% hint style="info" icon="brain" %}
**Comportement du reasoning**

Gemma 4 est un modèle pouvant _raisonner_ (`Thinking`). Pour l'activer, il faut fournir cet argument dans le body du payload : `"chat_template_kwargs": {"enable_thinking": true}`.
{% endhint %}

</details>

<details>

<summary>gpt-oss-120b</summary>

MoE généraliste de grande taille pour des tâches de complexes.

<a href="https://huggingface.co/openai/gpt-oss-120b" class="button secondary">Model card</a> <a href="https://albert.playground.etalab.gouv.fr" class="button primary">Essayer dans Playground</a>

|                                 |                                           |
| ------------------------------- | ----------------------------------------- |
| **Nombre de paramètres**        | 117B                                      |
| **Nombre de paramètres actifs** | 5.1B                                      |
| **Type**                        | `text-generation`                         |
| **Licence**                     | Apache 2.0                                |
| **Aliases**                     | `openai/gpt-oss-120b`, `openweight-large` |
| **Fenêtre de contexte**         | 131072                                    |

{% hint style="success" icon="lightbulb" %}
Les tokens de raisonnement consomment le budget `max_tokens` : prévoyez une marge confortable même pour des réponses courtes (> 1024 tokens).
{% endhint %}

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

| Tier               | RPM | RPD    | TPM     | TPD       |
| ------------------ | --- | ------ | ------- | --------- |
| Expérimentation    | 10  | 1000   | 128 000 | 1 280 000 |
| Production limitée | 50  | 5000   | 246 000 | illimité  |
| Production         | 200 | 50 000 | illimité | illimité  |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Chat</strong></td><td>/v1/chat/completions</td><td><a href="../guides/chat-completions.md">chat-completions.md</a></td><td><a href="../.gitbook/assets/icons/message.svg">message.svg</a></td></tr><tr><td><strong>Reasoning</strong></td><td>/v1/chat/completions</td><td><a href="../guides/reasoning.md">reasoning.md</a></td><td><a href="../.gitbook/assets/icons/brain.svg">brain.svg</a></td></tr><tr><td><strong>Function calling</strong></td><td>/v1/chat/completions</td><td><a href="../guides/function-calling.md">function-calling.md</a></td><td><a href="../.gitbook/assets/icons/screwdriver-wrench.svg">screwdriver-wrench.svg</a></td></tr></tbody></table>

{% hint style="info" icon="screwdriver-wrench" %}
**Comportement du function calling**

Sans le streaming, modèle renvoie un tool call avec un content vide. En streaming, les arguments sont fragmentés sur plusieurs chunks SSE, et le finish\_reason: "tool\_calls" arrive dans un chunk distinct qui ne contient plus de tool\_calls.
{% endhint %}

</details>

<details>

<summary>lightonocr-3-4b</summary>

Modèle multimodal spécialisé pour l'OCR. Il est le modèle de référence pour l'OCR sur Albert API.

<a href="https://huggingface.co/lightonai/LightOnOCR-3-4B" class="button secondary">Model card</a> <a href="https://albert.playground.etalab.gouv.fr" class="button primary">Essayer dans Playground</a>

|             |                                               |
| ----------- | --------------------------------------------- |
| **Type**    | OCR (multimodal)                              |
| **Aliases** | `lightonai/LightOnOCR-3-4B`, `openweight-ocr` |
| **Statut**  | Stable                                        |

<!-- TODO: nombre de paramètres, licence, fenêtre de contexte -->

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

| Tier               | RPM | RPD    | TPM     | TPD       |
| ------------------ | --- | ------ | ------- | --------- |
| Expérimentation    | 50  | 1000   | 128 000 | 2 460 000 |
| Production limitée | 100 | 50 000 | 246 000 | illimité  |
| Production         | 200 | 100 000 | illimité | illimité |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>OCR (chat)</strong></td><td>/v1/chat/completions</td><td><a href="../guides/ocr.md">ocr.md</a></td><td><a href="../.gitbook/assets/icons/images.svg">images.svg</a></td></tr></tbody></table>

</details>

<details>

<summary>ministral-3-8b-instruct-2512</summary>

Modèle multimodal généraliste de petite taille, idéal pour des tâches simples comme de la classification ou de correction de texte.

<a href="https://huggingface.co/mistralai/Ministral-3-8B-Instruct-2512" class="button secondary">Model card</a> <a href="https://albert.playground.etalab.gouv.fr" class="button primary">Essayer dans Playground</a>

|                             |                                                              |
| --------------------------- | ------------------------------------------------------------ |
| **Nombre de paramètres**    | 8.9B                                                         |
| **Type**                    | `text-generation`                                            |
| **Licence**                 | Apache 2.0                                                   |
| **Aliases**                 | `mistralai/Ministral-3-8B-Instruct-2512`, `openweight-small` |
| **Format d'entrées**        | `text`, `image`                                              |
| **Fenêtre de contexte**     | 262144                                                       |
| **Température recommandée** | 0.1                                                          |

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

| Tier               | RPM | RPD      | TPM     | TPD       |
| ------------------ | --- | -------- | ------- | --------- |
| Expérimentation    | 50  | 1000     | 128 000 | 2 460 000 |
| Production limitée | 100 | 50 000   | 246 000 | illimité  |
| Production         | 200 | illimité | illimité | illimité  |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Chat</strong></td><td>/v1/chat/completions</td><td><a href="../guides/chat-completions.md">chat-completions.md</a></td><td><a href="../.gitbook/assets/icons/message.svg">message.svg</a></td></tr><tr><td><strong>Analyse d'image</strong></td><td>/v1/chat/completions</td><td><a href="../guides/chat-completions.md">chat-completions.md</a></td><td><a href="../.gitbook/assets/icons/eye.svg">eye.svg</a></td></tr><tr><td><strong>Function calling</strong></td><td>/v1/chat/completions</td><td><a href="../guides/function-calling.md">function-calling.md</a></td><td><a href="../.gitbook/assets/icons/screwdriver-wrench.svg">screwdriver-wrench.svg</a></td></tr></tbody></table>

{% hint style="info" icon="screwdriver-wrench" %}
**Comportement du function calling**

Sans le streaming, modèle renvoie un tool call avec un content vide. En streaming, les arguments sont fragmentés sur plusieurs chunks SSE, et le finish\_reason: "tool\_calls" arrive dans un chunk distinct qui ne contient plus de tool\_calls.
{% endhint %}

</details>

<details>

<summary>mistral-medium-3-5 <img src="https://img.shields.io/badge/mod%C3%A8le_partenaire-red" alt="modèle partenaire"></summary>

Modèle dense multimodal pour l'instruction, le raisonnement, le code et l'analyse d'images. L'identifiant `mistral-medium-2508` reste accepté comme alias.

<a href="https://huggingface.co/mistralai/Mistral-Medium-3.5-128B" class="button secondary">Model card</a>

|                          |                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------- |
| **Nombre de paramètres** | 128B                                                                               |
| **Type**                 | `image-text-to-text`                                                               |
| **Licence**              | Modified MIT                                                                       |
| **Aliases**              | `mistral-medium-2508`, `mistralai/Mistral-Medium-3.5-128`, `mistral-medium-latest` |
| **Format d'entrées**     | `text`, `image`                                                                    |
| **Fenêtre de contexte**  | 262144                                                                             |

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

{% hint style="warning" %}
Ce modèle est accessible uniquement aux administrations partenaires qui en font la demande. Vous pouvez utiliser le modèle `gpt-oss-120b` comme alternative à ce modèle.
{% endhint %}

| Tier       | RPM | RPD     | TPM      | TPD      |
| ---------- | --- | ------- | -------- | -------- |
| Production | 200 | 100 000 | illimité | illimité |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Chat</strong></td><td>/v1/chat/completions</td><td><a href="../guides/chat-completions.md">chat-completions.md</a></td><td><a href="../.gitbook/assets/icons/message.svg">message.svg</a></td></tr><tr><td><strong>Analyse d'image</strong></td><td>/v1/chat/completions</td><td><a href="../guides/chat-completions.md">chat-completions.md</a></td><td><a href="../.gitbook/assets/icons/eye.svg">eye.svg</a></td></tr><tr><td><strong>Reasoning</strong></td><td>/v1/chat/completions</td><td><a href="../guides/reasoning.md">reasoning.md</a></td><td><a href="../.gitbook/assets/icons/brain.svg">brain.svg</a></td></tr><tr><td><strong>Tool calling</strong></td><td>/v1/chat/completions</td><td><a href="../guides/function-calling.md">function-calling.md</a></td><td><a href="../.gitbook/assets/icons/screwdriver-wrench.svg">screwdriver-wrench.svg</a></td></tr></tbody></table>

</details>

<details>

<summary>mistral-ocr-4-1-1 <img src="https://img.shields.io/badge/mod%C3%A8le_partenaire-red" alt="modèle partenaire"></summary>

Modèle d'OCR compatible avec la pile Document AI de Mistral (`/v1/ocr`) permettant d’extraire du texte et des images entremêlés. L'identifiant `mistral-ocr-2512` reste accepté comme alias.

<a href="https://mistral.ai/news/ocr-4/" class="button secondary">Model card</a> <a href="https://albert.playground.etalab.gouv.fr" class="button primary">Essayer dans Playground</a>

|                          |                                            |
| ------------------------ | ------------------------------------------ |
| **Nombre de paramètres** | 3B                                         |
| **Type**                 | `image-to-text`                            |
| **Licence**              | `propriétaire`                             |
| **Aliases**              | `mistral-ocr-latest`, `mistral-ocr-2512` |
| **Fenêtre de contexte**  | 16384                                      |

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

{% hint style="warning" %}
Ce modèle est accessible uniquement aux administrations partenaires qui en font la demande. Vous pouvez utiliser le modèle `lightonocr-3-4b` comme alternative à ce modèle.
{% endhint %}

| Tier       | RPM | RPD    | TPM       | TPD      |
| ---------- | --- | ------ | --------- | -------- |
| Production | 200 | 10 000 | 5 000 000 | illimité |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Mistral Document AI</strong></td><td>/v1/ocr</td><td><a href="../guides/mistral-document-ai.md">mistral-document-ai.md</a></td><td><a href="../.gitbook/assets/icons/file-image.svg">file-image.svg</a></td></tr></tbody></table>

</details>

<details>

<summary>whisper-large-v3</summary>

<a href="https://huggingface.co/openai/whisper-large-v3" class="button secondary">Model card</a> <a href="https://transcripts.numerique.gouv.fr/" class="button primary">Essayer dans Transcripts</a>

|                          |                                               |
| ------------------------ | --------------------------------------------- |
| **Nombre de paramètres** | 1.55B                                         |
| **Type**                 | `automatic-speech-recognition`                |
| **Licence**              | Apache 2.0                                    |
| **Aliases**              | `openai/whisper-large-v3`, `openweight-audio` |
| **Fenêtre de contexte**  | Fichier audio jusqu'à 20 MB                   |

**Limites d'usage** ([en savoir plus](../compte-and-usage/quotas.md))

| Tier               | RPM | RPD    | TPM      | TPD      |
| ------------------ | --- | ------ | -------- | -------- |
| Expérimentation    | 50  | 1000   | illimité | illimité |
| Production limitée | 100 | 50 000 | illimité | illimité |
| Production         | 200 | 100 000 | illimité | illimité |

### Capacités

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Transcription</strong></td><td>/v1/audio/transcriptions</td><td><a href="../guides/audio-transcriptions.md">audio-transcriptions.md</a></td><td><a href="../.gitbook/assets/icons/microphone.svg">microphone.svg</a></td></tr><tr><td><strong>Diarization</strong></td><td>/v1/audio/transcriptions</td><td><a href="../guides/audio-transcriptions.md">audio-transcriptions.md</a></td><td><a href="../.gitbook/assets/icons/comments.svg">comments.svg</a></td></tr></tbody></table>

</details>

## Notes

`bge-m3` (`openweight-embeddings`) est désormais le seul modèle d'embeddings disponible.

## Expérimentation et fin de vie

- `deepseek-v4-flash` : l'expérimentation s'est terminée le 1er décembre 2026. Le modèle est désormais derrière l'alias `openweight-code` **provisoirement**. L'accès sera progressivement restreint aux administrations partenaires ; l'alias `openweight-code` sera alors retiré (les utilisateurs seront prévenus au préalable). Un modèle de code plus léger, ouvert à tous, suivra. Ce modèle extra-européen peut présenter certaines formes de censure des réponses ; à utiliser uniquement pour la génération de code.
- `gemma-4-31b-it` : l'expérimentation s'est terminée le 1er décembre 2026. Le modèle est désormais stable derrière l'alias `openweight-medium`.
- `qwen3-vl-embedding-8b` : l'expérimentation s'est terminée, modèle retiré sans remplaçant multimodal. Alternative texte : `bge-m3` / `openweight-embeddings`. Les vecteurs ne sont pas compatibles (1024 vs 4096 dimensions) : une réindexation est nécessaire.

### Modèles retirés

| Modèle retiré | Date de retrait | Remplacé par |
| --- | --- | --- |
| `qwen3-coder-30b-a3b-instruct` (`Qwen/Qwen3-Coder-30B-A3B-Instruct`) | 1er décembre 2026 | `deepseek-v4-flash` via `openweight-code` (provisoire) |
| `mistral-small-3-2-24b-instruct-2506` (`mistralai/Mistral-Small-3.2-24B-Instruct-2506`) | 1er décembre 2026 | `gemma-4-31b-it` via `openweight-medium` |
| `lightonocr-2-1b` (`lightonai/LightOnOCR-2-1B`) | 1er décembre 2026 | `lightonocr-3-4b` via `openweight-ocr` |
| `qwen3-vl-embedding-8b` (`Qwen/Qwen3-VL-Embedding-8B`) | 1er décembre 2026 | Aucun remplaçant multimodal (alternative texte : `bge-m3`) |

## Mises à jour du catalogue

Le catalogue est mis à jour **environ une fois par trimestre**. Les modèles sont choisis en fonction des besoins des administrations et de la capacité de calcul disponible, qui est limitée : chaque nouveau modèle en remplace souvent un autre.

* Les utilisateurs sont **prévenus avant le retrait** d'un modèle (par email et dans le [changelog](../ressources/changelog.md)).
* Les modèles peu utilisés peuvent être retirés.
* Les modèles extra-européens sont réservés à la génération de code.
* Vous souhaitez proposer un modèle ? Écrivez-nous ou passez par [Tchap](../ressources/support.md) : les suggestions sont étudiées à chaque mise à jour.

## Restrictions d'accès

- `mistral-medium-3-5` : réservé aux administrations partenaires. Alternative : `gpt-oss-120b`.
- `mistral-ocr-4-1-1` : réservé aux administrations partenaires. Alternative : `lightonocr-3-4b`.
- `deepseek-v4-flash` : accès progressivement restreint aux administrations partenaires. Aucune alternative ouverte pour le moment.

Pour savoir si votre organisme est partenaire, rapprochez-vous de votre DSI ou de votre ministère de tutelle (voir [Administrations partenaires](../prise-en-main/acces-et-eligibilite.md#administrations-partenaires)). Les modèles réservés ne sont pas accessibles au niveau Production limitée.

{% hint style="success" icon="sparkles" %}
Vous hésitez entre plusieurs modèles ? Décrivez votre cas d'usage à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=Quel%20mod%C3%A8le%20Albert%20API%20choisir%20pour%20mon%20cas%20d%27usage%20%3F).
{% endhint %}
  <!-- TODO: add the light code model when released -->
