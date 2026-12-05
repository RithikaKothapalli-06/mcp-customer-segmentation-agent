
# MCP-Enabled Conversational Customer Segmentation Agent

An enterprise AI agent designed to help business users define and refine customer audiences through natural-language interaction, using Databricks, Mosaic AI, and MCP-based tool integration.

## Overview

Customer audience creation often requires users to understand database structures, available customer attributes, filtering conditions, and segmentation logic.

This project involved developing an AI-powered Audience Builder that allows business users to define customer segments conversationally rather than manually constructing complex filtering conditions.

Built using Databricks and Mosaic AI, the solution incorporates Model Context Protocol (MCP) as a controlled integration layer between the AI agent and available tools.

The application supports conversational filtering, value normalization, and database-driven audience counts across Email, SMS, Print, and Digital communication channels.

## Problem Statement

Creating customer audiences across multiple communication channels can involve several steps:

- Understanding available customer attributes.
- Defining audience eligibility conditions.
- Applying multiple filters.
- Handling inconsistent attribute values.
- Retrieving audience counts from database records.
- Managing access to data and available tools.

The objective was to make this process more accessible through natural-language interaction while maintaining controlled access to underlying tools and data.

## Project Objectives

- Enable natural-language customer audience definition.
- Develop an AI-powered conversational segmentation workflow.
- Integrate Databricks and Mosaic AI.
- Use MCP as a controlled tool integration layer.
- Implement code-level security and access restrictions.
- Support conversational filtering and refinement.
- Normalize customer attribute values.
- Retrieve database-driven audience counts.
- Support Email, SMS, Print, and Digital channels.

## System Architecture

- [System Architecture](diagrams/system-architecture.md)
- [MCP Integration and Controlled Tool Access](diagrams/mcp-integration.md)
- [Conversational Audience Segmentation Workflow](diagrams/segmentation-workflow.md)

## Conversational Audience Definition

The agent allows business users to describe the audience they want to create using natural language.

Instead of manually constructing every filtering condition, users can interact with the system conversationally and refine their audience criteria.

The workflow supports:

- Natural-language audience definitions.
- Conversational filtering.
- Refinement of customer attributes.
- Value normalization.
- Database-driven audience count retrieval.

## MCP-Based Tool Integration

Model Context Protocol (MCP) was incorporated as the integration layer between the AI agent and available tools.

The integration provided a structured mechanism for tool interaction while incorporating code-level security and access restrictions.

This approach helped keep agent capabilities within the boundaries of the tools and permissions made available to the application.

See [MCP Tool Integration Architecture](diagrams/mcp-integration.md).

## Audience Filtering and Count Retrieval

The application supports conversational filtering of customer attributes and database-driven audience count retrieval.

The workflow connects audience criteria with the underlying data and retrieves counts across supported communication channels.

Supported channels:

- Email
- SMS
- Print
- Digital

See [Audience Segmentation Workflow](diagrams/segmentation-workflow.md).

## Technology Stack

| Category | Technologies |
|---|---|
| AI Platform | Databricks, Mosaic AI |
| Agent Integration | MCP |
| AI Capabilities | LLMs, conversational AI, tool calling |
| Data Interaction | Database-driven audience counts |
| Application Capabilities | Conversational filtering, value normalization |

## Key Engineering Contributions

- Developed an AI-powered conversational customer segmentation agent.
- Integrated Databricks and Mosaic AI into the application.
- Implemented MCP as a controlled integration layer between the agent and available tools.
- Incorporated code-level security and access restrictions.
- Developed conversational filtering capabilities.
- Implemented customer attribute value normalization.
- Integrated database-driven audience count retrieval.
- Supported audience segmentation across Email, SMS, Print, and Digital channels.

## Technical Challenges

### Natural-Language Audience Definition

Business users need to describe customer segments without manually constructing complex filtering logic.

The application addressed this through conversational audience definition.

### Attribute Variations

Customer attributes can contain inconsistent or differently represented values.

Value normalization was incorporated to support consistent filtering.

### Controlled Tool Access

Agent applications require controlled access to the tools they can invoke.

MCP was used as an integration layer, with code-level security and access restrictions.

### Database-Driven Audience Counts

Audience counts need to reflect the underlying customer data and selected segmentation criteria.

The application incorporated database-driven count retrieval.

### Multi-Channel Segmentation

Audience definitions needed to support different communication channels, including Email, SMS, Print, and Digital.

## Research Relevance

This project connects to several areas of applied AI research:

- Tool-Augmented Language Models
- Model Context Protocol and Agent Interoperability
- Conversational Data Interfaces
- Natural-Language-Based Data Filtering
- LLM-Based Workflow Automation
- Controlled Tool Execution
- AI Security and Access Control
- Enterprise Conversational AI

## Potential Research Directions

The following are potential areas for further investigation, not claims of completed experiments:

- Evaluating the accuracy of natural-language-to-filter translation.
- Studying how conversational refinement affects segmentation consistency.
- Investigating reliable tool selection in MCP-enabled agents.
- Exploring access-control mechanisms for LLM-driven tool execution.
- Evaluating value normalization approaches for customer attributes.
- Studying consistency between natural-language criteria and database query results.
- Investigating conversational interfaces for structured data exploration.

## Project Outcomes

The work resulted in a conversational AI-based customer audience segmentation application.

Key outcomes included:

- Natural-language audience definition.
- Conversational customer filtering.
- MCP-based controlled tool integration.
- Code-level security and access restrictions.
- Database-driven audience count retrieval.
- Support for Email, SMS, Print, and Digital audience channels.

## Confidentiality Notice

This repository contains sanitized technical documentation describing a professional project.

The original implementation was developed in a professional environment. Company source code, internal datasets, customer information, credentials, proprietary configurations, and confidential business information are not included.

Architecture diagrams and examples are conceptual reconstructions of the documented project components and are not reproductions of internal company infrastructure.

---

**Focus Areas:** Agentic AI | MCP | Conversational AI | Customer Segmentation | Tool Integration | AI Security | Enterprise AI
