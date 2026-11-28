# CLAUDE.md

## Git rules

### Commits
- Don't commit or push unless I say so.
- Max 4 words per title.
- No generic verbs ("Add", "Update", "Fix", "Implement"). Write titles casually, like a person talking.
  Examples: "Login is ready", "Login finally works", "Faster dashboard loads", "Killed that memory leak", "Dark mode everywhere"
- No "Co-Authored-By: Claude" lines.

### Branching
- Never commit directly to `main`/`master`. Use a feature branch.
- Don't create new branches unless I say so.

## Local dev
- Start everything with `local.sh`.
- Only the database runs in Docker. Backend and frontend run natively with hot reload.
- Use fixed ports, unique to each project.
- All local test logins use the password `Password123`.

## Package manager
- Use npm only. Never yarn or pnpm.

## Secrets
- Never commit .env files or print their contents.
- Never hardcode API keys, DB URLs, or tokens.

## Database
- Never run destructive migrations (`prisma migrate reset`) without asking first.
- Run `prisma generate` after editing schema.prisma.

## Docker
- Don't modify Dockerfiles or docker-compose.yml without asking first.

## Scope
- Don't refactor unrelated code while fixing a bug or adding a feature.
- Ask before adding new dependencies.

## Testing
- Run existing tests before declaring a task done.
- Don't delete or skip failing tests to force a pass.

## Code style
- TypeScript: no `any` unless justified with a comment.
- Function components + hooks only, no class components.
- Tailwind: use theme tokens, not hardcoded hex colors.

## Commands
- `npm run dev` — start dev server
- `npm test` — run tests
- `npm run lint` — lint check
Run lint + tests before committing.

## Copy
See skills/copywriting/SKILL.md for marketing/landing page copy rules.

## SEO
See skills/seo/SKILL.md for on-page SEO rules.

## Design
See skills/design-rules/SKILL.md for typography and design system rules.

## Repo layout
- Skills live in `skills/<name>/SKILL.md`.
- Plugin config lives in `.claude-plugin/` (`plugin.json`, `marketplace.json`).

## New skills
- Every new skill gets its own folder under `skills/` with a `SKILL.md` that has `name` (matching the folder) and `description` frontmatter.
- Every new skill gets listed in the skills table in README.md.
