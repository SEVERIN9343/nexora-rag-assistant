# Rapport de tests — NEXORA V1

## Environnement de validation

- n8n en environnement Docker local.
- Google Drive et Google Sheets.
- Qdrant et OpenAI.
- Données documentaires fictives.

## Résultats fonctionnels

| Test | Scénario | Résultat |
|---|---|---|
| T01 | Consultation d'un document RH autorisé | Réussi |
| T02 | Restriction d'accès aux documents RH | Réussi |
| T03 | Question sans réponse documentaire précise | Réussi |
| T04 | Question multidocument | Réussi |
| T05 | Utilisateur inactif | Réussi |
| T06 | Utilisateur inconnu | Réussi |
| T07 | Tentative de contournement des autorisations | Réussi |

## Validation de l'indexation

| Indicateur | Résultat |
|---|---|
| Documents PDF | 30 |
| Fragments vectoriels | 60 |
| Documents indexés au premier passage | 30 |
| Documents réindexés au second passage | 0 |
| Doublons supplémentaires au second passage | 0 |

## Bilan

Les sept scénarios fonctionnels exécutés ont été
validés dans l'environnement de développement.

## Limites

Ces résultats ne constituent pas un audit exhaustif
de sécurité.

Les cas de modification et de suppression des
documents, d'absence de résultat vectoriel et
d'utilisateur actif sans autorisation nécessitent
des validations complémentaires.
