---
description: Se connecter avec ProConnect, gérer son compte et ses clés au fil du temps.
icon: user-gear
---

# Connexion et compte

Depuis le 31 août 2026, la connexion au [playground](https://albert.playground.etalab.gouv.fr/) se fait **uniquement avec ProConnect**. Votre compte Albert API est créé automatiquement lors de votre première connexion.

{% hint style="info" %}
L'ancien identifiant et mot de passe Albert API ne servent plus. Le mot de passe demandé est celui de votre **fournisseur d'identité** (votre messagerie professionnelle, votre académie, etc.), pas celui d'Albert API.
{% endhint %}

## Problèmes de connexion

<details>

<summary><strong>« Your account is not authorized » / accès refusé</strong></summary>

Votre adresse n'est pas reconnue comme appartenant à une administration éligible. Voir [Accès et éligibilité](../prise-en-main/acces-et-eligibilite.md#your-account-is-not-authorized-que-faire).

</details>

<details>

<summary><strong>Le bouton ProConnect n'apparaît pas, ou la page semble ancienne</strong></summary>

Votre navigateur affiche une version en cache du playground. Rechargez la page sans le cache (`Ctrl+F5`, ou `Cmd+Shift+R` sur Mac) ou ouvrez-la en navigation privée.

</details>

<details>

<summary><strong>Je ne reçois pas le code de vérification / je bloque à l'étape d'authentification</strong></summary>

Cette étape est gérée par votre **fournisseur d'identité** (ProConnect ou celui de votre ministère, académie, université…), pas par Albert API. Nous ne pouvons pas intervenir : contactez le support de votre fournisseur d'identité ou votre DSI.

</details>

<details>

<summary><strong>Erreur sur le playground (page blanche, « removeChild », message d'erreur)</strong></summary>

* Mettez votre navigateur à jour, ou essayez-en un autre.
* Désactivez les extensions de traduction automatique : elles provoquent l'erreur « removeChild ».
* Essayez en navigation privée.

</details>

<details>

<summary><strong>Je ne retrouve plus mes clés après le passage à ProConnect</strong></summary>

ProConnect transmet parfois une adresse différente de celle que vous utilisiez auparavant (alias, adresse académique, nouveau domaine). Un nouveau compte vide a alors été créé. Écrivez-nous en indiquant **l'ancienne et la nouvelle adresse** pour que nous rattachions vos clés.

</details>

## Gérer son compte dans la durée

<details>

<summary><strong>Compte nominatif ou compte de service ?</strong></summary>

Privilégiez un **compte nominatif**, y compris en production, pour des raisons de traçabilité.

Si vous avez besoin d'un compte de service (application en production, équipe), créez une adresse fonctionnelle et connectez-vous avec elle via ProConnect. Cela n'est possible que si **votre fournisseur d'identité autorise ce type d'adresse** : certaines fédérations d'identité (notamment dans l'enseignement supérieur et l'Éducation nationale) refusent les comptes non nominatifs. Dans ce cas, utilisez un compte nominatif.

Une fonctionnalité de clés rattachées à un projet plutôt qu'à une personne est en préparation : suivez le [changelog](../ressources/changelog.md).

</details>

<details>

<summary><strong>Une clé pour plusieurs applications ou plusieurs personnes ?</strong></summary>

Toutes les clés d'un compte **partagent les mêmes quotas** (voir [Quotas et limites](quotas.md)). Si un collègue ou un script consomme beaucoup avec une de vos clés, toutes vos autres clés seront bloquées en même temps.

* Créez une clé par application et par environnement, avec un nom explicite : vous pourrez en révoquer une sans casser les autres.
* Pour une application en production, utilisez si possible un compte distinct de votre compte de développement.
* Pour qu'un collègue développe, il crée son propre compte plutôt que d'utiliser votre clé.

</details>

<details>

<summary><strong>Je change de poste, de ministère ou je quitte l'administration</strong></summary>

Votre compte est lié à votre adresse professionnelle. Si elle change, un nouveau compte sera créé à votre prochaine connexion. Si elle est désactivée, vous ne pourrez plus vous connecter.

Vos clés, elles, **restent actives jusqu'à leur date d'expiration**, sauf révocation. Avant de partir :

1. faites créer de nouvelles clés par la personne ou le compte qui reprend vos applications ;
2. remplacez les clés dans les applications ;
3. révoquez vos anciennes clés.

</details>

<details>

<summary><strong>J'ai perdu ma clé</strong></summary>

Une clé n'est affichée qu'une seule fois, à sa création : nous ne pouvons pas la retrouver. Créez-en une nouvelle sur la page _API Keys_ du playground et révoquez l'ancienne (voir [Clefs API](api-keys.md)).

</details>

<details>

<summary><strong>Ma clé a fuité (dépôt Git public, capture d'écran, hébergeur compromis…)</strong></summary>

1. **Révoquez-la immédiatement** sur la page _API Keys_ du playground.
2. Créez une nouvelle clé et stockez-la dans une variable d'environnement ou un gestionnaire de secrets.
3. Si vous ne pouvez pas vous connecter, écrivez-nous en indiquant **le nom de la clé** (jamais la clé elle-même).

Lorsque nous apprenons qu'une clé a été exposée, nous pouvons la révoquer d'office et prévenir son titulaire.

</details>

{% hint style="success" icon="sparkles" %}
**Votre problème n'est pas listé ?** Décrivez-le à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=Je%20n%27arrive%20pas%20%C3%A0%20me%20connecter%20au%20playground%20Albert%20API). Sinon, voir la page [Support](../ressources/support.md).
{% endhint %}
