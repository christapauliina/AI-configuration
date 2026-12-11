# Configurations
This section explores different ways to configure your AI models and agents. Each chapter pairs a short knowledge base with a practical demonstration. To keep the focus on core principles and workflows, the examples are intentionally straightforward. The demonstrations are illustrated with screenshots from the demo applications and the full source code is available on [GitHub](https://github.com/christapauliina/ai-configuration-examples/). All demos run on the  GPT-5.2 model deployed via Microsoft Foundry.

Before diving deeper into configurations, let's clarify the difference between a model and an agent. It is good to keep in mind that the terms are not yet solidified and are used quite inconsistently throughout the field. On this page, any mention of models and agents refers to the definitions established in this page. 

When we talk about a model, we mean a standalone LLM that has no access to anything beyond itself. That means a model only "knows" what it was exposed to during training, and its only ability is to generate output. If we want the model to access newer knowledge or perform tasks, we have to provide it with tools, such as web search, a code interpreter, or local file access. A model equipped with tools and the autonomy to decide when to use them is what we define as an agent.

### Contents

- Model & Memory
- System prompt
- Model parameters (Reasoning & Sampling and Generation Parameters)
- Tools
- MCP:s
- Orchestration
- Rag (*In-progress*)
- Fine-Tuning (*In-progress*)

::: info Further reading
- [Microsoft.Extensions.AI libraries (.NET AI Documentation)](https://learn.microsoft.com/en-us/dotnet/ai/microsoft-extensions-ai)
:::
