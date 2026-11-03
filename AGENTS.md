# AGENTS.md

- Route boundary components (`errorComponent`, `notFoundComponent`) must type their props with `ErrorComponentProps` from `@tanstack/react-router` instead of a hand-written `{ error: Error; reset: () => void }` shape: current router versions type `error` as `unknown` and require the library prop type for the option to typecheck.
- Business identity facts shown on the site (address, CNPJ, contacts, hours) live in `src/routes/index.tsx` (visible text, JSON-LD `LocalBusiness`, legal dialogs) and must be updated together so the page, the structured data and the legal texts never disagree.
