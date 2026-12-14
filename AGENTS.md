1. use pnpm instead of npm
2. Validate changes according to their scope. For read-only tasks, avoid commands that modify files. Run `pnpm run check` before committing code changes, review its write effects, and preserve unrelated user changes.
3. Support i18n. Use en.json as the source of truth for new translation keys and complete required locale translations before delivery.
4. use English for comments&console
5. Follow the ✅ KISS (Keep It Simple, Stupid) & ✅ YAGNI (You Aren't Gonna Need It) principles
6. Use Conventional Commits format for commit messages: `type(scope): subject`. Common types: feat, fix, docs, style, refactor, test, chore, perf, ci, build, revert. PR titles should also follow this format.
7. When `pnpm run check:i18n` reports missing keys, provide genuine translations in each affected language. Diagnose other failures separately. Do not copy English text as a substitute for translation.
