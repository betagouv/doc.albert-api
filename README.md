---
icon: stars
---

# Qu'est-ce qu'Albert API ?

Albert API permet aux applications et agents d’appeler des modèles de **génération de texte**, d’**embeddings**, de **classification** (rerank), de **reconnaissance vocale**, d’**OCR** et des services de **recherche** sur des corpus indexés, via des routes et des schémas calqués sur l’**API OpenAI** là où c’est pertinent.

## À qui s’adresse cette documentation

Cette documentation vise les **développeurs et développeuses** qui intègrent l’API dans un produit ou un script : authentification, choix de modèles, appels HTTP et bonnes pratiques opérationnelles (quotas, erreurs, retries).

{% hint style="info" %}
Vous cherchez un assistant conversationnel prêt à l'emploi ? Utilisez l'[Assistant IA](https://assistant.numerique.gouv.fr/). Pour transcrire des réunions, utilisez [Transcripts](https://transcripts.numerique.gouv.fr/). Albert API est l'API sur laquelle ce type d'outils peut être construit.
{% endhint %}

## URL et spécification

* **URL de base :** `https://albert.api.etalab.gouv.fr`
* **OpenAPI 3.1 :** [Référence OpenAPI interactive et schémas](api-reference/liste-des-endpoint/README.md)

## Prochaines étapes

1. [Accès et éligibilité](prise-en-main/acces-et-eligibilite.md) — qui peut utiliser Albert API.
2. [Démarrage rapide](prise-en-main/quickstart.md) — premier appel `POST /v1/chat/completions`.
3. [Clefs API](compte-and-usage/api-keys.md) — en-tête Bearer, expiration et révocation des clefs.
4. [Guides](guides/chat-completions.md) — paramètres avancés, streaming, outils et RAG.

{% hint style="success" icon="sparkles" %}
**Une question ?** Posez-la à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=) : il connaît toutes les pages de ce site.
{% endhint %}

## Obtenir un accès

Si vous êtes agent d'une administration de l’État ou d'un organisme sous sa tutelle, l’accès à Albert API est gratuit et se fait directement via ProConnect, sans demande préalable. Voir [Accès et éligibilité](prise-en-main/acces-et-eligibilite.md) et, en cas de problème de connexion, [Connexion et compte](compte-and-usage/connexion-et-compte.md).

## Tarifs & quotas (vision par modèle)

La page “Tarifs et limites” liste, pour des familles de modèles, des quotas d’usage en mode **expérimentation** et **production** (RPM/RPD/TPM/TPD).

[Tarifs et limites](https://ia.numerique.gouv.fr/outils-ia/albert-api/tarifs-et-limites/)

{% hint style="warning" %}
⚠️ Les quotas indiqués sur le site sont une vue “tarifs” : pour connaître vos limites exactes (compte, routeurs, fenêtres) et ce qu’il vous en reste, consultez la page **Limits** du Playground ou l’endpoint **`GET /v1/limits`**, et la page [Quotas & limites](compte-and-usage/quotas.md).
{% endhint %}

## Sécurité & hébergement souverain

Albert API bénéficie d’un environnement cloud souverain (certification **SecNumCloud** via Outscale) et a des engagements de traitement des données :

* Albert API ne conserve aucune trace des conversations envoyées aux modèles (voir [la page dédiée](ressources/security.md))
* Albert API n’envoie aucune de vos données sur Internet.

[Sécurité & hébergement](https://ia.numerique.gouv.fr/outils-ia/albert-api/infrastructure-s%C3%A9curis%C3%A9e/)

## Compatibilité OpenAI

Albert API est **compatible OpenAI** sur les endpoints courants : en conservant votre code basé sur le SDK ou sur des appels HTTP OpenAI, vous changez en principe uniquement la **base URL** (ici `https://albert.api.etalab.gouv.fr/v1`) et la **clé** (jeton Albert).

Pour aller plus loin : [Chat completions](guides/chat-completions.md), [page de l’endpoint Chat](https://guides.ia.numerique.gouv.fr/albert-api/api-reference/liste-des-endpoint/chat).

## Statut en production

Pour suivre le statut opérationnel de l’API (quand publié), voir :

[Statut en production](https://ia.numerique.gouv.fr/outils-ia/albert-api/statuts-de-lapi/)

## Données de santé

[Aucune donnée de santé à caractère personnelle n'est conservée par Albert API](ressources/security.md) : aucun contenu de requête, aucune conversation, aucun entrainement, les données de traces ne permet de déduire des informations sur la santé d'une personne.

En conséquence, **Albert API est compatible avec le traitement de données de santé, et ne nécessite pas de certification HDS**.

Toutefois, en tant qu'utilisateur d'Albert API, vous pouvez être dans l'obligation d'être hébergé chez un hébergeur certifié HDS et/ou de certifier votre produit, notamment si vous conservez des données de santé à caractère personnel pour le compte de tiers.
