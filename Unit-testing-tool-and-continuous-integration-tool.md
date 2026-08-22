<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testing &amp; Continuous Integration Guide</h1>
<p>This page documents the testing strategy and CI/CD pipeline for <strong>Hungry_JU</strong>.</p>
<p><strong>Tech Stack:</strong> HTML, Tailwind CSS, JavaScript, React.js, Next.js, Node.js, Express.js, Database</p>
<hr>
<h2>1. Overview</h2>
<p>To keep Hungry_JU reliable as it grows, every piece of code (frontend components, backend routes, API endpoints) should be covered by automated tests, and those tests should run automatically on every push/PR via GitHub Actions. This catches bugs before they reach <code>main</code>.</p>
<hr>
<h2>2. Tools Used &amp; Why</h2>

Layer | Tool | Why This Tool
-- | -- | --
Frontend (React/Next.js) | Jest + React Testing Library (RTL) | Jest is the test runner/assertion engine — fast, zero-config with Next.js, has built-in mocking. RTL tests components the way a real user interacts with them (clicking buttons, reading text on screen) instead of testing internal implementation details, which makes tests less brittle when you refactor code.
Backend (Node/Express logic) | Jest | Same runner used across the whole stack, so you don't need to learn/maintain two testing frameworks. Good for testing pure functions, controllers, and business logic in isolation.
API (Express routes) | Supertest | Lets you send fake HTTP requests (GET/POST/PUT/DELETE) directly to your Express app in-memory — no need to actually start a server on a port. Pairs naturally with Jest for assertions.
CI/CD | GitHub Actions | Free for public repos, lives inside your GitHub repo (no external service to configure), and automatically runs your test suite on every push or pull request. Blocks bad code from being merged.


<p><strong>In short:</strong> Jest = the engine that runs tests everywhere. RTL = simulates real user behavior on UI. Supertest = simulates real HTTP calls on your API. GitHub Actions = runs all of this automatically so no one has to remember to test manually.</p>
<hr>
<h2>3. Installation</h2>
<p>Run these in your project root (or separately in <code>/frontend</code> and <code>/backend</code> if the repo is split):</p>
<pre><code class="language-bash"># Frontend (Next.js/React)
npm install --save-dev jest @testing-library/react @testing-library/jest-dom @testing-library/user-event jest-environment-jsdom

# Backend/API (Express)
npm install --save-dev jest supertest
</code></pre>
<p>Add a test script to <code>package.json</code>:</p>
<pre><code class="language-json">{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
</code></pre>
<p>If using Next.js, create <code>jest.config.js</code> in the project root:</p>
<pre><code class="language-js">const nextJest = require('next/jest')

const createJestConfig = nextJest({
  dir: './',
})

const customJestConfig = {
  testEnvironment: 'jest-environment-jsdom',
  setupFilesAfterEach: ['&lt;rootDir&gt;/jest.setup.js'],
  moduleDirectories: ['node_modules', '&lt;rootDir&gt;/'],
}

module.exports = createJestConfig(customJestConfig)
</code></pre>
<p>Create <code>jest.setup.js</code>:</p>
<pre><code class="language-js">import '@testing-library/jest-dom'
</code></pre>
<hr>
<h2>4. How to Use — Frontend Example (Jest + RTL)</h2>
<p>Suppose you have a <code>MenuCard.jsx</code> component that shows a food item and an "Add to Cart" button.</p>
<p><strong><code>components/MenuCard.jsx</code></strong></p>
<pre><code class="language-jsx">export default function MenuCard({ name, price, onAdd }) {
  return (
    &lt;div&gt;
      &lt;h3&gt;{name}&lt;/h3&gt;
      &lt;p&gt;${price}&lt;/p&gt;
      &lt;button onClick={onAdd}&gt;Add to Cart&lt;/button&gt;
    &lt;/div&gt;
  )
}
</code></pre>
<p><strong><code>components/MenuCard.test.jsx</code></strong></p>
<pre><code class="language-jsx">import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import MenuCard from './MenuCard'

describe('MenuCard', () =&gt; {
  it('renders the food name and price', () =&gt; {
    render(&lt;MenuCard name="Beef Burger" price={9} onAdd={() =&gt; {}} /&gt;)
    expect(screen.getByText('Beef Burger')).toBeInTheDocument()
    expect(screen.getByText('$9')).toBeInTheDocument()
  })

  it('calls onAdd when the button is clicked', async () =&gt; {
    const handleAdd = jest.fn()
    render(&lt;MenuCard name="Beef Burger" price={9} onAdd={handleAdd} /&gt;)

    await userEvent.click(screen.getByText('Add to Cart'))

    expect(handleAdd).toHaveBeenCalledTimes(1)
  })
})
</code></pre>
<p>Run it with:</p>
<pre><code class="language-bash">npm test
</code></pre>
<hr>
<h2>5. How to Use — Backend Logic Example (Jest)</h2>
<p><strong><code>utils/calculateTotal.js</code></strong></p>
<pre><code class="language-js">function calculateTotal(items) {
  return items.reduce((sum, item) =&gt; sum + item.price * item.qty, 0)
}

module.exports = calculateTotal
</code></pre>
<p><strong><code>utils/calculateTotal.test.js</code></strong></p>
<pre><code class="language-js">const calculateTotal = require('./calculateTotal')

describe('calculateTotal', () =&gt; {
  it('returns 0 for an empty cart', () =&gt; {
    expect(calculateTotal([])).toBe(0)
  })

  it('sums price * quantity correctly', () =&gt; {
    const items = [
      { price: 10, qty: 2 },
      { price: 5, qty: 1 },
    ]
    expect(calculateTotal(items)).toBe(25)
  })
})
</code></pre>
<hr>
<h2>6. How to Use — API Example (Supertest)</h2>
<p>Suppose you have an Express app exposing <code>GET /api/menu</code>.</p>
<p><strong><code>app.js</code></strong></p>
<pre><code class="language-js">const express = require('express')
const app = express()

app.get('/api/menu', (req, res) =&gt; {
  res.status(200).json([
    { id: 1, name: 'Beef Burger', price: 9 },
    { id: 2, name: 'Chicken Wrap', price: 7 },
  ])
})

module.exports = app
</code></pre>
<p><strong><code>app.test.js</code></strong></p>
<pre><code class="language-js">const request = require('supertest')
const app = require('./app')

describe('GET /api/menu', () =&gt; {
  it('returns 200 and a list of menu items', async () =&gt; {
    const res = await request(app).get('/api/menu')

    expect(res.statusCode).toBe(200)
    expect(Array.isArray(res.body)).toBe(true)
    expect(res.body[0]).toHaveProperty('name')
  })
})
</code></pre>
<blockquote>
<p><strong>Note:</strong> <code>app.js</code> must export the Express <code>app</code> (not call <code>app.listen()</code> inside it) so Supertest can hit it in-memory without needing a real port.</p>
</blockquote>
<hr>
<h2>7. GitHub Actions CI Pipeline</h2>
<h3>Pipeline flow</h3>
<pre><code>Push / Pull Request → GitHub Actions triggers →
Checkout code → Install dependencies →
Run test suite → Report Pass/Fail status on the PR
</code></pre>
<h3>Setup</h3>
<p>Create the file: <code>.github/workflows/test.yml</code></p>
<pre><code class="language-yaml">name: Run Tests

on:
  push:
    branches: [ main, dev ]
  pull_request:
    branches: [ main, dev ]

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20.x]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test -- --coverage

      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
