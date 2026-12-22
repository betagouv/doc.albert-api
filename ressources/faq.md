---
description: Besoin d'aide ? On vous répond !
icon: comment-question
---

# Foire aux questions (FAQ)

{% hint style="success" icon="sparkles" %}
**Le plus rapide : posez votre question à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=).** Il connaît toutes les pages de ce site et répond en quelques secondes.
{% endhint %}

## Accès et compte

<details>

<summary><strong>Albert API, L'Assistant, Transcripts : quelle différence ?</strong></summary>

* **Albert API** est une API pour les développeurs : elle permet de brancher des modèles d'IA dans une application ou un script. Le playground sert seulement à créer des clés et à tester.
* **[L'Assistant](https://assistant.numerique.gouv.fr/)** est un assistant conversationnel prêt à l'emploi pour les agents.
* **[Transcripts](https://transcripts.numerique.gouv.fr/)** transcrit et résume vos réunions.

L'Assistant et Transcripts sont portés par d'autres équipes : l'adresse de support d'Albert API ne peut pas répondre à leur sujet. Pour L'Assistant, écrivez à [support-assistant@numerique.gouv.fr](mailto:support-assistant@numerique.gouv.fr).

</details>

<details>

<summary><strong>Pourquoi mon compte n'est pas autorisé ?</strong></summary>

Seules les administrations de l'État et les organismes placés sous sa tutelle ont accès à Albert API, et l'éligibilité est vérifiée par ProConnect à partir de votre **adresse professionnelle**.

Les cas possibles (collectivités, entreprises, associations, étudiants…) et la marche à suivre sont détaillés sur la page [Accès et éligibilité](../prise-en-main/acces-et-eligibilite.md).

</details>

<details>

<summary><strong>Comment savoir si je relève d'une administration de l'État ou d'un organisme placé sous sa tutelle ?</strong></summary>

Le lien avec l'État est défini dans les textes qui encadrent votre organisme (loi, décret, statuts, convention constitutive). Une co-tutelle suffit. Si votre organisme est éligible mais pas reconnu par ProConnect, faites une demande sur [DataPass](https://datapass.api.gouv.fr/formulaires/produits_dinum/demande/nouveau). Voir [Accès et éligibilité](../prise-en-main/acces-et-eligibilite.md#comment-savoir-si-je-releve-de-letat).

</details>

<details>

<summary><strong>Albert API est-il payant ?</strong></summary>

Non. Albert API est gratuit pour les administrations éligibles, dans la limite des quotas de leur niveau d'accès. Les [administrations partenaires](../prise-en-main/acces-et-eligibilite.md#administrations-partenaires) cofinancent l'infrastructure en échange d'un niveau de service supérieur.

</details>

<details>

<summary><strong>Mes élèves ou mes étudiants peuvent-ils utiliser Albert API ?</strong></summary>

Ils ne peuvent pas avoir de compte. Un enseignant peut en revanche construire un outil qui utilise Albert API et le proposer à ses élèves, sans leur confier la clé. Voir [Élèves et étudiants](../prise-en-main/acces-et-eligibilite.md#eleves-et-etudiants).

</details>

<details>

<summary><strong>Je n'arrive pas à me connecter avec ProConnect</strong></summary>

Bouton absent, code de vérification non reçu, clés disparues après la migration : voir [Connexion et compte](../compte-and-usage/connexion-et-compte.md).

</details>

<details>

<summary><strong>Faut-il utiliser un compte nominatif ou un compte de service en production ?</strong></summary>

Un compte nominatif est à privilégier. Un compte de service est possible si votre fournisseur d'identité accepte les adresses fonctionnelles dans ProConnect. Voir [Connexion et compte](../compte-and-usage/connexion-et-compte.md#compte-nominatif-ou-compte-de-service).

</details>

## Clés et quotas

<details>

<summary><strong>Est-ce que je peux avoir une clé d'API sans expiration ?</strong></summary>

Non, il est impossible d'obtenir une clé d'API sans expiration pour des raisons de sécurité. Toutes les clés d'API ont une date d'expiration de maximum 1 an à compter de la date de création. Vous pouvez configurer une clé avec une date d'expiration inférieure à 1 an lors de la création.

</details>

<details>

<summary><strong>J'ai perdu ma clé, ou elle a fuité</strong></summary>

Une clé n'est affichée qu'une fois : créez-en une nouvelle et révoquez l'ancienne. En cas de fuite, révoquez-la immédiatement. Voir [Connexion et compte](../compte-and-usage/connexion-et-compte.md#jai-perdu-ma-cle).

</details>

<details>

<summary><strong>Comment augmenter mes quotas ?</strong></summary>

Les quotas supérieurs sont accordés **projet par projet**, pour faire passer un service en production : formulaire puis email. Des hausses temporaires sont possibles pour une formation ou un traitement ponctuel. Voir [Demander plus de quotas](../compte-and-usage/quotas.md#demander-plus-de-quotas).

</details>

<details>

<summary><strong>Mon organisme est-il partenaire ?</strong></summary>

Rapprochez-vous de votre DSI ou de votre ministère de tutelle. Dans l'enseignement supérieur et la recherche, le partenariat se décide établissement par établissement. Voir [Administrations partenaires](../prise-en-main/acces-et-eligibilite.md#administrations-partenaires).

</details>

<details>

<summary><strong>Qu'est-ce qu'un token ?</strong></summary>

Un token est une unité de mesure de la consommation des LLM. Un token correspond à un mot ou une partie de mot.

Exemple :

* "Albert" → 1 token
* "centraliser" → 2 tokens ("centr" et "aliser")

{% hint style="info" %}
La ponctuation est comptabilisée comme un token !
{% endhint %}

Le _tokenizer_, c'est-à-dire l'algorithme permettant de transformer le texte en tokens, est propre à chaque modèle. Lorsque le modèle renvoie son propre décompte de tokens, Albert API le reprend tel quel. Sinon, ainsi que pour estimer le prompt avant l'appel au modèle et pour les transcriptions audio, Albert API utilise un tokenizer opensource, [_Tiktoken o200k\_base_](https://github.com/openai/tiktoken). Pour en savoir plus, consultez [Quotas et limites](../compte-and-usage/quotas.md#decompte-du-modele-ou-dalbert-api).

Vous pouvez tester ce tokenizer sur des textes sur [ce simulateur](https://tiktokenizer.vercel.app/?model=o200k_base).

</details>

## Erreurs

<details>

<summary><strong>Pourquoi l'API renvoie une erreur 429 ?</strong></summary>

Vous avez atteint une de vos limites (requêtes ou tokens, par minute ou par jour). Toutes vos clés partagent les mêmes quotas, calculés sur des fenêtres glissantes. Voir [Dépassement de limites](../compte-and-usage/quotas.md#depassement-de-limites).

</details>

<details>

<summary><strong>Pourquoi l'API renvoie une erreur 503 « Model is too busy » ?</strong></summary>

Lorsque le modèle moteur est saturé, c'est-à-dire qu'il reçoit trop de requête, les endpoints concernés peuvent répondre une erreur **503** **« Model is too busy »**.

Cette situation est temporaire. Pour prévenir ce problème en production nous vous recommandons de mettre en place une bascule automatique de vos requêtes (fallback) vers un autre modèle. Pour vous aider, Albert API met à disposition un endpoint `GET /health/models` pour surveiller l'état de chaque modèle (voir l'[API reference](../api-reference/liste-des-endpoint/README.md)). Vous pouvez aussi suivre la [page de statut](https://ia.numerique.gouv.fr/outils-ia/albert-api/statuts-de-lapi/).

</details>

<details>

<summary><strong>Pourquoi le playground m'affiche une erreur "removeChild" ?</strong></summary>

Si vous rencontrez l'erreur ci-dessous en vous connectant au playground d'Albert API, cette erreur est due à un bug dans le code JavaScript de votre navigateur.

<figure><img src="../.gitbook/assets/screenshots/playground-removechild-error.png" alt=""><figcaption></figcaption></figure>

Elle se produit lorsque le navigateur cherche à traduire la page web. Pour corriger cette erreur, vous devez désactiver les extensions de traduction qui sont actives dans votre navigateur.

Si cela ne suffit pas, vous pouvez contacter le support en vous rendant sur la page [Support](support.md).

</details>

<details>

<summary><strong>Quelle est la durée maximale d'une requête ?</strong></summary>

La durée maximale d'une requête sur Albert API est de 4 minutes. Au-delà, la requête est interrompue pour dépassement du délai d'attente (_timeout_).

</details>

## Intégration et réseau

<details>

<summary><strong>Pourquoi mon appel API est bloqué par la politique CORS ?</strong></summary>

Albert API ne renvoie pas l'en-tête `Access-Control-Allow-Origin` dans ses réponses car l'API n'est pas destinée à être appelée depuis un navigateur.

Nous n'activons volontairement pas CORS sur cette API. L'API est destinée à être consommée par des applications serveur, où la clé d'authentification peut être conservée de manière sécurisée. Autoriser les appels depuis un navigateur encouragerait l'exposition de jetons d'API dans du code JavaScript, ce qui constitue une mauvaise pratique de sécurité. Les applications web doivent appeler cette API via leur propre backend, qui est responsable de protéger les identifiants d'accès.

Solutions possibles :

* un petit backend (ou une fonction _serverless_) qui garde la clé et relaie les appels ;
* un outil d'automatisation côté serveur comme n8n ;
* pour un site statique (GitLab Pages, forge…), il faut ajouter un de ces relais : la clé ne doit jamais se trouver dans le code envoyé au navigateur.

</details>

<details>

<summary><strong>Puis-je utiliser Albert API avec n8n, OpenWebUI, LibreChat, Nextcloud… ?</strong></summary>

Oui, avec tout outil compatible OpenAI qui permet de configurer une URL de base et une clé :

* URL de base : `https://albert.api.etalab.gouv.fr/v1`
* Clé : votre clé Albert API

La clé doit rester côté serveur. Pour un outil partagé entre plusieurs agents, demandez des quotas adaptés au projet (voir [Quotas et limites](../compte-and-usage/quotas.md)). Pour les outils de code (OpenCode, Cline, Kilo Code…), voir [Coder avec Albert API](../guides/code.md).

</details>

<details>

<summary><strong>Albert API propose-t-il une interface de chat ?</strong></summary>

Non. Le playground permet de créer des clés et de tester les modèles, pas de travailler au quotidien. Pour un assistant conversationnel, utilisez [L'Assistant](https://assistant.numerique.gouv.fr/), ou développez votre propre interface avec Albert API.

</details>

<details>

<summary><strong>Albert API est-il accessible depuis le RIE ?</strong></summary>

Non, Albert API n'est pas exposé sur le RIE : il est accessible uniquement depuis [internet](https://albert.api.etalab.gouv.fr). Si votre poste ou votre serveur passe par le RIE ou par un proxy d'administration, celui-ci doit laisser sortir les requêtes vers `albert.api.etalab.gouv.fr` : voyez avec votre DSI. Suivez le [changelog](changelog.md) pour les évolutions.

</details>

## Modèles

<details>

<summary><strong>Pourquoi tel modèle n'est-il pas disponible ?</strong></summary>

La capacité de calcul est limitée et le catalogue est mis à jour environ trois fois par an. Les suggestions sont étudiées à chaque mise à jour. Voir [Mises à jour du catalogue](../modeles/available-models.md#mises-a-jour-du-catalogue).

</details>

<details>

<summary><strong>Albert API peut-il chercher sur le web ou générer des images ?</strong></summary>

Non. Albert API ne propose ni recherche web, ni génération d'images, ni synthèse vocale. Voir [Choisir un modèle](../modeles/available-models.md#choisir-un-modele).

</details>

## Sécurité et conformité

<details>

<summary><strong>Puis-je envoyer des données sensibles ?</strong></summary>

Oui pour les données sensibles au sens de la loi SREN, non pour les informations classifiées ou Diffusion Restreinte. Voir [Sécurité des données](security.md#questions-frequentes).

</details>

<details>

<summary><strong>Est-ce que je peux utiliser Albert API avec des données de santé ?</strong></summary>

[Aucune donnée de santé à caractère personnel n'est conservée par Albert API](security.md) : aucun contenu de requête, aucune conversation, aucun entraînement ; les données de trace ne permettent pas de déduire d'informations sur la santé d'une personne.

En conséquence, Albert API est compatible avec le traitement de données de santé, et ne nécessite pas de certification HDS.

Toutefois, en tant qu'utilisateur d'Albert API, vous pouvez être dans l'obligation d'être hébergé chez un hébergeur certifié HDS et/ou de certifier votre produit, notamment si vous conservez des données de santé à caractère personnel pour le compte de tiers.

</details>

<details>

<summary><strong>Comment connaître l'impact environnemental de mes requêtes ?</strong></summary>

L'endpoint `GET /v1/usage` renvoie, jour par jour, une estimation de l'énergie consommée et des émissions de gaz à effet de serre de votre compte (méthodologie EcoLogits). Voir [Usage et facturation](../compte-and-usage/usage.md).

</details>
