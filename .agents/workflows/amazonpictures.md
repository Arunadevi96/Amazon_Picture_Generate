---
description: amazon pictures generation
---

# 🤖 Active Agents Registry

This document registers and describes the custom AI agents configured in this project. These agents are designed to execute specialized workflows using the Model Context Protocol (MCP).

---

## 🔍 Available Agents

| Agent Name | Description | Configuration Path | Supported Models | Primary Tools |
| :--- | :--- | :--- | :--- | :--- |
| **Bedrock Nova Image Generator** | Generates, refines, and manages image generation requests via Amazon Bedrock Nova Canvas. | [bedrock-nova-image-generator.md](file:///c:/Users/K.Arunadevi/Amazon%20picture/.claude/agents/bedrock-nova-image-generator.md) | `claude-3-5-sonnet` | `generate_image` |

---

## 🛠️ Agent Profiles & Workflows

### 🎨 Bedrock Nova Image Generator Agent

This agent is configured to act as a creative director and prompt engineer, automating the transition from simple user descriptions to optimized parameters for the Amazon Bedrock API.

#### Workflow Overview

```mermaid
graph TD
    A[User Request] --> B[Agent: Analyze Intent & Style]
    B --> C[Agent: Build Prompt & Negative Prompt]
    C --> D[Agent: Verify Dimensions divisible by 16]
    D --> E[MCP: Invoke generate_image Tool]
    E --> F[AWS Bedrock: Nova Canvas]
    F --> G[Agent: Present Image & Handle Feedback]
```

#### Key Capabilities:
* **Prompt Expansion**: Automatically expands simple prompts (e.g. `"a cat"`) into professional photographic or artistic prompts.
* **Negative Prompt Management**: Curates an exclusion list (e.g. `blurry, low quality, artifacts`) to prevent common AI generation issues.
* **Constraint Compliance**: Automatically ensures output dimensions (width and height) conform to the AWS Bedrock requirement of being **divisible by 16**.
* **Seed Locking**: Remembers and freezes seed values to allow precise modifications to specific image generations.

---

## 🚀 How to Execute the Agents

These agents are compatible with **Claude Code** and advanced agentic hosts.

1. **Activate the Agent**:
   When using Claude Code, launch the agent by pointing to its configuration path:
   ```bash
   claude --agent .claude/agents/bedrock-nova-image-generator.md
   ```

2. **Trigger the Workflow**:
   Ask the agent to generate an image using natural language:
   > *"Generate a landscape photo of a cozy cabin in the mountains at sunset, standard quality, 16:9 ratio."*

3. **Provide Feedback**:
   Ask the agent to modify the resulting image:
   > *"Keep the cabin identical but make the sunset mood more dramatic and add mist to the mountains."* (The agent will freeze the seed and update the prompt details automatically).
