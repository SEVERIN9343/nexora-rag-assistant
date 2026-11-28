# Sécurité et contrôle des accès — NEXORA V1

## Mécanismes implémentés

- Vérification de l'existence de l'utilisateur.
- Vérification du statut ACTIF.
- Contrôle des autorisations nominatives.
- Vérification du statut des documents.
- Filtrage documentaire directement dans Qdrant.
- Refus d'accès pour les utilisateurs inconnus
  ou inactifs.
- Consignes LLM contre les injections de prompts.
- Désactivation de l'accès public au Chat Trigger
  dans les exports destinés à GitHub.

## Protection des configurations

Les fichiers destinés à GitHub ne doivent contenir
aucune clé API, aucun credential, aucune donnée
personnelle réelle ni aucun identifiant sensible.

Les connexions externes doivent être reconfigurées
après importation des workflows.

## Limites de la V1

L'identité utilisateur est simulée par une adresse
email configurée dans le workflow.

Ce mécanisme ne constitue pas une authentification
réelle.

Les protections contre les injections de prompts
ne garantissent pas une résistance absolue.

## Prérequis avant production

- Authentification OAuth 2.0 / OpenID Connect.
- Validation des identités côté serveur.
- Gestion sécurisée des secrets.
- Communications HTTPS.
- Journalisation et supervision.
- Tests de sécurité complémentaires.
- Gestion des erreurs et des refus sur tous les flux.
