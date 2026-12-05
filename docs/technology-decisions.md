
# Technology Decisions

| Technology / Component | Role in the Project |
|---|---|
| Python | Application development and integration |
| Databricks | Enterprise data platform |
| Mosaic AI | AI agent integration |
| MCP | Structured agent-to-tool integration |
| LLMs | Natural-language interaction |
| Database | Audience count retrieval |

## Architectural Approach

### Why Conversational AI?

Natural-language interaction allows business users to define and refine customer audiences without manually constructing every filtering condition.

### Why MCP?

MCP was incorporated as a structured integration layer between the AI agent and available tools.

### Why Controlled Tool Access?

Agent applications need boundaries around the operations and data they can access.

Code-level security and access restrictions were incorporated into the integration.

### Why Value Normalization?

Customer attributes may be represented differently across records. Normalization supports more consistent filtering.

### Why Database-Driven Counts?

Audience counts need to be retrieved from the underlying customer data rather than estimated by the language model.
