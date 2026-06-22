# Architecture

VaultMind keeps source loading, RAG ingestion, providers, database queries, API routes, and UI components separate.

The source adapter layer loads external content and returns normalized `SourceDocument` objects. The RAG pipeline accepts those documents without knowing whether they came from GitHub or a future source like Notion, Google Drive, local folders, or manual uploads.

UI components should not import GitHub API helpers, OpenAI provider implementations, or database internals. API routes validate input, call query helpers or orchestration functions, and return safe response shapes.

Retrieval must always filter by `knowledgeBaseId` so one knowledge base cannot search another knowledge base's chunks.

