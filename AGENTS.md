# n5labs.github.io — rules for Claude and Codex

Static legal and support pages on GitHub Pages: per-app folders (privacy, terms, support) and the
shared `privacy-policy.html` / `terms-of-use.html`, with redirects in `_redirects`. App Store
listings link here, so a URL must never break.

- **A push to `main` publishes the site** (`.github/workflows/pages.yml`).
- Never rename or remove a page an app links to; add a redirect instead.
- Privacy and terms text must describe what the app really does; the current text for newer apps
  lives in `n5labs-site` (`docs/legal`). Contact-detail and policy changes need Noam's approval.

## N5 context

Part of N5 Labs. Portfolio rules and live state come from the user-level instructions
(`~/.claude/CLAUDE.md`, which imports `~/.claude/n5-now.md`); factory rules and the product
registry are in `noamr13/N5-AppFactory` (`AGENTS.md`, `state/products.json`). Never commit
secrets: `.env*` and `*.local.*` files stay local; credentials live in the macOS Keychain or the
host's environment settings. Commit your own files by name and push to `main`.
