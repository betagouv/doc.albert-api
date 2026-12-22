---
icon: messages-question
---

# Support

Nous mettons à votre disposition différents canaux pour partager vos expériences, nous signaler vos problèmes ou encore apporter une contribution au projet.

{% hint style="success" icon="sparkles" %}
**Avant d'écrire, posez votre question à l'[assistant IA de cette documentation](https://guides.ia.numerique.gouv.fr/albert-api?ask=).** Il répond immédiatement à la plupart des questions sur l'accès, les quotas, les modèles et les erreurs. L'équipe est petite : les emails peuvent prendre plusieurs jours.
{% endhint %}

{% hint style="info" %}
Cette page concerne **Albert API** uniquement. Pour [L'Assistant](https://assistant.numerique.gouv.fr/), écrivez à [support-assistant@numerique.gouv.fr](mailto:support-assistant@numerique.gouv.fr). Pour [Transcripts](https://transcripts.numerique.gouv.fr/), utilisez les contacts indiqués sur le service.
{% endhint %}

<table data-card-size="large" data-view="cards"><thead><tr><th align="center"></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center"><h4>Tchap</h4></td><td>Rejoignez la communauté Albert API.</td><td><a href="../.gitbook/assets/icons/tchap.svg">tchap.svg</a></td><td><a href="https://tchap.gouv.fr/#/room/#albert:agent.dinum.tchap.gouv.fr">https://tchap.gouv.fr/#/room/#albert:agent.dinum.tchap.gouv.fr</a></td></tr><tr><td align="center"><h4>Email</h4></td><td>Écrivez-nous !</td><td><a href="../.gitbook/assets/icons/at.svg">at.svg</a></td><td><a href="mailto:albert.api@numerique.gouv.fr">mailto:albert.api@numerique.gouv.fr</a></td></tr><tr><td align="center"><h4>YouCanBookMe</h4></td><td>Prenez rendez-vous pour nos permanences (office hours). </td><td><a href="../.gitbook/assets/icons/calendar-days.svg">calendar-days.svg</a></td><td><a href="https://albertapi.youcanbookme.com/">https://albertapi.youcanbookme.com/</a></td></tr><tr><td align="center"><h4>Github</h4></td><td>Contribuez à Albert API.</td><td><a href="../.gitbook/assets/icons/github.svg">github.svg</a></td><td><a href="https://github.com/etalab-ia/OpenGateLLM">https://github.com/etalab-ia/OpenGateLLM</a></td></tr></tbody></table>

## Ressources techniques

<table data-card-size="large" data-view="cards"><thead><tr><th align="center"></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center"><h4>API reference</h4></td><td>L'API reference documente le comportement de chaque endpoint.</td><td><a href="../.gitbook/assets/icons/book-open.svg">book-open.svg</a></td><td><a href="../api-reference/liste-des-endpoint/">liste-des-endpoint</a></td></tr><tr><td align="center"><h4>Statuts</h4></td><td>Suivez le statut l'API en live. </td><td><a href="../.gitbook/assets/icons/heart-pulse.svg">heart-pulse.svg</a></td><td><a href="https://ia.numerique.gouv.fr/outils-ia/albert-api/statuts-de-lapi/">https://ia.numerique.gouv.fr/outils-ia/albert-api/statuts-de-lapi/</a></td></tr></tbody></table>

## Être informé des changements

Les annonces importantes (retrait d'un modèle, changement de conditions) sont envoyées par email aux titulaires d'un compte et publiées dans le [changelog](changelog.md). Les échanges entre utilisateurs ont lieu sur Tchap.

## Écrire une demande utile

Pour une **demande de quotas**, suivez [Demander plus de quotas](../compte-and-usage/quotas.md#demander-plus-de-quotas) et indiquez l'adresse du compte, le projet, les modèles et les volumes estimés.

Pour une **question d'accès**, indiquez votre organisme, son lien avec l'État et l'adresse utilisée pour vous connecter.

Ne nous envoyez **jamais votre clé API** ni un mot de passe : le nom de la clé suffit.

## Signaler un problème

Merci de nous signaler tout problème que vous rencontrez sur Tchap ou sur Github dans la section issue.<br>

**Bonnes pratiques pour un signalement utile :**

* fenêtre horaire et fuseau ;
* `request_id` ou extraits de **logs** sans secrets (tracez un hash de jeton, pas la clé complète) ;
* code HTTP, extrait JSON d’erreur (`detail`) ;
* modèle et endpoint concernés ;
* reproductibilité minimale (curl anonymisé).
