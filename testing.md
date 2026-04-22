# Testing

## Current State

There is no automated test suite configured in this project. The `test` script in `package.json` is an intentional placeholder that exits non-zero. CI currently enforces **lint only** — run `yarn lint` to check your changes before submitting a pull request.

## Running the Linter

```bash
yarn lint
```

All pull requests must pass lint. The project uses [ESLint 3](https://eslint.org/) with the `standard` config plus project-specific overrides defined in `.eslintrc.json`.

## Recommended Testing Approach

This is a **Node.js 8+ / CommonJS / Express / Mongoose** stack with no transpilation on the server side. The natural fit is [Mocha](https://mochajs.org/) + [Chai](https://www.chaijs.com/) + [Supertest](https://github.com/ladjs/supertest) for HTTP integration tests, and [sinon](https://sinonjs.org/) for stubs and spies.

### Scaffolding a Test Suite

1. Install dev dependencies:

    ```bash
    yarn add --dev mocha chai supertest sinon
    ```

2. Add a `test` script in `package.json`:

    ```json
    "test": "mocha 'test/**/*.test.js' --exit"
    ```

3. Create a `test/` directory at the project root and add test files alongside the units they cover:

    ```
    test/
      controllers/
        auth.test.js
      models/
        user.test.js
      util/
        PaintingManager.test.js
    ```

### Writing Tests

Follow the CommonJS convention used everywhere else in the server code:

```js
"use strict"

const { expect } = require("chai")
const sinon = require("sinon")

describe("MyManager", () => {
    let app

    beforeEach(() => {
        app = { config: {}, logger: { log: sinon.stub() } }
    })

    afterEach(() => sinon.restore())

    it("does the expected thing", () => {
        // arrange
        // act
        // assert
        expect(true).to.equal(true)
    })
})
```

For HTTP-layer tests, wrap the Express app with Supertest so no real port is bound:

```js
const request = require("supertest")
const app = require("../app") // exports the Express app

describe("GET /", () => {
    it("returns 200", async () => {
        const res = await request(app).get("/")
        expect(res.status).to.equal(200)
    })
})
```

### What to Cover First

Prioritise tests for the highest-risk and most-changed areas:

- **`models/`** — schema validation, virtuals, and statics (these need a running MongoDB; use [mongodb-memory-server](https://github.com/nodkz/mongodb-memory-server) to avoid a real instance in CI).
- **`controllers/`** — authentication, pixel placement, admin actions.
- **`util/PaintingManager`** — canvas read/write logic is the core of the product.
- **`routes/`** — route-level middleware (auth guards, CSRF, rate limits).

## Contributing Tests

When adding a new feature or fixing a bug:

1. Write a failing test that reproduces the bug or exercises the new behaviour.
2. Implement the fix or feature.
3. Confirm the test passes: `yarn test`.
4. Confirm lint still passes: `yarn lint`.

Both checks are expected to pass before a pull request is merged.
