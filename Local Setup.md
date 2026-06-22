# Local Setup

VaultMind runs locally with Node.js, pnpm, Docker, PostgreSQL, and pgvector. The normal setup flow is to install dependencies, copy `.env.example` to `.env`, start Docker Compose, run migrations, and start the Next.js dev server.

Required environment variables are `DATABASE_URL`, `GITHUB_TOKEN`, and `OPENAI_API_KEY`. The GitHub token should be a fine-grained personal access token with read-only Contents access to the repositories being synced.

The database listens on port `5433` in the local Docker Compose setup. The app runs at `http://localhost:3000` during development.

