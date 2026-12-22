---
icon: key
---

# Clés API

Albert API utilise un système de clé pour authentifier vos requêtes. Ces clés sont des **Bearer** tokens, une chaîne de caractères alphanumérique unique et secrète commençant par `sk-`. **Ces clés d'API doivent être stockées en lieu sécurisé et ne doivent jamais être divulguées.**

### Création d'une clé

Vous pouvez créer des clés d'API de 2 manières, par API ou sur le Playground.

{% tabs %}
{% tab title="Playground" icon="globe-pointer" %}
Connectez-vous sur le [playground](https://albert.playground.etalab.gouv.fr/), rendez-vous dans la page _API Keys_ et cliquez sur le bouton _Create key_.

<figure><img src="../.gitbook/assets/screenshots/playground-api-keys.png" alt=""><figcaption></figcaption></figure>

**Attention, la clé est affichée intégralement une seule fois à la création.** Vous devez la copier dans un endroit sécurisé.
{% endtab %}

{% tab title="API" icon="square-terminal" %}
Vous pouvez créer une clé d'API en appelant le endpoint POST `/v1/keys`. **Attention, vous devez disposer d'une clé API existante pour créer une nouvelle clé.** Cette méthode de création est utilisée pour renouveler des clés de manière automatique. Si vous ne disposez pas d'une clé API existante, vous pouvez en créer une sur le Playground.

Remplacez `$ALBERT_API_KEY` par une clé non expirée dans la commande ci-dessous.

```
curl -X POST "https://albert.api.etalab.gouv.fr/v1/keys" \
  -H "Authorization: Bearer $ALBERT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "my-new-key", "expires": null}'
```

Pour en savoir plus sur les endpoints `/v1/keys`, consultez l'API Reference [ici](https://guides.ia.numerique.gouv.fr/albert-api/api-reference/liste-des-endpoint/keys).
{% endtab %}
{% endtabs %}

### Expiration des clés

**Toutes les clés API ont une date d'expiration de maximum 1 an à compter de la date de création.** Vous pouvez configurer une clé avec une date d'expiration inférieure à 1 an lors de la création. Il est en revanche impossible d'obtenir une clé sans expiration pour des raisons de sécurité. Sur le Playground, une clé créée sans date d'expiration expire au bout d'un an.

Pensez à noter la date d'expiration de vos clés en production et à les renouveler avant l'échéance (vous pouvez automatiser ce renouvellement avec `POST /v1/keys`).

Clé perdue, clé divulguée, départ d'un agent : voir [Connexion et compte](connexion-et-compte.md#gerer-son-compte-dans-la-duree).

### Consulter ses clés

{% tabs %}
{% tab title="Playground" icon="globe-pointer" %}
Vous pouvez consulter vos clés sur la page _API Keys_ du [Playground](https://albert.playground.etalab.gouv.fr/).
{% endtab %}

{% tab title="API" icon="square-terminal" %}
Vous pouvez consulter vos clés en appelant le endpoint GET `/v1/keys`.

Remplacez `$ALBERT_API_KEY` par une clé non expirée dans la commande ci-dessous.

```
curl -X GET "https://albert.api.etalab.gouv.fr/v1/keys" \
  -H "Authorization: Bearer $ALBERT_API_KEY"
```

Vous pouvez également récupérer le détail d'une clé en appelant le endpoint GET `/v1/keys/{key}`.

```
curl -X GET "https://albert.api.etalab.gouv.fr/v1/keys/{key}" \
  -H "Authorization: Bearer $ALBERT_API_KEY"
```

Remplacez `{key}` par l'identifiant de la clé que vous souhaitez récupérer.

Pour en savoir plus sur les endpoints `/v1/keys`, consultez l'API Reference [ici](https://guides.ia.numerique.gouv.fr/albert-api/api-reference/liste-des-endpoint/keys).
{% endtab %}
{% endtabs %}

## Révoquer une clé

{% tabs %}
{% tab title="Playground" icon="globe-pointer" %}
Vous pouvez révoquer une clé sur la page _API Keys_ du [Playground](https://albert.playground.etalab.gouv.fr/) en cliquant sur le bouton _Delete_ de la clé que vous souhaitez révoquer.<br>

<figure><img src="../.gitbook/assets/screenshots/playground-api-keys.png" alt=""><figcaption></figcaption></figure>

**Attention, cette action est irréversible.** Une fois une clé révoquée, elle ne peut plus être utilisée.
{% endtab %}

{% tab title="API" icon="square-terminal" %}
Vous pouvez révoquer une clé en appelant le endpoint DELETE `/v1/keys/{key}`.

```
curl -X DELETE "https://albert.api.etalab.gouv.fr/v1/keys/{key}" \
  -H "Authorization: Bearer $ALBERT_API_KEY"
```

Remplacez `{key}` par l'identifiant de la clé que vous souhaitez révoquer et `$ALBERT_API_KEY` par une clé non expirée dans la commande ci-dessous.

**Attention, cette action est irréversible.** Une fois une clé révoquée, elle ne peut plus être utilisée.

Pour en savoir plus sur les endpoints `/v1/keys`, consultez l'API Reference [ici](https://guides.ia.numerique.gouv.fr/albert-api/api-reference/liste-des-endpoint/keys).
{% endtab %}
{% endtabs %}

### Limites de consommation

Toutes vos clés d'API partagent les mêmes limites de consommation. En effet, ces limites sont appliquées au niveau de votre compte : si une application consomme tout votre quota, vos autres clés sont bloquées aussi. Pour en savoir plus sur les limites de consommation, consultez la section [Quotas & limites](quotas.md).
