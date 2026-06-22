# Local Security Model

VaultMind stores synced Markdown content, chunks, embeddings, chat messages, and retrieved snippets in local PostgreSQL. This is appropriate for local single-user use, but it should not be treated as hosted multi-user storage.

Private repository content must not be committed, exported as public fixtures, captured in screenshots, or included in database dumps. Public materials should use the safe docs vault rather than private notes.

`GITHUB_TOKEN` and `OPENAI_API_KEY` are server-only values. They belong in `.env`, not in client components, source config, logs, screenshots, or API responses.

A hosted multi-user version would need authentication, per-user GitHub connections, hardened secret storage, retention rules, and access auditing.
