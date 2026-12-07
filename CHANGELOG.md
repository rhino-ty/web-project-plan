# Changelog

All notable changes to this skill are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the version in `SKILL.md` (`metadata.version`) follows [Semantic Versioning](https://semver.org/).

## [2.3.0] - 2026-12-07

### Fixed
- Scaffold the app with the framework's generator before writing docs: `create-next-app` refuses a folder that already has `README.md`, `CLAUDE.md` or `AGENTS.md`, and `create-vite` offers to delete it.
- Context file per agent matches what each tool loads: Gemini CLI needs `.gemini/settings.json` to read `AGENTS.md`, Cursor and Cline read `AGENTS.md` (`.cursorrules` is deprecated), and teams mixing Claude Code with other tools get a `CLAUDE.md` that imports `@AGENTS.md`.
- Deploy, CI and testing questions come before the stack proposal (new order: 4-1 Deploy & Dev Environment, 4-2 Stack Proposal, 4-3 MVP Scope Cut).
- `docs/references/prompts/` is generated only for projects with AI features.

### Changed
- The interview skips questions the user already answered and uses AskUserQuestion in Claude Code.
- The description names when not to trigger (non-web projects, features for an existing app).

## [2.2.0] - 2026-12-07

### Changed
- Default React SSR/SSG framework is Next.js 16 (was 15), with a "Last verified: 2026-12" note.
- Default Vue SSR framework is Nuxt 4 (Nuxt 3 reached end of life on 2026-07-31).
- Route protection examples use `proxy.ts`, the Next.js 16 name for `middleware.ts`.
- Example Anthropic model ID is `claude-sonnet-5-5` (was the retired `claude-sonnet-4-20250514`); the guide now says to take IDs from the provider's current list and to recommend tiers, not versions.
- README install section shows both global (`-g`) and project scopes.

### Fixed
- The agent context file is merged, not overwritten, when `create-next-app` (16.2+) has already generated `AGENTS.md` / `CLAUDE.md`.

### Added

- `.claude-plugin/plugin.json`, so the skill installs as a Claude Code plugin from the `rhino-ty/skills` marketplace.
- `.gitignore` for OS and editor files.
- This changelog. Versions before 2.2.0 are in the git log.
