# Table of contents

## Prise en main

* [Qu'est-ce qu'Albert API ?](README.md)
* [Accès et éligibilité](prise-en-main/acces-et-eligibilite.md)
* [Démarrage rapide](prise-en-main/quickstart.md)

## API REFERENCE

* [Liste des Endpoint](api-reference/liste-des-endpoint/README.md)
  * ```yaml
    props:
      models: true
      downloadLink: true
    type: builtin:openapi
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: albert-api
    ```

## Modèles

* [Modèles disponibles](modeles/available-models.md)
* [Types de modèles](modeles/model-types.md)

## Guides

* [Chat completions](guides/chat-completions.md)
* [Modèles (liste)](guides/models.md)
* [Streaming](guides/streaming.md)
* [Function calling & outils](guides/function-calling.md)
* [Embeddings](guides/embeddings.md)
* [Transcription audio](guides/audio-transcription.md)
* [OCR - Reconnaissance Optique de Caractères](guides/ocr.md "OCR")
* [RAG - Génération Augmentée par Récupération](guides/rag.md "RAG")
* [Reranking](guides/reranking.md)
* [Coder avec Albert API](guides/code.md)
* [Entreprises : se connecter à Albert API](guides/entreprises-se-connecter-a-albert-api.md)

## Compte & usage

* [Connexion et compte](compte-and-usage/connexion-et-compte.md)
* [Clefs API](compte-and-usage/api-keys.md)
* [Quotas et limites](compte-and-usage/quotas.md)
* [Usage et facturation](compte-and-usage/usage.md)

## Ressources

* [Sécurité des données](ressources/security.md)
* [Foire aux questions (FAQ)](ressources/faq.md)
* [Support](ressources/support.md)
* [Changelog](ressources/changelog.md)
