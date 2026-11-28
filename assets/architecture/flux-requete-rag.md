# Flux de traitement RAG — NEXORA V1

```mermaid
flowchart TD
    A["Question utilisateur"]
    B["Identification simulée"]
    C["Recherche utilisateur"]
    D{"Utilisateur actif ?"}
    E["Message de refus"]
    F["Lecture des autorisations"]
    G{"Autorisations disponibles ?"}
    H["Recherche et filtrage des documents"]
    I{"Documents autorisés ?"}
    X["Arrêt du traitement"]
    J["Appel du moteur RAG"]
    K[("Recherche Qdrant filtrée par document_id")]
    L["Construction du contexte"]
    M["GPT-5-mini"]
    N["Structured Output Parser"]
    O["Normalisation de la réponse"]
    P["Restitution à l'utilisateur"]

    A --> B --> C --> D
    D -->|Non| E
    D -->|Oui| F --> G
    G -->|Non| X
    G -->|Oui| H --> I
    I -->|Non| X
    I -->|Oui| J --> K --> L --> M --> N --> O --> P

    classDef workflow fill:#EA580C,stroke:#C2410C,color:#fff
    classDef storage fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef decision fill:#7C3AED,stroke:#6D28D9,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff
    classDef denied fill:#DC2626,stroke:#B91C1C,color:#fff
    class B,C,F,H,J,L,N,O workflow
    class K storage
    class D,G,I decision
    class M,P ai
    class E,X denied
```
