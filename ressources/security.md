---
description: >-
  L'inférence Albert API est une offre "zero data retention" : elle ne stocke
  aucune donnée métier. Les modèles ne sont pas réentraînés sur vos données.
icon: shield-keyhole
---

# Sécurité des données

_Mise à jour : 18/11/2026_

## Objet et périmètre

Albert API est le point d'accès interministériel mutualisé à des modèles d'intelligence artificielle, opéré par la DINUM sur infrastructures Outscale (SecNumCloud, tenant DINUM) et Nubo (DGFIP).

Le produit, présenté sous forme d'API, est formé de deux parties qui peuvent être utilisées indépendamment.

D'une part, **l'inférence**, c'est-à-dire les appels aux _endpoints_ de génération de texte, de complétion, d'_embeddings_, de code et de transcription audio, quel que soit le modèle appelé et quelle que soit l'infrastructure qui le porte.

D'autre part, des **fonctions de RAG** (collections, dépôt de documents, _chunking_, base vectorielle, recherche documentaire). Ces fonctions reposent, par construction, sur la persistance des documents versés par l'administration utilisatrice : elles ne relèvent pas d'un régime de non-rétention et font l'objet d'une documentation distincte. Une administration qui n'utilise que les _endpoints_ d'inférence n'active aucune de ces fonctions.

**Le périmètre de la présente note est exclusivement l'inférence.**

## Définition retenue

Est qualifié de **donnée métier** tout contenu transmis par l'administration utilisatrice ou produit pour elle : texte des requêtes (_prompts_), texte des réponses générées (_complétions_), textes soumis à vectorisation, fichiers transmis en entrée.

**Engagement :** sur le périmètre défini au point 1, aucune donnée métier n'est écrite sur un support de stockage durable, **à aucune fin** : ni supervision, ni suivi des usages, ni _monitoring_ technique, ni filtrage de contenu (_guardrails_), ni sécurité, ni amélioration ou entraînement de modèles ou du service.

La donnée métier n'existe qu'en mémoire des processus qui la traitent, pour la seule durée de traitement de la requête. Elle n'est ni journalisée, ni mise en cache persistant, ni indexée, ni tracée, ni exportée vers un tiers.

## Ce qui est effectivement conservé : des métadonnées, sans contenu

La non-rétention porte sur le contenu, non sur l'existence des appels. Le service conserve un jeu restreint de métadonnées, nécessaires à l'application des quotas, au dimensionnement de la capacité et au suivi de l'exploitation. La liste ci-dessous est exhaustive.

| Métadonnée conservée                              | Finalité                              | Durée de conservation |
| ------------------------------------------------- | ------------------------------------- | --------------------- |
| Horodatage de la requête                          | Exploitation, capacité                | 24 mois               |
| Identifiant du compte / de la clé d'API appelante | Quotas, suivi d'usage par entité      | 24 mois               |
| Nom du modèle et _endpoint_ appelé                | Capacité, pilotage de l'offre         | 24 mois               |
| Nombre de _tokens_ en entrée et en sortie         | Quotas, capacité, facturation interne | 24 mois               |
| Code de retour HTTP, latence, durée de génération | Supervision, qualité de service       | 24 mois               |
| Adresse IP source                                 | Sécurité, limitation de débit         | 24 mois               |

Aucune de ces métadonnées ne permet, seule ou par recoupement, de reconstituer le contenu d'une requête ou d'une réponse.

## Administration

**Accès des administrateurs.** L'exploitation s'effectue via un accès administrateur nominatif et tracé, transitant par un bastion et un tunnel chiffré, depuis des postes d'administration dédiés dits _Securix_, durcis par la cellule cybersécurité de la DINUM en collaboration avec l'ANSSI. Ces postes sont indispensables pour accéder aux infrastructures de production et d'administration sur Nubo et Outscale : aucun accès n'est possible depuis un poste bureautique ordinaire. Cet accès porte sur les machines et les composants d'exploitation ; il n'ouvre sur aucun magasin contenant des données métier d'inférence, puisqu'il n'en existe aucun.

