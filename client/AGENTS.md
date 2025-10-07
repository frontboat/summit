# Repository Guidelines

## Project Structure & Module Organization
- Core React entry in `src/main.tsx` bootstraps `src/App.tsx`; global styles live in `src/index.css`.
- Feature components reside in `src/components/` with dialogs in `src/components/dialogs/`; page-level views in `src/pages/`.
- Blockchain/game integrations are grouped under `src/abi/`, `src/api/`, and `src/dojo/`; shared state lives in `src/stores/` and contexts in `src/contexts/`.
- Static assets sit in `src/assets/` (images, animations, type JSON). Update generated types inside `src/types/` and `src/typescript/`.

## Build, Test, and Development Commands
- `pnpm dev` (or `npm run dev`): start the Vite dev server with hot reload.
- `pnpm build`: run TypeScript project references (`tsc -b`) then produce an optimized Vite build in `dist/`.
- `pnpm preview`: serve the latest production build locally for smoke testing.
- `pnpm lint`: run ESLint across the repo; fix issues before opening a PR.

## Coding Style & Naming Conventions
- Use TypeScript with React hooks and functional components; keep files in PascalCase (`Summit.tsx`) or camelCase for utilities (`useFeed.ts`).
- Follow the existing ESLint + TypeScript config; run `pnpm lint --fix` for auto-fixes.
- Prefer descriptive component props and Zustand store slices; colocate feature-specific helpers alongside their component when practical.

## Testing Guidelines
- No automated tests currently ship with the client. When adding tests, prefer Vitest + React Testing Library under `src/__tests__/` mirroring component directories.
- Name test files `<Component>.test.tsx` and include integration coverage for on-chain interactions and store mutations.

## Commit & Pull Request Guidelines
- Keep commit messages short, imperative, and lowercase (e.g., `add feed logic`). Group related file updates together.
- Before opening a PR, run `pnpm lint` and relevant build/tests, describe user-facing changes, attach screenshots for UI tweaks, and link tracking issues or tasks.

## Security & Configuration Tips
- Do not commit secrets; reference them via environment variables and document required keys in a secure channel.
- Updates to `dojoConfig.js`, `app.yaml`, or wallet connectors can impact deployed behavior—coordinate with the ops lead and validate against staging before merge.
