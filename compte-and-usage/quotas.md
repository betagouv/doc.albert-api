---
icon: "gauge-simple-max"
---
# Quotas et limites

Chaque compte dispose de limites de consommation, configurées par la DINUM. Elles sont de 2 types : limites par token et limites par requête. Elles s'appliquent **au compte** : toutes vos clés partagent les mêmes quotas.

Les limites sont comptabilisées uniquement sur les endpoints qui appellent des modèles : `/v1/audio/transcriptions`, `/v1/chat/completions`, `/v1/embeddings`, `/v1/ocr` et `/v1/rerank`.

Les valeurs exactes, modèle par modèle, sont indiquées sur la page [Modèles disponibles](../modeles/available-models.md). Elles dépendent de votre **niveau d'accès**.

{% hint style="success" icon="sparkles" %}
Une question sur vos quotas ? Demandez à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=Comment%20augmenter%20mes%20quotas%20Albert%20API%20%3F).
{% endhint %}

## Quel niveau pour moi ?

| Niveau | Pour qui ? | Comment l'obtenir ? |
| --- | --- | --- |
| 🧪 **Expérimentation** | Tous les agents éligibles : développement, tests, usage individuel | Automatique à la création du compte |
| 🚀 **Production limitée** | Un **projet** ou un service numérique qui passe en production | Formulaire + email (voir ci-dessous). Accordé projet par projet |
| 🏭 **Production** | Les projets des [administrations partenaires](../prise-en-main/acces-et-eligibilite.md#administrations-partenaires) | Accord du référent IA de votre ministère |
| ⏱️ **Hausse temporaire** | Une formation, un événement, un traitement ponctuel | Email, avec les dates |
| 🌙 **Night Shift** | Des traitements par lots (_batch_) volumineux, la nuit | Email, au cas par cas |

{% hint style="info" %}
Les niveaux supérieurs servent à faire passer des **projets** en production. Ils ne sont pas attribués à titre individuel pour du développement : en expérimentation, vous disposez déjà de quotas adaptés au développement.
{% endhint %}

## Demander plus de quotas

{% stepper %}
{% step %}
### Vérifiez que votre compte existe

Le compte est créé lors de votre **première connexion** au [playground](https://albert.playground.etalab.gouv.fr/) avec ProConnect. Sans compte, nous ne pouvons pas appliquer de quotas. Si l'application tournera avec un compte de service, connectez-vous d'abord avec ce compte (voir [Connexion et compte](connexion-et-compte.md#compte-nominatif-ou-compte-de-service)).
{% endstep %}

{% step %}
### Remplissez le formulaire

Remplissez le [formulaire de passage en production limitée](https://grist.numerique.gouv.fr/o/albert/forms/dteMmqusoagbJ68woTRTZF/11). Le formulaire **n'envoie pas d'accusé de réception**.
{% endstep %}

{% step %}
### Envoyez un email

Écrivez à [albert.api@numerique.gouv.fr](mailto:albert.api@numerique.gouv.fr?subject=Demande%20de%20quotas%20Albert%20API) en indiquant :

* l'**adresse du compte** à faire évoluer ;
* le **projet** : à quoi il sert, pour qui, combien d'utilisateurs ;
* les **modèles** utilisés et les **volumes estimés** (requêtes par minute, tokens par jour) ;
* le **calendrier** (et les dates de fin pour une hausse temporaire).

Une demande précise est traitée bien plus vite.
{% endstep %}
{% endstepper %}

Une fois le niveau appliqué, vos compteurs repartent de zéro. Vérifiez vos nouvelles limites sur la page _Limits_ du playground ou avec `GET /v1/limits` (voir [Comment suivre sa consommation ?](#comment-suivre-sa-consommation)).

## Niveaux d'accès (tiers)

<details>

<summary><strong>🧪 Expérimentation</strong></summary>

### Conditions d'accès

L’accès à Albert API est ouvert à tous les agents de la fonction publique d'État à des fins d'expérimentation. Voir [Accès et éligibilité](../prise-en-main/acces-et-eligibilite.md).

### Conditions d'utilisation

* Accès aux modèles principaux d’Albert API
* Quotas adaptés au développement et aux tests
* Pas de garantie de disponibilité
* Accès restreint en période de forte demande

</details>

<details>

<summary><strong>🚀 Production limitée</strong></summary>

### Conditions d'accès

Ce niveau est accordé **projet par projet**, pour accélérer le passage en production de services numériques, notamment ceux qui ont un fort impact. Il ne sert pas au développement individuel.

Pour en faire la demande, suivez les étapes de [Demander plus de quotas](#demander-plus-de-quotas).

### Conditions d'utilisation

* Volumes plus importants qu'en expérimentation, dans la limite des quotas de production limitée
* Les modèles réservés aux administrations partenaires restent inaccessibles à ce niveau
* Pas de garantie de disponibilité

</details>

<details>

<summary><strong>🏭 Production (administrations partenaires)</strong></summary>

### Conditions d'accès

Ce niveau est réservé aux projets des **administrations partenaires**, qui cofinancent l'infrastructure d'Albert API. Il nécessite l'**accord explicite du référent IA** de votre ministère ou de votre établissement : faites-lui part de votre projet, puis écrivez-nous en le mettant en copie.

Pour savoir si votre organisme est partenaire, rapprochez-vous de votre DSI ou de votre ministère de tutelle.

### Conditions d'utilisation

* Accès à l'intégralité des modèles d'Albert API, y compris les modèles réservés aux partenaires
* Quotas d'utilisation élevés, détaillés par modèle sur la page [Modèles disponibles](../modeles/available-models.md)
* Garantie de disponibilité (SLA)
* Accompagnement personnalisé

{% hint style="info" icon="lightbulb" %}
Pourquoi un cofinancement ?

* Les coûts d’hébergement, de calcul (GPU, licences LLM) et de maintenance sont directement liés au nombre d’utilisateurs.
* La mutualisation permet une meilleure efficience de la dépense publique et évite aux ministères d’investir individuellement dans des infrastructures coûteuses et complexes.
* Albert API est une solution clé en main et sécurisée, permettant aux ministères de se concentrer sur leurs missions métiers.
{% endhint %}

</details>

<details>

<summary><strong>⏱️ Hausse temporaire</strong></summary>

Pour une formation, un atelier, une démonstration ou un traitement ponctuel, nous pouvons relever les quotas de quelques comptes pendant une période donnée.

Écrivez-nous suffisamment à l'avance en indiquant les adresses des comptes concernés, les dates, les modèles et le nombre de participants ou le volume à traiter. Prévenez-nous quand vous n'en avez plus besoin.

{% hint style="warning" %}
Une hausse de quotas ne garantit pas la disponibilité : si le modèle est très sollicité ce jour-là, vous pouvez recevoir des erreurs 503. Prévoyez un modèle de repli.
{% endhint %}

</details>

<details>

<summary><strong>🌙 Night Shift</strong></summary>

Ce niveau permet des traitements par lots (_batch_) dans l'attente de la fonctionnalité sur Albert API. Vous disposez d'un accès quasi illimité aux modèles, à condition d'exécuter vos requêtes sur une tranche horaire déterminée.

### Conditions d'accès

Ce niveau est une solution transitoire, accordée **au cas par cas** aux projets bloqués par les quotas de la production limitée et dont les traitements peuvent tourner la nuit, en asynchrone. Il demande un suivi de notre part pour vérifier que les horaires sont respectés.

Pour en faire la demande, écrivez à : albert.api@numerique.gouv.fr, en décrivant le traitement et les volumes.

### Conditions d'utilisation

* Soumettre les requêtes exclusivement entre 22 h et 4 h (heure de Paris).

{% hint style="warning" %}
Ce niveau remplace les quotas de la production limitée ; surveillez donc votre consommation en journée, car une utilisation excessive pourrait compromettre le bon fonctionnement de l’infrastructure.
{% endhint %}

</details>

## Limites par token

Dans Albert API, les limites par token sont exprimées en **tokens par minute (TPM) et par jour (TPD)**.

{% hint style="info" icon="lightbulb" %}
Si vous vous demandez ce qu'est un token ou comment le texte est découpé en tokens, consultez notre FAQ *[Qu'est-ce qu'un token ?](../ressources/faq.md#quest-ce-quun-token)*.
{% endhint %}

### Comment sont comptabilisés les tokens ?

Les tokens sont comptabilisés sur les endpoints qui appellent des modèles : `/v1/audio/transcriptions`, `/v1/chat/completions`, `/v1/embeddings`, `/v1/ocr` et `/v1/rerank`. Ils sont comptabilisés différemment selon les endpoints.

Vous retrouvez un champ `usage` dans la réponse de chacun de ces endpoints, vous indiquant le nombre de tokens consommés par la requête.
De plus, les en-têtes de la réponse indiquent l'état de vos limites, voir [Suivre sa consommation en temps réel](#suivre-sa-consommation-en-temps-reel).

{% tabs %}
{% tab title="/v1/chat/completions" %}

**Les tokens sont comptabilisés sur tous les messages de la requête ainsi que sur tous les tokens générés par le modèle (content, reasoning, tool calls, etc.)**.

* `prompt_tokens` : tokens de tous les messages de la requête (content, reasoning, etc.)
* `completion_tokens` : tokens générés par le modèle (content, reasoning, tool calls, etc.)

Voici un exemple de requête avec sa réponse :

```json
{
    "model": "openweight-large",
    "messages": [
        {
            "role": "system",
            "content": "Tu es un assistant de chat qui répond à des questions." → 12 tokens
        },
        {
            "role": "user",
            "content": "Bonjour, comment allez-vous ?" → 6 tokens
        },
        {
            "role": "assistant",
            "content": "Je vais bien, merci pour votre question." → 9 tokens
        },
        {
            "role": "user",
            "content": "Quel est votre nom ?" → 5 tokens
        }
    ]
}
```

**Réponse**
```json
{
    "id": "chatcmpl-1234567890",
    "object": "chat.completion",
    "created": 1717000000,
    "model": "openweight-large",
    "choices": [
        {
            "index": 0,
            "message": {
                "role": "assistant",
                "content": "Je m'appelle Albert." → 5 tokens
            },
            "finish_reason": "stop"
        }
    ],
   "usage": {
        "prompt_tokens": 32,
        "completion_tokens": 5,
        "total_tokens": 37,
        "prompt_tokens_details": {
            "cached_tokens": 0
            },
        "cost": 0,
        "impacts": {
            "kWh": 0,
            "kgCO2eq": 0
        }
    }
  }
```


{% endtab %}
{% tab title="/v1/embeddings" %}

Les tokens sont comptabilisés **uniquement sur les inputs** de la requête.

* `prompt_tokens` : tokens des textes passés dans `input` (ou dans `messages`)
* `completion_tokens` : toujours 0

Voici un exemple de requête :
```json
{
    "model": "openweight-embeddings",
    "input": [
        "Albert API est un outil d'IA open source.", → 10 tokens
        "Il est développé par la communauté de l'IA open source." → 13 tokens
    ]
}
```

{% endtab %}
{% tab title="/v1/rerank" %}

Les tokens sont comptabilisés **uniquement sur le query et les documents** de la requête.

* `prompt_tokens` : tokens de `query` + tokens de chaque document
* `completion_tokens` : toujours 0

Voici un exemple de requête :
```json
{
    "model": "openweight-rerank",
    "query": "Albert API est un outil d'IA open source.", → 10 tokens
    "documents": [
        "Albert API est un outil d'IA open source.", → 10 tokens
        "Il est développé par la communauté de l'IA open source." → 13 tokens
    ]
}
```
{% endtab %}

{% tab title="/v1/audio/transcriptions" %}

Les tokens sont comptabilisés sur le **`prompt` optionnel** (si fourni) et sur le **texte transcrit** renvoyé par le modèle. Le fichier audio lui-même n'est **pas** tokenisé.

* `prompt_tokens` : tokens du champ `prompt` (0 si le prompt est vide ou omis)
* `completion_tokens` : tokens du texte de la transcription

Voici un exemple de requête avec sa réponse :

```json
{
    "model": "whisper-large-v3",
    "file": "enregistrement.mp3",
    "language": "fr",
    "prompt": "Réunion d'équipe, vocabulaire technique." → 8 tokens
}
```

**Réponse** (`response_format=json`)
```json
{
    "id": "audio-1234567890",
    "model": "whisper-large-v3",
    "text": "Bonjour à tous, passons au point suivant de l'ordre du jour." → 14 tokens,
    "usage": {
        "prompt_tokens": 8,
        "completion_tokens": 14,
        "total_tokens": 22,
        "prompt_tokens_details": {
            "cached_tokens": 0
        },
        "cost": 0,
        "impacts": {
            "kWh": 0,
            "kgCO2eq": 0
        }
    }
}
```

{% endtab %}

{% tab title="/v1/ocr" %}

Les tokens sont comptabilisés sur le **`document_annotation_prompt` optionnel** (si fourni) et sur le **texte extrait** (markdown des pages + annotation document éventuelle). Le document ou l'image en entrée n'est **pas** tokenisé.

* `prompt_tokens` : tokens du champ `document_annotation_prompt` (0 si omis)
* `completion_tokens` : tokens du markdown de chaque page, plus ceux de `document_annotation` le cas échéant

Voici un exemple de requête avec sa réponse :

```json
{
    "model": "mistral-ocr-4-1-1",
    "document": {
        "type": "document_url",
        "document_url": "https://example.com/facture.pdf"
    },
    "document_annotation_prompt": "Extrais le numéro de facture." → 6 tokens
}
```

**Réponse**
```json
{
    "id": "ocr-1234567890",
    "model": "mistral-ocr-4-1-1",
    "pages": [
        {
            "index": 0,
            "markdown": "# Facture\nNuméro : FAC-2024-42\nMontant : 120 €" → 18 tokens,
            "images": []
        }
    ],
    "document_annotation": "{\"invoice_number\": \"FAC-2024-42\"}" → 8 tokens,
    "usage": {
        "prompt_tokens": 6,
        "completion_tokens": 26,
        "total_tokens": 32,
        "prompt_tokens_details": {
            "cached_tokens": 0
        },
        "cost": 0,
        "impacts": {
            "kWh": 0,
            "kgCO2eq": 0
        }
    }
}
```

{% endtab %}
{% endtabs %}

### Décompte du modèle ou d'Albert API

Lorsque le modèle renvoie son propre décompte de tokens (champ `usage` de sa réponse), Albert API reprend ce décompte, calculé avec le tokenizer du modèle. Sinon, Albert API compte les tokens avec son propre tokenizer, voir la FAQ *[Qu'est-ce qu'un token ?](../ressources/faq.md#quest-ce-quun-token)*.

### Tokens en cache

Lorsqu'une partie du prompt a déjà été traitée récemment par le modèle (par exemple un long message système identique d'une requête à l'autre), le modèle la sert depuis son cache. Ces tokens sont indiqués dans `usage.prompt_tokens_details.cached_tokens` et sont déjà inclus dans `prompt_tokens`. Si le modèle ne renvoie pas ce champ, `cached_tokens` vaut 0.

Les tokens en cache demandent moins de ressources au modèle : seuls 20 % d'entre eux sont décomptés de vos limites TPM et TPD.

```
tokens décomptés = prompt_tokens + completion_tokens - 0,8 × cached_tokens (arrondi à l'entier)
```

Par exemple, une requête de 1 000 tokens de prompt, dont 800 en cache, et 200 tokens générés décompte 1 000 + 200 - 0,8 × 800 = 560 tokens de vos limites. Cette réduction ne s'applique qu'aux limites : `prompt_tokens` et `cost` restent inchangés.

## Limites par requête

Dans Albert API, les limites par requête sont exprimées en **requêtes par minute (RPM) et par jour (RPD)**.
Les requêtes sont comptabilisées uniquement sur les endpoints qui appellent un modèle.

## Quand les limites sont-elles décomptées ?

1. **Avant l'appel au modèle** : la requête est refusée (**429**) s'il ne vous reste plus de requête dans votre limite RPM ou RPD, ou s'il vous reste moins de tokens dans votre limite TPM ou TPD que n'en compte le prompt. Le prompt est alors estimé avec le tokenizer d'Albert API, car le modèle n'a pas encore répondu.
2. **Après une réponse réussie** : la requête compte pour 1 dans vos limites RPM et RPD, et ses tokens sont décomptés de vos limites TPM et TPD.

Les limites par minute et par jour sont calculées sur des **fenêtres glissantes** : une requête cesse de compter 1 minute (RPM, TPM) ou 24 heures (RPD, TPD) après avoir été décomptée. Il n'y a pas de remise à zéro à heure fixe.

Une requête refusée ou en échec n'est jamais décomptée. En streaming, la requête est décomptée à la fin du flux. Si vous coupez le flux avant la fin, la requête est décomptée avec les tokens du prompt et les tokens générés déjà reçus.

## Comment suivre sa consommation ?

### Voir ses limites et ce qu’il en reste

Deux moyens de consulter vos limites et ce que vous en avez consommé, pour chaque modèle auquel vous avez accès :

{% tabs %}
{% tab title="Playground" icon="globe-pointer" %}
Connectez-vous sur le [Playground Albert API](https://albert.playground.etalab.gouv.fr) et ouvrez la page **Limits**. Pour chaque modèle, elle affiche la valeur de chaque limite (RPM, RPD, TPM et TPD) et ce que vous en avez consommé dans la fenêtre en cours. La page se met à jour toutes les 30 secondes.
{% endtab %}

{% tab title="API" icon="square-terminal" %}
Appelez l’endpoint [GET /v1/limits](https://guides.ia.numerique.gouv.fr/albert-api/api-reference/liste-des-endpoint/limits#get-v1-limits) :

```bash
curl -X GET "https://albert.api.etalab.gouv.fr/v1/limits" \
  -H "Authorization: Bearer $ALBERT_API_KEY"
```

La réponse contient un élément par modèle auquel vous avez accès :

```json
{
    "object": "list",
    "data": [
        {
            "object": "model_limits",
            "router_id": 1,
            "model": "openweight-large",
            "limits": [
                {"type": "tpm", "value": 100000, "remaining": 87500},
                {"type": "tpd", "value": null, "remaining": 0},
                {"type": "rpm", "value": 60, "remaining": 58},
                {"type": "rpd", "value": 1000, "remaining": 942}
            ]
        }
    ]
}
```

* `value` : valeur de la limite. `null` signifie qu’il n’y a pas de limite sur ce type ; `remaining` n’a alors pas de sens.
* `remaining` : ce qu’il reste de la limite dans la fenêtre en cours (minute ou jour).
{% endtab %}
{% endtabs %}

Les limites TPM, TPD, RPM et RPD de chaque modèle par niveau d’accès (expérimentation, production limitée, production) sont aussi listées sur la page [Modèles disponibles](../modeles/available-models.md).

### Suivre sa consommation en temps réel

À chaque appel vers un modèle, que la requête réussisse ou soit refusée (429), les en-têtes de la réponse indiquent l’état de vos limites :

```
x-ratelimit-limit-requests: 60
x-ratelimit-remaining-requests: 59
x-ratelimit-reset-requests: 49s
x-ratelimit-limit-tokens: 1000000
x-ratelimit-remaining-tokens: 12000
x-ratelimit-reset-tokens: 5h12m30s
```

| En-tête                          | Contenu                                                    |
| -------------------------------- | ---------------------------------------------------------- |
| `x-ratelimit-limit-requests`     | Valeur de la limite de requêtes (RPM ou RPD)               |
| `x-ratelimit-remaining-requests` | Requêtes restantes dans la fenêtre                         |
| `x-ratelimit-reset-requests`     | Temps avant la réinitialisation de la fenêtre, ex. `49s`   |
| `x-ratelimit-limit-tokens`       | Valeur de la limite de tokens (TPM ou TPD)                 |
| `x-ratelimit-remaining-tokens`   | Tokens restants dans la fenêtre                            |
| `x-ratelimit-reset-tokens`       | Temps avant la réinitialisation de la fenêtre, ex. `5h12m30s` |

* **Fenêtre indiquée** : si une limite par minute et une limite par jour sont définies, les en-têtes indiquent celle où il vous reste le moins. Les en-têtes de requêtes et de tokens peuvent donc décrire des fenêtres différentes, comme dans l’exemple ci-dessus (requêtes par minute, tokens par jour).
* **Pas de limite** : si aucune limite de requêtes (ou de tokens) n’est définie pour le modèle, les en-têtes correspondants sont absents.

Le corps de la réponse contient aussi un champ `usage` avec le détail des tokens consommés par la requête :

```json
"usage": {
    "prompt_tokens": int,
    "completion_tokens": int,
    "total_tokens": int,
    "prompt_tokens_details": {
        "cached_tokens": int
    },
    "cost": float,
    "impacts": {
        "kWh": float,
        "kgCO2eq": float
    }
}
```

### Consulter l’historique de consommation

Deux moyens de consulter votre consommation cumulée :

{% tabs %}
{% tab title="Playground" icon="globe-pointer" %}
Connectez-vous sur le [Playground Albert API](https://albert.playground.etalab.gouv.fr) et ouvrez la page **Usage**.

<figure><img src="../.gitbook/assets/screenshots/playground-usage-page.png" alt="Page Usage du Playground Albert API"><figcaption>Page Usage du Playground</figcaption></figure>
{% endtab %}

{% tab title="API" icon="square-terminal" %}
Appelez l’endpoint [GET /v1/usage](https://guides.ia.numerique.gouv.fr/albert-api/api-reference/liste-des-endpoint/usage#get-v1-usage) en indiquant la période souhaitée (timestamps Unix, paramètres obligatoires) :

```bash
curl -G "https://albert.api.etalab.gouv.fr/v1/usage" \
  -H "Authorization: Bearer $ALBERT_API_KEY" \
  -d start_time=... \
  -d end_time=...
```

La réponse contient votre consommation regroupée par jour (UTC). Pour le détail des paramètres et du format de réponse : [Usage & facturation](usage.md).
{% endtab %}
{% endtabs %}

### Dépassement de limites

Lorsqu’une de vos limites est atteinte, l’API répond **429 Too Many Requests** et le message d’erreur indique la limite dépassée. Stratégie recommandée : attendre la durée indiquée par `x-ratelimit-reset-requests` ou `x-ratelimit-reset-tokens` avant de réessayer, appliquer un **backoff exponentiel** et réduire le parallélisme.

### Modèle saturé

Indépendamment de vos limites, un modèle qui reçoit trop de requêtes simultanées peut répondre **503 Model is too busy**. Cette réponse inclut un en-tête **`Retry-After`** indiquant le nombre de secondes à attendre avant de réessayer. Une requête refusée en 503 n’est pas décomptée de vos limites. Pour éviter d’être bloqué en production, prévoyez un repli vers un autre modèle, voir la FAQ *[Pourquoi l'API renvoie une erreur 503 « Model is too busy » ?](../ressources/faq.md#pourquoi-lapi-renvoie-une-erreur-503-model-is-too-busy)*.
