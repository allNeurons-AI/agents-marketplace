# Releasing

The marketplace tracks the `main` branch of `allNeurons-AI/agents-marketplace`.

1. Make the change under `plugins/allneurons-productivity/`.
2. Bump `version` in `plugins/allneurons-productivity/.claude-plugin/plugin.json` and in the root `.claude-plugin/marketplace.json`, update the `**Version:**` line at the top of every `skills/*/SKILL.md` and the README's "Current version", and add a top entry to `CHANGELOG.md`. Anthropic's directory expects a new version on every release.
3. Run `claude plugin validate . --strict` in the plugin folder and in the repo root.
4. Check the repo contains only Markdown, JSON, one PNG icon, `LICENSE`, `NOTICE` and `.gitignore`: no scripts, no fonts, no `bin/`, no symlinks, no `.DS_Store` or `__MACOSX`, no file over 256 KiB except images, and fewer than 512 files.
5. Run each skill once on a Microsoft account and once on a Google account (the cases in `tests/test-matrix.md`).
6. Commit to `main` and push. With the push webhook on, the directory re-validates and re-scans automatically.
7. Scheduled tasks hold version-free prompts, so users need no re-onboarding.
