# Architecture globale — NEXORA V1

```mermaid
flowchart TD
    U["Utilisateur - identité simulée"]
    D["Google Drive - PDF"]
    S["Google Sheets"]
    W1["NEXORA 01 - Indexation"]
    W2["NEXORA 02 - Moteur RAG"]
    W3["NEXORA 03 - Interface et accès"]
    Q[("Qdrant")]
    O["OpenAI"]
    R["Réponse documentaire"]

    D --> W1
    S <--> W1
    W1 --> Q
    W1 <--> O
    U --> W3
    W3 <--> S
    W3 --> W2
    W2 <--> Q
    W2 <--> O
    W2 --> W3
    W3 --> R

    classDef workflow fill:#EA580C,stroke:#C2410C,color:#fff
    classDef storage fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff
    class W1,W2,W3 workflow
    class D,S,Q storage
    class O ai
```

