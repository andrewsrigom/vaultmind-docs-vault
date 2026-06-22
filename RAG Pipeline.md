# RAG Pipeline

VaultMind does not train a model on notes. It retrieves relevant Markdown chunks from the local database and sends those excerpts to the chat model as context.

The pipeline starts with a `SourceDocument`, extracts Markdown metadata, splits content into readable chunks, generates an embedding for each chunk, and stores the vectors in PostgreSQL with pgvector.

When a user asks a question, VaultMind embeds the query, searches chunks by cosine distance, builds a prompt with source excerpts, and asks the chat provider for a complete non-streaming answer.

If retrieved context is not enough, the assistant should say the knowledge base does not contain enough information instead of inventing an answer. Similarity scores are shown in the source panel, not inside the generated answer.

