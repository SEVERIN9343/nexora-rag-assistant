# Architecture technique — NEXORA V1

## Présentation

NEXORA est un prototype d'assistant documentaire
intelligent reposant sur une architecture RAG
(Retrieval-Augmented Generation).

## Stack technique

- n8n : orchestration des workflows.
- JavaScript : traitement des données et contrôle
  des accès.
- Google Drive : stockage documentaire.
- Google Sheets : catalogue, utilisateurs,
  autorisations et registre d'indexation.
- Qdrant : stockage et recherche vectorielle.
- OpenAI : embeddings et génération des réponses.
- Docker : environnement de développement local.

## Architecture globale

[Consulter le schéma](../assets/architecture/architecture-globale.md)

## NEXORA 01 — Indexation

Extraction des PDF, association des métadonnées,
contrôle anti-doublons par empreinte MD5 et signature
documentaire, génération des embeddings et insertion
dans Qdrant.

[Flux d'indexation](../assets/architecture/flux-indexation.md)

## NEXORA 02 — Moteur RAG

Recherche vectorielle filtrée par les identifiants
documentaires autorisés, construction du contexte,
génération avec GPT-5-mini et normalisation de la
réponse JSON.

## NEXORA 03 — Interface de discussion

Identification simulée, vérification du statut
utilisateur, contrôle des autorisations nominatives
et transmission des documents autorisés au moteur RAG.

[Flux de traitement RAG](../assets/architecture/flux-requete-rag.md)

## Modularité

La séparation en trois workflows facilite la
maintenance, les tests et les évolutions futures.

## Périmètre V1

Prototype fonctionnel en environnement local.
L'authentification réelle et le déploiement en
production sont hors périmètre.
