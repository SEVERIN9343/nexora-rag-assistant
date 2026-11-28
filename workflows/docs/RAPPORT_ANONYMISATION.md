# NEXORA V1 — Rapport d’anonymisation

Copies uniquement. 38 nœuds conservés, connexions, JavaScript et prompts comparés à l’identique.

### nexora-01-indexation.json — 14 nœuds
- Métadonnée id retirée
- Métadonnée versionId retirée
- Métadonnée meta retirée
- Search files and folders: credentials retiré
- Download file: credentials retiré
- Qdrant Vector Store: credentials retiré
- Embeddings OpenAI: credentials retiré
- RECUPERATION DE DONNER DRIVE: credentials retiré, documentId reconfigurable, sheetName reconfigurable
- VERIFICATION INDEXATION: credentials retiré, documentId reconfigurable, sheetName reconfigurable
- ENREGISTREMENT INDEXATION: credentials retiré, documentId reconfigurable, sheetName reconfigurable

### nexora-02-moteur-rag.json — 12 nœuds
- Métadonnée id retirée
- Métadonnée versionId retirée
- Métadonnée meta retirée
- Qdrant Vector Store1: credentials retiré
- OpenAI Chat Model: credentials retiré
- Embeddings OpenAI1: credentials retiré

### nexora-03-interface.json — 12 nœuds
- Métadonnée id retirée
- Métadonnée versionId retirée
- Métadonnée meta retirée
- When chat message received: webhookId retiré, public=false
- Edit Fields4: email de test fictif
- Call 'NEXORA - 02 - MOTEUR RAG': workflowId reconfigurable
- Rechercher utilisateur: credentials retiré, documentId reconfigurable, sheetName reconfigurable
- Rechercher documents: credentials retiré, documentId reconfigurable, sheetName reconfigurable
- GS_AUTORISATIONS: credentials retiré, documentId reconfigurable, sheetName reconfigurable

## Classeur
15 onglets et en-têtes conservés. DOCUMENT : 30 références inchangées ; UTILISATEURS : 4 identités techniques conservées, emails fictifs cohérents avec le workflow 03 ; AUTORISATIONS_TEST : 4 droits inchangés. INDEXATION : historique vidé (identifiants Drive, empreintes, dates et états), pour permettre une indexation neuve. Les 11 autres onglets, hors périmètre RAG, sont conservés avec leurs seuls en-têtes afin de ne pas publier les données des autres projets. Classeur reconstruit sans métadonnées d’origine ; présentation simplifiée. Aucun PDF ni snapshot inclus.

## Limites
Contrôle statique uniquement, pas d’exécution n8n. Les identifiants locaux des nœuds et le nom de collection technique sont conservés. Le compte fixe de démonstration ne constitue pas une authentification utilisateur. Ne pas exposer le chat en production sans authentification réelle.
