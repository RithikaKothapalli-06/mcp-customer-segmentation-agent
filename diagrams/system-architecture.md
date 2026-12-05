
# System Architecture

This diagram presents a high-level view of the conversational customer segmentation application.

```mermaid
flowchart TD
    A["Business User"] --> B["Natural-Language Audience Request"]

    B --> C["Audience Builder Application"]

    C --> D["AI Agent"]

    D --> E["Databricks Mosaic AI"]

    E --> F["MCP Integration Layer"]

    F --> G["Controlled Tool Access"]

    G --> H["Code-Level Security and Access Restrictions"]

    G --> I["Available Data Interaction Tools"]

    I --> J["Conversational Filtering"]

    J --> K["Value Normalization"]

    K --> L["Database-Driven Audience Count Retrieval"]

    L --> M["Channel-Based Audience Results"]

    M --> N["Email"]
    M --> O["SMS"]
    M --> P["Print"]
    M --> Q["Digital"]

    N --> R["Audience Information"]
    O --> R
    P --> R
    Q --> R

    R --> S["Conversational Response"]
```

## Architecture Components

| Component | Responsibility |
|---|---|
| Business User | Defines customer audience requirements |
| Audience Builder | Conversational application interface |
| AI Agent | Interprets audience requirements |
| Mosaic AI | AI platform integration |
| MCP Layer | Structured agent-to-tool integration |
| Security Controls | Code-level access restrictions |
| Data Interaction Tools | Available capabilities exposed to the agent |
| Conversational Filtering | Applies and refines audience criteria |
| Value Normalization | Handles customer attribute variations |
| Audience Count Retrieval | Retrieves database-driven counts |
| Channel Processing | Supports Email, SMS, Print, and Digital |

Note: This is a conceptual reconstruction. The exact internal ordering and individual tool implementations should be verified against your recollection.
```
