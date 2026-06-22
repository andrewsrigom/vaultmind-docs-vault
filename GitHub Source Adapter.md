# GitHub Source Adapter

The first VaultMind source adapter supports GitHub.com repositories. It uses the GitHub API rather than `git clone` or shell commands.

The adapter validates the repository URL, checks the branch commit, loads the recursive repository tree, filters `.md` and `.mdx` files, enforces sync limits, downloads file contents, and normalizes each file into a `SourceDocument`.

Sync limits are intentionally conservative: at most 500 Markdown files, 500 KB per Markdown file, and 25 MB total Markdown. VaultMind fails before generating embeddings if those limits are exceeded.

`GITHUB_TOKEN` is server-side configuration. It is never stored in source config, never sent to the browser, and never included in API responses.
