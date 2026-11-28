# Changelog

Toutes les évolutions importantes de NEXORA
sont documentées dans ce fichier.

## [1.0.0] — Version initiale prévue

### Added

- Architecture modulaire composée de trois workflows.
- Indexation documentaire depuis Google Drive.
- Base vectorielle Qdrant.
- Embeddings OpenAI.
- Moteur RAG avec réponses sourcées.
- Contrôle des accès documentaires.
- Gestion des utilisateurs actifs et inactifs.
- Contrôle anti-doublons par MD5 et signature.
- Registre d'indexation.
- Documentation technique.
- Guide de reconfiguration.

### Validated

- 30 documents PDF.
- 60 fragments vectoriels.
- 7 scénarios fonctionnels réussis.
- Absence de réindexation des documents inchangés.

### Known limitations

- Authentification utilisateur simulée.
- Google Sheets utilisé comme stockage tabulaire.
- Gestion avancée du cycle de vie documentaire
  reportée à la V2.
- Déploiement en production hors périmètre.
