# Ívan Már Thrastarson

**Software engineer building data and AI infrastructure on Azure.**

I'm a software developer at Apró in Iceland, where I build LLM platforms on Kubernetes and data pipelines for enterprise clients. I have worked professionally as a developer since 2023 and hold a B.Sc. in Software Engineering from the University of Iceland.

[LinkedIn](https://www.linkedin.com/in/ivamtra) · Iceland (EEA citizen)

## What I've built at work

- **LLM platforms:** designed and deployed on Azure with Terraform and Kubernetes, using LiteLLM for model routing and per-user access, and LibreChat as the interface.
- **Financial data pipelines:** Microsoft Fabric pipelines that combine a hedge fund's trades from multiple banks into one consolidated balance sheet.
- **AI tools and retrieval:** MCP servers, agent tools and RAG pipelines built on embeddings, vector databases and Azure OpenAI.
- **Health data:** a .NET backend for an EU4Health project that normalizes medical data from multiple systems to the FHIR standard.
- **Privacy:** a facial anonymization app with a Python and Azure AI backend, used in production for GDPR-compliant redaction.

## Open source

**[LibreChat #13616](https://github.com/LibreChat-AI/LibreChat/pull/13616)**, released in v0.8.7. LibreChat now forwards per-user authentication headers when it fetches models, so proxies such as LiteLLM can return a model list specific to each user. Contributed from my work account, [@Ivan-Apro](https://github.com/Ivan-Apro).

## Selected projects

| Project | What it does | Built with |
| --- | --- | --- |
| [chess-game-review](https://github.com/ivamtra/chess-game-review) | Claude skill that reviews chess games with opening statistics and Stockfish, and links to the key mistakes | Python, Stockfish |
| [ChatHub](https://github.com/ivamtra/vef2-einstaklings) | Full-stack social network with friend requests, a timeline and profiles (university project, 2023) | TypeScript, React, GraphQL, Prisma |

## Tech

| Area | Tools |
| --- | --- |
| **Languages** | Python, C#, SQL, TypeScript, JavaScript |
| **AI / LLM** | LiteLLM, LibreChat, Azure OpenAI, RAG, vector databases, MCP |
| **Data** | Microsoft Fabric, PostgreSQL, Microsoft SQL Server, Polars |
| **Infrastructure** | Azure, Terraform, Kubernetes, Docker, GitHub Actions |
| **Frameworks** | .NET, React, Next.js, Node.js |