**Absence de tiers.** Les modèles à poids ouverts sont hébergés et exécutés sur les infrastructures précitées. Aucun appel n'est émis vers un fournisseur de modèle externe. Hébergé sur nos serveurs, aucune donnée n'est envoyée à ces fournisseurs de modèles ni utilisée pour leur entraînement : le contenu des requêtes ne quitte jamais le périmètre Outscale SecNumCloud / Nubo (**aucune donnée n'est envoyée sur internet**).

**Environnement cloud souverain.** Les modèles et l'API bénéficient d'un environnement cloud souverain, grâce à la certification **SecNumCloud** de l'hébergeur [Outscale](https://fr.outscale.com/). Albert API garantit la sécurité de toutes les données qui entrent dans le cadre de son homologation. 

## Conséquences opérationnelles

Ce choix d'architecture est structurant et emporte des conséquences que l'administration utilisatrice doit intégrer :

* **aucune restitution a posteriori** n'est possible — ni d'une conversation, ni d'un contenu produit : la DINUM ne peut pas fournir ce qu'elle ne conserve pas ;
* **aucune analyse de contenu a posteriori** n'est possible en cas d'incident de sécurité ou de signalement d'usage abusif ; la maîtrise des usages, la modération et la journalisation applicative, si elles sont requises, relèvent de l'application appelante et de l'administration qui l'opère ;
* **la DINUM intervient en qualité de sous-traitant au sens de l'article 28 du RGPD.** L'administration utilisatrice demeure responsable de traitement : elle définit les finalités et les données transmises. La DINUM n'accède à aucune donnée à caractère personnel contenue dans les requêtes, ne les conserve pas et n'en fait aucun usage propre ;
* **aucune réutilisation** des contenus, en particulier à des fins d'entraînement, d'ajustement ou d'évaluation de modèles, n'est possible ni pratiquée.

## Données de santé

Aucune donnée de santé à caractère personnel n'est conservée par Albert API : aucun contenu de requête, aucune conversation, aucun entraînement ; les données de trace ne permettent pas de déduire d'informations sur la santé d'une personne.

En conséquence, Albert API est compatible avec le traitement de données de santé et ne nécessite pas de certification HDS (hébergeur de données de santé).

Toutefois, en tant qu'utilisateur d'Albert API, l'administration peut être dans l'obligation de recourir à un hébergeur certifié HDS et/ou de certifier son produit, notamment si elle conserve des données de santé à caractère personnel pour le compte de tiers.

## Questions fréquentes

<details>

<summary><strong>Quelles données puis-je envoyer à Albert API ?</strong></summary>

Albert API est homologué pour traiter des **données sensibles** au sens de l'article 31 de la loi SREN. Il n'est **pas** homologué pour les informations classifiées, ni pour les informations portant la mention **Diffusion Restreinte**.

Cette homologation couvre l'ensemble de l'inférence : génération de texte, embeddings, reranking, OCR et transcription.

</details>

<details>

<summary><strong>Dois-je faire une analyse d'impact (AIPD) ?</strong></summary>

L'administration qui déploie un outil utilisant Albert API est responsable de traitement : c'est à elle d'évaluer si une AIPD est nécessaire et de la réaliser, avec son DPO. La DINUM intervient comme sous-traitant (article 28 du RGPD). Un acte de sous-traitance peut être établi avec l'administration qui déploie l'outil, et un atelier technique peut être organisé pour répondre aux questions résiduelles.

Les sous-traitants ultérieurs sont :

* **Outscale** (offre qualifiée SecNumCloud, hébergement en France) : traitement des requêtes, console, métadonnées ;
* **la DGFiP** (Nubo, en France) : traitement des requêtes, sans rétention de données ;
* **Brevo** : uniquement pour l'envoi des emails d'actualité sur le produit (évolutions, mises à jour des modèles).

</details>

<details>

<summary><strong>Comment obtenir le dossier d'homologation ?</strong></summary>

La décision d'homologation est publique (voir ci-dessous). Les éléments détaillés du dossier de sécurité sont transmis sur demande au **FSSI ou RSSI de votre ministère** : demandez-lui de nous contacter.

</details>

<details>

<summary><strong>Les réponses des modèles sont-elles filtrées ou modérées ?</strong></summary>

Non. Albert API ne filtre pas les contenus et ne conserve rien qui permette une analyse a posteriori. Si votre outil s'adresse à un public qui doit être protégé (élèves, usagers), la modération et la prévention des usages abusifs relèvent de votre application.

</details>

{% hint style="success" icon="sparkles" %}
Une autre question de conformité ? Posez-la à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=Puis-je%20utiliser%20Albert%20API%20avec%20des%20donn%C3%A9es%20sensibles%20%3F).
{% endhint %}

## Vérifiabilité

Les affirmations de cette note sont vérifiables par l'administration utilisatrice. La DINUM s'engage à fournir sur demande :

