# Overview

VaultMind is a local-first RAG app for Markdown knowledge bases. It syncs Markdown from a GitHub.com repository, stores documents and embeddings in local PostgreSQL with pgvector, and answers questions with source-backed snippets.

The product is designed for single-user local use. It is useful for querying personal notes, project documentation, or a team Markdown repository without moving private content into hosted infrastructure.

The public docs vault is a safe reference source. Users can sync it to verify the full workflow, ask questions about how VaultMind works, and inspect retrieved source snippets without exposing private notes.
