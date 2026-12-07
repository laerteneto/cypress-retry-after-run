# cypress-retry-after-run
A Cypress plugin that enables you to **retry only the failed tests** from a previous run.

Run your whole suite first, then trigger a **separate execution** that runs only the tests that failed — with the chance to fix up your environment in between.

## Why `cypress-retry-after-run`?

While Cypress provides built-in `retries`, they happen **immediately** inside the same test session. If a test fails due to temporary server degradation, database locks, or corrupted test state, an immediate retry will likely fail again.

On the other hand, Cypress Cloud's **Re-run Optimization** solves this across CI jobs, but it requires a paid Business/Enterprise plan, Cypress v15.21+, and is triggered through your CI provider's "re-run job" button (and is still marked as experimental).

**`cypress-retry-after-run` gives you decoupled, post-run retries completely free and self-hosted.** By persisting failed tests locally to a JSON file, it allows your CI/CD pipeline to clean up the environment, reset databases, or restart services *before* re-running only what failed.

```bash
# Run everything; if something fails, reset the environment and retry only the failures
npx cypress run || (npm run db:reset && npx cypress-retry)
```

> **It complements native `retries` — it doesn't replace them.** Keep `retries` for quick, flaky blips inside a test, and use `cypress-retry` for failures caused by the environment, which need a reset before trying again.

### Comparison

| Feature | Native Cypress `retries` | Cypress Cloud | `cypress-retry-after-run` |
| :--- | :--- | :--- | :--- |
| **Cost** | Free (Open Source) | Paid (Business/Enterprise plan) | **Free (Open Source)** |
| **Execution Timing** | Immediate (inline) | CI provider re-run of the job | **Decoupled CLI command (`cypress-retry`), whenever you want** |
| **Environment Reset** | Limited (in-test hooks only) | Possible between jobs | **Full control before retry** |
| **Infrastructure** | Local / Self-hosted | Requires Cypress Cloud | **100% Local / Self-hosted (Zero telemetry)** |
| **Granularity** | Single `it()` block | Failed specs/tests via Cloud | **Only failed tests (title match via `@cypress/grep`)** |
| **CLI flags** | — | — | **Pass-through to `cypress run` (`--browser`, `--env`, ...)** |
| **Package managers** | — | — | **npm, yarn and pnpm auto-detected** |

### How it works
1.  **Records Failures**: The plugin listens to your test run and saves a list of failed tests to a `.cypress-failures.json` file.
2.  **Smart Retry**: The included CLI command reads this file and launches Cypress again, using `@cypress/grep` to filter and run **only** the tests that failed previously.

This is particularly useful in CI/CD pipelines to save time and resources by avoiding re-execution of passing tests.

## Plugin Usage


### 1. Installation
```bash
npm install --save-dev cypress-retry-after-run @cypress/grep
# OR
yarn add -D cypress-retry-after-run @cypress/grep
# OR
pnpm add -D cypress-retry-after-run @cypress/grep
```

### 2. Configuration (`cypress.config.js`)
You need to register the plugin in your `setupNodeEvents` function.

```javascript
const { defineConfig } = require('cypress');

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      // 1. Load @cypress/grep (Required)
      // Note: As of @cypress/grep v5+, use .plugin()
      require('@cypress/grep/plugin').plugin(config);

      // 2. Load cypress-retry-after-run
      // This will record failed tests to .cypress-failures.json
      require('cypress-retry-after-run')(on, config);

      return config;
    },
  },
});
```

### 3. Support File (`cypress/support/e2e.js`)
Ensure `@cypress/grep` is initialized in your support file.

```javascript
const cypressGrep = require('@cypress/grep');
cypressGrep.register();
```

### TypeScript Usage

If you are using TypeScript (`cypress.config.ts`), the setup is similar but using `import` syntax.

#### `cypress.config.ts`

```typescript
import { defineConfig } from 'cypress';
import { plugin as grepPlugin } from '@cypress/grep/plugin';
import cypressRetry from 'cypress-retry-after-run';

export default defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      // 1. Load @cypress/grep
      grepPlugin(config);

      // 2. Load cypress-retry-after-run
      cypressRetry(on, config);

      return config;
    },
  },
});
```

#### `cypress/support/e2e.ts`

```typescript
import { register } from '@cypress/grep';
register();
```

If you are using TypeScript, it is also recommended to add the following or something similar to your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "es2022",
    "lib": [
      "es2022",
      "dom"
    ],
    "types": [
      "cypress",
      "node"
    ],
    "esModuleInterop": true,
    "moduleResolution": "bundler",
    "module": "esnext"
  },
  "include": [
    "**/*.ts"
  ]
}
```


### 4. Run Retry
Run your tests as usual. If some tests fail, use the retry command to re-run only the failed ones.

```bash
# Via npm script (add "retry": "cypress-retry" to package.json) if you want
npm run retry

# OR directly with npx/yarn
npx cypress-retry
yarn cypress-retry

# Any extra flags are passed through to `cypress run`
npx cypress-retry --browser chrome --env environment=staging
```

## More tools by the same author

- [cypress-locator-analyses](https://github.com/laerteneto/cypress-locator-analyses): grades Cypress selector fragility (A–F) and ranks the tests most likely to break
- [playwright-locator-analyses](https://github.com/laerteneto/playwright-locator-analyses): grades Playwright locator fragility (A–F) and ranks the tests most likely to break
- [create-cypress-skeleton](https://github.com/laerteneto/cypress-skeleton-project): start a production-ready Cypress suite with `npm create cypress-skeleton`
- [create-playwright-skeleton](https://github.com/laerteneto/playwright-skeleton-project): start a production-ready Playwright suite with `npm create playwright-skeleton`

See everything at [github.com/laerteneto](https://github.com/laerteneto) and [npmjs.com/~laerteneto](https://www.npmjs.com/~laerteneto).
