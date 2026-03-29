# DIAFOODS WebApp

This frontend application built with Vue 3 and Vite for fast and efficient development. It includes Vitest for unit testing, Playwright for end-to-end testing, and is configured with ESLint, Prettier, Oxlint, and EditorConfig to ensure consistent, high-quality code.

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setups

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

### Format with Prettier

```bash
npm run format
```

### Lint with Oxlint

```bash
npx oxlint .
```

### Lint with ESLint

```sh
npm run lint
```

### Run Unit Tests with Vitest

```sh
npm run test:unit
```

### Run End-to-End Tests with Playwright

```sh
# Install browsers for the first run
npx playwright install

# When testing on CI, must build the project first
npm run build

# Runs the end-to-end tests
npm run test:e2e
# Runs the tests only on Chromium
npm run test:e2e -- --project=chromium
# Runs the tests of a specific file
npm run test:e2e -- tests/example.spec.ts
# Runs the tests in debug mode
npm run test:e2e -- --debug
```
