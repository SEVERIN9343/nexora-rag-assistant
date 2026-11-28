
# Flux d'indexation documentaire — NEXORA V1

```mermaid
flowchart TD
    A["Déclenchement manuel"]
    B["Recherche des PDF - Google Drive"]
    C["Téléchargement des fichiers"]
    D["Récupération des métadonnées"]
    E["Association PDF et métadonnées"]
    F["Lecture du registre INDEXATION"]
    G["Contrôle MD5 et signature"]
    H{"Indexation nécessaire ?"}
    I["Document inchangé - Ignorer"]
    J["Boucle de traitement"]
    K["Extraction PDF et découpage"]
    L["Embeddings OpenAI - 1536 dimensions"]
    M[("Insertion dans Qdrant")]
    N["Mise à jour du registre INDEXATION"]

    A --> B --> C --> D --> E --> F --> G --> H
    H -->|Non| I
    H -->|Oui| J --> K --> L --> M --> N
    N --> J

    classDef workflow fill:#EA580C,stroke:#C2410C,color:#fff
    classDef storage fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef decision fill:#7C3AED,stroke:#6D28D9,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff
    class B,C,D,E,F,G,J,K workflow
    class M,N storage
    class H decision
    class I,L ai
```
