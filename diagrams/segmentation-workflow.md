
# Conversational Audience Segmentation Workflow

This diagram describes the high-level process of defining, refining, and retrieving customer audience information.

```mermaid
flowchart TD
    A["User Defines Audience in Natural Language"]

    A --> B["AI Agent Interprets Request"]

    B --> C["Identify Audience Attributes"]

    C --> D["MCP-Based Tool Interaction"]

    D --> E["Conversational Filtering"]

    E --> F["Value Normalization"]

    F --> G["Database-Driven Count Retrieval"]

    G --> H["Channel-Based Audience Results"]

    H --> I["Email"]

    H --> J["SMS"]

    H --> K["Print"]

    H --> L["Digital"]

    I --> M["Present Audience Information"]
    J --> M
    K --> M
    L --> M

    M --> N{"User Wants Refinement?"}

    N -->|Yes| O["Additional Conversational Filters"]

    O --> E

    N -->|No| P["Final Audience Response"]
```

## Workflow Description

1. The user describes the desired customer audience in natural language.
2. The AI agent interprets the audience requirements.
3. Relevant customer attributes are identified.
4. MCP provides the integration mechanism for available tools.
5. Conversational filtering is applied.
6. Attribute values are normalized.
7. Audience counts are retrieved from the underlying database.
8. Results are supported across Email, SMS, Print, and Digital channels.
9. Users can refine the audience through additional conversational interaction.

Note: This is a conceptual workflow reconstruction based on the documented capabilities.
```
