# AGENTS.md

## Cursor Cloud specific instructions

### Overview
This is a Next.js 14 prototype of a Copilot chat interface. It uses mock/hardcoded data for responses (the OpenAI API call is commented out in the client code). There is no database or external service dependency.

### Running the app
- `npm run dev` starts the dev server on port 3000.
- The app works fully without an `OPENAI_API_KEY` since the frontend uses hardcoded mock data.

### Lint / Build caveats
- `npm run lint` exits with errors due to pre-existing unused import warnings in the codebase. These are not regressions.
- `npm run build` fails at the lint/type-check step for the same reason. The TypeScript compilation itself succeeds. If you need a production build, you would need to fix those lint errors first or configure Next.js to ignore them.
- The dev server (`npm run dev`) is unaffected by these lint issues.

### Project structure
- `src/app/` — App Router pages and components (React/JSX/TSX)
- `pages/api/openai.js` — Pages Router API route for OpenAI (unused by default since client uses mock data)
- `src/app/utils/openai.ts` — Client-side function with hardcoded mock response
- `src/app/contexts/` — React contexts for app state and chat
- `src/app/components/` — UI components (ChatWindow, InputArea, ToggleButton, etc.)
