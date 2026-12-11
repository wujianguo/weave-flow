<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## UI components

For UI work, read `.agents/skills/shadcn/SKILL.md` and check `components.json` and `components/ui/`. Prefer existing shadcn/ui components and their supported variants for common controls and layouts. Add a suitable missing component with `pnpm dlx shadcn@latest add <name>` before building a custom equivalent. Use the project theme tokens when composing components. Before finishing, check that common UI elements use suitable shadcn/ui components where available.

## TypeScript and checks

Write application code in TypeScript. Use precise types and `unknown` at untrusted boundaries; never use `any`. Prefer inference and narrowing over `as` assertions, and justify an assertion when it is unavoidable. After changing project files, run `pnpm format`, `pnpm lint`, and `pnpm typecheck`; resolve their failures before finishing.
