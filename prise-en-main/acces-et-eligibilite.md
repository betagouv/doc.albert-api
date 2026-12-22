---
description: Qui peut utiliser Albert API, et pour quoi faire.
icon: id-card
---

# Accès et éligibilité

{% hint style="warning" icon="robot" %}
**Albert API est une API pour les développeurs, pas un assistant conversationnel.** Elle sert à brancher des modèles d'IA dans une application ou un script. Le [playground](https://albert.playground.etalab.gouv.fr/) sert uniquement à créer des clés et à tester les modèles.

* Vous cherchez un assistant de type « ChatGPT » pour votre travail quotidien ? Utilisez l'[Assistant IA de l'État](https://assistant.numerique.gouv.fr/).
* Vous voulez transcrire une réunion ? Utilisez [Transcripts](https://transcripts.numerique.gouv.fr/).

Ces outils sont portés par d'autres équipes : l'adresse de support d'Albert API ne peut pas répondre à leur sujet.
{% endhint %}

## Qui peut utiliser Albert API ?

Albert API est **gratuit et en libre-service** pour les agents des **administrations de l'État et des organismes placés sous sa tutelle** (y compris en co-tutelle). Vous n'avez pas besoin de notre validation pour commencer : connectez-vous avec ProConnect et créez une clé (voir [Démarrage rapide](quickstart.md)).

| Vous êtes…                                                        | Accès                                                                                                                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Agent d'une administration de l'État ou d'un opérateur sous tutelle | ✅ Oui, avec votre **adresse professionnelle** via ProConnect.                                                                                                 |
| Collectivité territoriale (commune, département, région, EPCI…)   | ❌ Non. Consultez l'[offre pour les collectivités](https://alliance.numerique.gouv.fr/collectivit%C3%A9s-territoriales/). Exception : les structures en co-tutelle de l'État (voir ci-dessous). |
| Association chargée d'une mission de service public               | ❌ En principe non, sauf co-tutelle de l'État (voir ci-dessous).                                                                                               |
| Entreprise, prestataire ou éditeur                                | ⚠️ Uniquement pour intégrer Albert API dans un service destiné à une administration éligible. Voir [Entreprises : se connecter à Albert API](../guides/entreprises-se-connecter-a-albert-api.md). |
| Étudiant, élève, particulier                                      | ❌ Pas de compte. Un enseignant peut en revanche construire un outil pour ses élèves (voir ci-dessous).                                                         |
| Service public d'un autre pays                                    | ❌ Non. Le code source est ouvert : [OpenGateLLM](https://github.com/etalab-ia/OpenGateLLM).                                                                    |

{% hint style="info" %}
Albert API est réservé à un **usage professionnel**. Les adresses personnelles (Gmail, Outlook…) ne sont pas acceptées.
{% endhint %}

## « Your account is not authorized » : que faire ?

Si le playground affiche que votre accès est refusé après la connexion ProConnect :

1. **Vérifiez l'adresse utilisée.** L'éligibilité est déterminée par ProConnect à partir de votre adresse professionnelle, pas par Albert API. Pour changer de compte, cliquez sur _Logout_ puis reconnectez-vous.
2. **Si vous êtes bien éligible mais toujours bloqué**, votre organisme n'est peut-être pas encore référencé. Faites une demande d'accès aux produits de la DINUM sur [DataPass](https://datapass.api.gouv.fr/formulaires/produits_dinum/demande/nouveau), en joignant tout élément qui établit votre lien avec l'État (loi, décret, statuts, convention constitutive…). Les demandes sont traitées dans l'ordre d'arrivée.
3. **Si vous n'êtes pas dans les cas éligibles**, l'accès ne peut pas être ouvert.

Pour les autres problèmes de connexion (bouton ProConnect absent, code de vérification non reçu, navigateur…), voir [Connexion et compte](../compte-and-usage/connexion-et-compte.md).

## Comment savoir si je relève de l'État ?

Le lien avec l'État est défini dans les textes qui encadrent votre organisme (loi, décret, arrêté, convention constitutive, statuts). La tutelle n'a pas besoin d'être exclusive : une **co-tutelle de l'État suffit**. En cas de doute, rapprochez-vous de votre service juridique.

## Élèves et étudiants

Les élèves et étudiants ne peuvent pas avoir de compte Albert API. En revanche, **un enseignant ou un agent peut construire un outil pédagogique qui utilise Albert API** et le mettre à disposition de ses élèves :

* la clé reste côté serveur, dans l'outil, et n'est jamais confiée aux élèves ;
* les élèves n'accèdent pas directement aux modèles : ils passent par l'outil, qui encadre l'usage ;
* les modèles ne sont pas modérés par Albert API. Le filtrage des contenus et la prévention des usages abusifs relèvent de l'outil et de l'administration qui le déploie.

## Administrations partenaires

Certaines administrations **cofinancent l'infrastructure** d'Albert API. Elles ont accès au niveau Production, à des modèles réservés et à un accompagnement (voir [Quotas et limites](../compte-and-usage/quotas.md#niveaux-dacces-tiers)).

Pour savoir si votre organisme est partenaire, **rapprochez-vous de votre DSI ou de votre ministère de tutelle**. Dans l'enseignement supérieur et la recherche, le partenariat se décide établissement par établissement.

{% hint style="success" icon="sparkles" %}
**Votre cas n'est pas listé ?** Posez la question à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=Mon%20organisme%20est-il%20%C3%A9ligible%20%C3%A0%20Albert%20API%20%3F). Si le doute persiste, écrivez-nous à [albert.api@numerique.gouv.fr](mailto:albert.api@numerique.gouv.fr?subject=Question%20d%27%C3%A9ligibilit%C3%A9%20Albert%20API) en précisant votre organisme et son lien avec l'État.
{% endhint %}
