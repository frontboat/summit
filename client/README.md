# Summit Client

Summit is a Vite-powered React client for the Loot Survivor offshoot "Savage Summit". It renders the live summit encounter, lets players manage their beast roster, and submits on-chain actions through the Cartridge/Dojo stack.

## Tech Stack
- React 18 + TypeScript with Zustand for lightweight state management
- MUI, framer-motion, and custom theming for the UI
- Dojo SDK + Cartridge Controller for StarkNet smart-contract access
- Metagame SDK, PostHog, and Vercel Analytics for gameplay insights

## Getting Started
```bash
pnpm install          # install deps (pnpm preferred; npm/bun also supported)
pnpm dev              # start Vite dev server with HMR
pnpm build            # type-check then emit production bundle to dist/
pnpm preview          # serve the prebuilt bundle locally
pnpm lint             # run ESLint (fix issues before committing)
```

Environment variables (see `.env.example` if present) must provide StarkNet RPC endpoints, Torii URLs, and ERC20 token addresses. Network defaults resolve from `src/utils/networkConfig.ts` and `manifest.json`.

## Project Structure
```
src/
  api/                # Blast + StarkNet fetchers (summit data, collections)
  components/         # UI building blocks and feature widgets
  contexts/           # React context providers (controller, game director, analytics)
  dojo/               # Dojo helper hooks for queries and system calls
  stores/             # Zustand store (`useGameStore`)
  utils/              # Theming, beast math, event translation, helpers
  assets/             # Images, animations, and type icons consumed by components
```
`main.tsx` wires the providers (DynamicConnector, DojoSdk, Metagame, PostHog) before rendering `App.tsx`, which layers theme/snackbar wrappers around `pages/MainPage.tsx`.

## Gameplay Flow Cheat Sheet
1. `ControllerProvider` loads the player wallet, beast/adventurer collections, and potion balances.
2. `GameDirector` fetches the active summit beast and queues blockchain events returned from `useSystemCalls`.
3. UI components (`BeastCollection`, `Summit`, `ActionBar`, `Feeding`) consume `useGameStore` slices to render state, trigger actions, and display combat math from `utils/beasts`.

Known gaps: the README mirrors current code, but potions pricing (`potionPrices`) and action payload wiring (feed payloads, event handlers) need fixes in the app itself.
