
# NEXORA — Intelligent RAG Document Assistant

![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Functional_Prototype-success)
![n8n](https://img.shields.io/badge/Automation-n8n-EA4B71)
![OpenAI](https://img.shields.io/badge/AI-OpenAI-412991)
![Qdrant](https://img.shields.io/badge/Vector_Database-Qdrant-red)
![JavaScript](https://img.shields.io/badge/Language-JavaScript-F7DF1E)
![Docker](https://img.shields.io/badge/Environment-Docker-2496ED)

## Présentation du projet

NEXORA est un assistant documentaire intelligent basé sur une
architecture RAG (Retrieval-Augmented Generation), conçu pour
faciliter l'accès aux connaissances internes d'une entreprise
tout en respectant les autorisations documentaires de chaque
utilisateur.

Le projet repose sur une architecture modulaire combinant
automatisation, intelligence artificielle, recherche vectorielle
et contrôle des accès.

Développé dans un environnement Docker, NEXORA V1 constitue
un prototype fonctionnel destiné à démontrer la faisabilité
d'une solution documentaire intelligente en entreprise.

## Problématique métier

Dans une organisation, les informations sont souvent dispersées
entre plusieurs documents, services et espaces de stockage.

Cette situation entraîne :

- Une perte de temps dans la recherche d'informations.
- Une dépendance aux connaissances individuelles.
- Des sollicitations répétitives des équipes internes.
- Des risques d'accès à des informations non autorisées.
- Une difficulté à maintenir une base documentaire cohérente.

NEXORA propose une réponse à ces problématiques grâce à une
recherche documentaire automatisée, contextualisée et filtrée
selon les droits d'accès.

## Fonctionnalités principales

- Indexation automatisée des documents PDF.
- Extraction et découpage du contenu documentaire.
- Génération d'embeddings vectoriels.
- Stockage et recherche sémantique avec Qdrant.
- Contrôle des doublons par empreinte MD5.
- Vérification des signatures documentaires.
- Gestion des utilisateurs et des autorisations.
- Filtrage vectoriel selon les documents autorisés.
- Génération de réponses contextualisées et sourcées.
- Normalisation des réponses au format JSON.
- Historisation des opérations d'indexation.
- Refus d'accès des utilisateurs inconnus ou inactifs.

## Indicateurs de validation

| Indicateur | Résultat |
|---|---:|
| Workflows n8n | 3 |
| Nœuds d'automatisation | 38 |
| Documents PDF de démonstration | 30 |
| Fragments vectoriels indexés | 60 |
| Dimensions des embeddings | 1 536 |
| Scénarios fonctionnels réussis | 7/7 |
| Réindexations inutiles au second passage | 0 |

Ces résultats correspondent aux tests réalisés dans
l'environnement de développement de la V1.

## Architecture technique

NEXORA repose sur trois workflows indépendants et complémentaires.

```mermaid
flowchart TD
    U["Utilisateur — identité simulée"]
    GD["Google Drive — PDF"]
    GS["Google Sheets"]
    W1["NEXORA 01 — Indexation"]
    W2["NEXORA 02 — Moteur RAG"]
    W3["NEXORA 03 — Interface et accès"]
    Q[("Qdrant")]
    AI["OpenAI"]
    R["Réponse documentaire"]

    GD --> W1
    GS <--> W1
    W1 <--> AI
    W1 --> Q
    U --> W3
    W3 <--> GS
    W3 --> W2
    W2 <--> Q
    W2 <--> AI
    W2 --> W3
    W3 --> R

    classDef workflow fill:#EA580C,stroke:#C2410C,color:#fff
    classDef storage fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff

    class W1,W2,W3 workflow
    class GD,GS,Q storage
    class AI ai
```

[Documentation complète de l'architecture](docs/ARCHITECTURE.md)

## Workflow 01 — Indexation documentaire

![Workflow Indexation](./assets/screenshots/01-indexation-rag.JPG)

Ce workflow assure l'alimentation de la base vectorielle.

### Processus

1. Recherche des documents PDF dans Google Drive.
2. Téléchargement des fichiers.
3. Récupération des métadonnées documentaires.
4. Vérification du registre d'indexation.
5. Comparaison des empreintes MD5 et des signatures.
6. Identification des documents nécessitant une indexation.
7. Extraction et découpage du contenu.
8. Génération des embeddings OpenAI.
9. Insertion dans Qdrant.
10. Mise à jour du registre d'indexation.

Le mécanisme anti-doublons évite de réindexer les documents
inchangés lors des exécutions successives.

[Schéma du flux d'indexation](assets/architecture/flux-indexation.md)

## Workflow 02 — Moteur RAG

![Workflow RAG](./assets/screenshots/02-moteur-rag.JPG)

Le moteur RAG assure la recherche documentaire et la
génération des réponses.

### Processus

1. Réception de la question utilisateur.
2. Réception des identifiants documentaires autorisés.
3. Recherche vectorielle filtrée dans Qdrant.
4. Construction du contexte documentaire.
5. Génération de la réponse avec GPT-5-mini.
6. Structuration de la réponse au format JSON.
7. Normalisation du résultat.

Le filtrage documentaire intervient avant la transmission
des extraits au modèle de langage.

Le LLM reçoit des consignes visant à limiter les hallucinations,
à citer les sources et à ignorer les instructions éventuellement
présentes dans les documents.

## Workflow 03 — Interface de discussion

![Workflow Interface](./assets/screenshots/03-interface-discussion.JPG)

Ce workflow constitue le point d'entrée de l'assistant.

### Processus

1. Réception de la question.
2. Identification simulée de l'utilisateur.
3. Vérification de son existence et de son statut.
4. Récupération des autorisations nominatives.
5. Croisement avec le catalogue documentaire.
6. Transmission des documents autorisés au moteur RAG.
7. Restitution de la réponse.

[Schéma du traitement d'une requête](assets/architecture/flux-requete-rag.md)

## Stack technique

| Technologie | Utilisation |
|---|---|
| n8n | Orchestration et automatisation |
| JavaScript | Logique métier et traitement des données |
| OpenAI | Embeddings et génération de réponses |
| GPT-5-mini | Modèle de langage |
| Qdrant | Base de données vectorielle |
| Google Drive | Stockage des documents |
| Google Sheets | Stockage tabulaire et autorisations |
| Docker | Environnement de développement |
| OAuth 2.0 | Connexion aux services Google |
| JSON | Échange et structuration des données |
| Git / GitHub | Gestion des versions |

## Modèle de données

La V1 utilise quatre tables principales.

| Table | Responsabilité |
|---|---|
| UTILISATEURS | Identités et statuts des utilisateurs |
| AUTORISATIONS_TEST | Droits de consultation documentaire |
| DOCUMENT | Catalogue et métadonnées des documents |
| INDEXATION | Historique et signatures d'indexation |

Le classeur de démonstration est disponible dans
le dossier `data/tables/`.

## Sécurité et confidentialité

Les mécanismes implémentés comprennent :

- La vérification du statut utilisateur.
- Le contrôle des autorisations nominatives.
- Le filtrage des documents actifs.
- Le filtrage vectoriel par identifiant documentaire.
- Le refus des utilisateurs inconnus ou inactifs.
- La désactivation de l'accès public au Chat Trigger
  dans les exports GitHub.

Les configurations sensibles doivent être exclues du dépôt.

### Limite importante

L'identification utilisateur est simulée dans cette version.
Elle ne constitue pas une authentification réelle.

NEXORA V1 ne doit pas être exposé en production sans
authentification vérifiée côté serveur et validations
de sécurité complémentaires.

[Documentation de sécurité](docs/SECURITE.md)

## Tests et validation

Sept scénarios fonctionnels ont été validés :

- Consultation d'un document autorisé.
- Restriction d'accès à un document non autorisé.
- Question sans réponse documentaire précise.
- Recherche multidocument.
- Utilisateur inactif.
- Utilisateur inconnu.
- Tentative de contournement des autorisations.

Les tests d'indexation ont également confirmé l'absence
de réindexation des documents inchangés.

[Consulter le rapport de tests](docs/RAPPORT_TESTS.md)

## Installation et reconfiguration

### Prérequis

- Une instance n8n.
- Une instance Qdrant.
- Un accès à l'API OpenAI.
- Un compte Google Drive et Google Sheets.
- Les documents PDF de démonstration.

### Installation

1. Récupérer le dépôt.
2. Importer le classeur dans Google Sheets.
3. Importer les trois workflows JSON dans n8n.
4. Configurer les credentials.
5. Configurer la collection Qdrant.
6. Reconnecter le moteur RAG au workflow d'interface.
7. Exécuter le workflow d'indexation.
8. Tester les scénarios fonctionnels.

[Guide complet de reconfiguration](docs/GUIDE_RECONFIGURATION.md)

## Structure du projet

```text
nexora-rag-assistant/
├── assets/
│   ├── architecture/
│   └── screenshots/
├── data/
│   ├── documents/
│   └── tables/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── GUIDE_RECONFIGURATION.md
│   ├── RAPPORT_ANONYMISATION.md
│   ├── RAPPORT_TESTS.md
│   ├── ROADMAP_V2.md
│   └── SECURITE.md
├── workflows/
│   ├── nexora-01-indexation.json
│   ├── nexora-02-moteur-rag.json
│   └── nexora-03-interface.json
├── .gitignore
├── CHANGELOG.md
└── README.md
```

## Roadmap — Version 2

La V1 pose les fondations techniques d'une solution
documentaire intelligente.

Les prochaines évolutions envisagées sont :

- Développement d'une interface web personnalisée.
- Authentification réelle OAuth 2.0 / OpenID Connect.
- Migration vers une base de données SQL.
- Communication via webhook sécurisé.
- Gestion avancée du cycle de vie documentaire.
- Synchronisation incrémentale des documents.
- Déploiement self-hosted.
- Supervision, journalisation et optimisation du RAG.

[Consulter la roadmap V2](docs/ROADMAP_V2.md)

## Compétences mobilisées

- Conception d'architectures RAG.
- Automatisation de processus métier.
- Développement JavaScript.
- Intégration d'API et de services externes.
- Recherche sémantique et bases vectorielles.
- Prompt engineering.
- Gestion des autorisations documentaires.
- Modélisation et traitement des données.
- Tests fonctionnels et documentation technique.
- Conteneurisation et gestion des versions.

## Statut du projet

**NEXORA V1 — Prototype fonctionnel**

Projet personnel de démonstration technique reposant sur
des données fictives.

La version 1 constitue une base évolutive pour une future
industrialisation de la solution.

## Auteur

Projet conçu et développé dans le cadre d'une démarche
personnelle de développement de compétences en
automatisation, intelligence artificielle et ingénierie logicielle.