</code></pre>
<p><strong>If your repo has separate <code>/frontend</code> and <code>/backend</code> folders</strong>, use this version instead so each is installed and tested independently:</p>
<pre><code class="language-yaml">name: Run Tests

on:
  push:
    branches: [ main, dev ]
  pull_request:
    branches: [ main, dev ]

jobs:
  frontend-tests:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20.x
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      - run: npm install
      - run: npm test

  backend-tests:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20.x
          cache: 'npm'
          cache-dependency-path: backend/package-lock.json
      - run: npm install
      - run: npm test
</code></pre>
<h3>Enforce passing checks before merge</h3>
<p>In your GitHub repo:</p>
<ol>
<li>Go to <strong>Settings → Branches → Branch protection rules</strong>.</li>
<li>Add a rule for <code>main</code> (and <code>dev</code> if used).</li>
<li>Enable <strong>"Require status checks to pass before merging"</strong>.</li>
<li>Select the <code>test</code> (or <code>frontend-tests</code> / <code>backend-tests</code>) check(s).</li>
</ol>
<p>Now no one can merge a PR into <code>main</code> unless the CI tests pass.</p>
<hr>
<h2>8. Best Practices</h2>
<ul>
<li><strong>Run tests locally before pushing</strong> — <code>npm test</code> — so CI failures are rare, not routine.</li>
<li><strong>Keep frontend and backend tests separate</strong> (different folders/configs) so they can run and fail independently.</li>
<li><strong>Use <code>describe</code>/<code>it</code> blocks</strong> to group related tests and keep output readable.</li>
<li><strong>Mock external calls</strong> (database, third-party APIs) in unit tests; save real integration tests for a separate suite.</li>
<li><strong>Require passing checks before merge</strong> — enforced via branch protection, not just convention.</li>
<li><strong>Check code coverage periodically</strong> with <code>npm test -- --coverage</code> to spot untested areas, but don't chase 100% blindly — prioritize critical logic (cart totals, auth, payments).</li>
</ul>
<hr>
<h2>9. Conclusion</h2>
<p>Hungry_JU's testing stack — <strong>Jest</strong> for running tests, <strong>React Testing Library</strong> for frontend component behavior, <strong>Supertest</strong> for API endpoints, and <strong>GitHub Actions</strong> for automation — gives the team a reliable, industry-standard workflow: every push is automatically tested, and broken code is caught before it reaches <code>main</code>.</p></body></html><!--EndFragment-->
</body>
</html>