1. **le code source de la passerelle**, publié et auditable en permanence : [https://github.com/etalab-ia/OpenGateLLM](https://github.com/etalab-ia/OpenGateLLM).
2. **les éléments du dossier de sécurité** relatifs à l'hébergement et à l'homologation : [https://ia.numerique.gouv.fr/outils-ia/albert-api/infrastructure-securisee/](https://ia.numerique.gouv.fr/outils-ia/albert-api/infrastructure-securisee/). Sont notamment disponibles sur cette page :
   * la [décision d'homologation d'Albert API](https://ia.numerique.gouv.fr/documents/11/20250828_DINUM_INT_AlbertAPI_Decision-Homologation_vDEF-1.pdf) (PDF) ;
   * la [certification SecNumCloud](https://fr.outscale.com/nos-certifications/) de l'hébergeur Outscale ;
   * la [note sur l'absence de rétention des données métier sur le chemin d'inférence](https://ia.numerique.gouv.fr/documents/33/0-albert-api--absence-de-retention-des-donnees-metier-sur-le-chemin-dinference.pdf);
   * les [modalités d'utilisation d'Albert API](https://ia.numerique.gouv.fr/documents/12/MU_albert_api.pdf).
3. **un atelier technique** avec l'équipe Albert API, pour instruire les questions résiduelles d'une analyse d'impact relative à la protection des données.

***

## Annexes

### Annexe 1 : flux de données sur le chemin d'inférence pure

![image.png](https://docs.numerique.gouv.fr/media/39a3bba6-80ad-4760-a153-a81596784222/attachments/67db652b-d86b-4d4e-a520-cf46d66eb4d4.png)

_Les flux en trait plein transportent de la donnée métier ; ils sont éphémères. Les flux en pointillés transportent exclusivement des métadonnées et sont les seuls à alimenter un stockage durable._

### Annexe 2 : traitement du contenu, composant par composant

| Composant                                           | Rôle                                                                           | Voit le contenu                                                     | Écrit le contenu                                                                                                                      |
| --------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| _Reverse proxy_ (nginx)                             | Terminaison TLS, routage                                                       | En transit                                                          | Non. Journalisation des corps de requête désactivée. Mise en tampon transitoire sur disque détruit à la fin de la requête             |
| API Albert (OpenGateLLM / FastAPI)                  | Authentification, quotas, routage vers les modèles                             | Oui, en mémoire                                                     | Non                                                                                                                                   |
| Base de données relationnelle (PostgreSQL)          | Comptes, clés d'API, quotas, compteurs                                         | Non                                                                 | Non                                                                                                                                   |
| Cache technique (Redis)                             | Sessions, compteurs de limitation de débit                                     | Non                                                                 | Non                                                                                                                                   |
| Moteurs d'inférence (vLLM)                          | Exécution des modèles                                                          | Oui, en mémoire vive et mémoire GPU                                 | Non. Journalisation des requêtes désactivée ; _KV-Cache_ en mémoire GPU, non persisté, détruit à l'arrêt du processus (voir Annexe 3) |
| Base vectorielle (Elasticsearch)                    | RAG uniquement                                                                 | Non sollicitée sur le périmètre inférence                           | Sans objet                                                                                                                            |
| Collecte et agrégation de journaux (Promtail, Loki) | Journaux applicatifs et système                                                | Non. Les journaux collectés sont dépourvus de contenu métier        | Non                                                                                                                                   |
| Métrologie (Prometheus, Grafana, Node Exporter)     | Séries temporelles numériques                                                  | Non                                                                 | Non                                                                                                                                   |
| Observabilité LLM (Langfuse)                        | Suivi des appels, explicitement configuré pour ignorer le contenu des requêtes | Non                                                                 | Non                                                                                                                                   |
| Sondes de disponibilité (Gatus)                     | Tests synthétiques                                                             | Requêtes de test générées par le service, sans donnée d'utilisateur | Sans objet                                                                                                                            |
| Restitution statistique (Metabase)                  | Tableaux de bord d'usage                                                       | Non. Agrégats de métadonnées uniquement                             | Non                                                                                                                                   |

### Annexe 3 : Le cas particulier du _KV-Cache_

\
**Mécanisme.** Pour générer un texte, un modèle calcule pour chaque _token_ du contexte des représentations intermédiaires (clés et valeurs) qu'il doit conserver le temps de la génération, faute de quoi il les recalculerait à chaque _token_ produit. vLLM réserve à cet effet, au démarrage du processus, un espace fixe de mémoire GPU découpé en blocs. Ces blocs contiennent des tenseurs numériques, non le texte lui-même.

**Durée de rétention.** Les blocs alloués à une requête sont libérés dès la fin de celle-ci. Une optimisation standard, la mise en cache de préfixes (_prefix caching_), conserve toutefois dans l'espace GPU les blocs correspondant aux préfixes déjà calculés, afin de les réutiliser si une requête ultérieure présente **exactement** le même préfixe (cas typique : le _prompt_ système d'une application, identique à chaque appel). Ces blocs sont évincés au fil de la charge selon une politique du moins récemment utilisé. Leur durée de vie n'est donc pas déterministe : elle est bornée par la pression sur la mémoire GPU et, en tout état de cause, par la durée de vie du processus. Un redémarrage du moteur détruit intégralement l'espace.

**Propriétés de sécurité.** Ces blocs résident exclusivement en mémoire GPU. Ils ne sont jamais écrits sur disque, jamais sauvegardés, jamais répliqués, jamais exportés. Ils ne sont ni lisibles ni adressables depuis l'API : aucun appel ne permet d'en obtenir le contenu. Une réutilisation ne se produit que si le préfixe soumis est strictement identique, c'est-à-dire si l'appelant possède déjà le contenu concerné.
