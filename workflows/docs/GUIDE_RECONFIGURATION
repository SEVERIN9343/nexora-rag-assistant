# NEXORA V1 — Reconfiguration

1. Importer le classeur dans Google Sheets, convertir en feuille Google native. Conserver les noms des onglets et en-têtes.
2. Importer les workflows 01, 02 puis 03 dans n8n, sans les activer. Créer les credentials Google Drive, Google Sheets (OAuth2), OpenAI et Qdrant dans n8n ; les sélectionner dans chaque nœud concerné. Ne jamais publier les secrets.
3. Dans chaque nœud Google Sheets, sélectionner le nouveau classeur et l’onglet indiqué (DOCUMENT, INDEXATION, UTILISATEURS ou AUTORISATIONS_TEST). Remplacer RECONFIGURE_GOOGLE_SHEET_ID. Vérifier les mappings existants.
4. Déposer les PDF de démonstration NX-*.pdf dans un Drive de test dédié ; leurs noms doivent correspondre au catalogue DOCUMENT. Le filtre de recherche d’origine parcourt My Drive : utiliser un compte dédié ou limiter le dossier avant exécution.
5. Configurer Qdrant avec une collection vide nexora_knowledge_v2 (1536 dimensions, distance Cosine recommandée), identique dans les deux workflows. Ne pas réutiliser la collection de production. Configurer le même modèle d’embedding dans les deux workflows. Le modèle de chat d’origine est gpt-5-mini.
6. Dans le workflow 03, sélectionner le workflow 02 dans Call NEXORA (remplacer RECONFIGURE_RAG_WORKFLOW_ID), vérifier les entrées question, sessionId et documents_autorises.
7. Exécuter manuellement 01 pour reconstruire INDEXATION et Qdrant. Vérifier les références et fragments. Les PDF ne sont pas inclus dans cette archive.
8. Tester 03 depuis l’éditeur n8n, accès public désactivé. Edit Fields4 utilise u003@example.invalid, compte fictif de démonstration ; changer pour u001, u002 ou u004 afin de tester les droits. Vérifier refus, filtrage documentaire, réponses et absence de résultat. Ne pas confondre ce compte fixe avec une authentification réelle ; avant exposition, mettre en place une identité vérifiée côté serveur et contrôler les autorisations.
9. Ne publier que les fichiers de cette archive après revue ; ne jamais joindre exports de credentials, snapshots, journaux ou données réelles.
