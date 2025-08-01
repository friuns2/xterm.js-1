# xterm.js CRUSH

This file provides commands and guidelines for working with the xterm.js repository.

## Development Flow

- **Install dependencies**: `npm install && npm run setup`
- **Build and bundle demo**: `npm run build && npm run esbuild`
- **Run unit tests**: `npm run test-unit`
- **Run a single unit test**: `npx mocha out-test/addon-fit/FitAddon.test.js` 
- **Run integration tests**: `npm run test-integration`
- **Lint**: `npm run lint`

## Code Style

- **TypeScript**: The project is written in TypeScript. Please adhere to the existing style and conventions.
- **Imports**: Use ES6-style imports.
- **Formatting**: The project uses `eslint` to enforce code style. Run `npm run lint` to check for issues.
- **Types**: Use TypeScript types wherever possible.
- **Naming Conventions**: Follow existing naming conventions.
- **Error Handling**: Use `try...catch` blocks for error handling.
- **Comments**: Add comments to explain complex logic.
- **Pull Requests**: Ensure all tests and lint checks pass before submitting a pull request.

## Addons

This repository contains several addons, which are built separately. When working on an addon, be sure to follow the existing conventions for that addon.
