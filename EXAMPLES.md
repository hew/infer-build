# InferBuild Examples

## Example 1: Hello World Evolution

### Step 1: Simple Script
```typescript
// main.ts
console.log('Hello World')
```

**InferBuild Output:**
```
[InferBuild] Detected: Simple Node.js script
[InferBuild] Running: node main.ts
Hello World
```

### Step 2: Add Types
```typescript
// main.ts
interface User {
  name: string
  age: number
}

const user: User = { name: 'Alice', age: 30 }
console.log(user)
```

**InferBuild Output:**
```
[InferBuild] Detected: TypeScript types
[InferBuild] Enabling: TypeScript compilation
[InferBuild] Running: with type checking
{ name: 'Alice', age: 30 }
```

### Step 3: Add UI
```typescript
// main.ts
interface User {
  name: string
  age: number
}

export default function App() {
  const user: User = { name: 'Alice', age: 30 }
  return <div>Hello {user.name}</div>
}
```

**InferBuild Output:**
```
[InferBuild] Detected: JSX syntax + default export
[InferBuild] Installing: react, react-dom
[InferBuild] Starting: Dev server at localhost:3000
[InferBuild] Enabling: Hot reload
```

## Example 2: Database Application

### Starting Code
```typescript
// app.ts
export default async function handler(req: Request) {
  const users = await sql`SELECT * FROM users WHERE active = true`
  return new Response(JSON.stringify(users))
}
```

**InferBuild Analysis:**
```
[InferBuild] Detected: SQL template literal
[InferBuild] Detected: Request/Response API (Web standards)
[InferBuild] Detected: Async handler pattern

[InferBuild] Inferring: PostgreSQL from SQL syntax
[InferBuild] Installing: postgres, @types/pg
[InferBuild] Creating: .env.example with DATABASE_URL

[InferBuild] Suggesting: Migration system needed
[InferBuild] Would you like to:
  1. Set up Prisma (ORM with migrations)
  2. Use raw SQL migrations
  3. Continue without migrations
```

### After Selection
```
[InferBuild] Setting up: Raw SQL migrations
[InferBuild] Created: migrations/ directory
[InferBuild] Created: migrations/001_create_users.sql
[InferBuild] Starting: Server with database connection pool
```

## Example 3: Full-Stack Application

### File Structure Emerges
```typescript
// pages/index.tsx
import { useState, useEffect } from 'react'

export default function Home() {
  const [todos, setTodos] = useState([])
  
  useEffect(() => {
    fetch('/api/todos')
      .then(r => r.json())
      .then(setTodos)
  }, [])
  
  return (
    <div className={styles.container}>
      {todos.map(todo => (
        <TodoItem key={todo.id} {...todo} />
      ))}
    </div>
  )
}
```

**InferBuild Detects & Configures:**
```
[InferBuild] Detected: Multi-page structure
[InferBuild] Detected: API routes pattern
[InferBuild] Detected: CSS modules import
[InferBuild] Detected: Component imports

[InferBuild] Configuring:
  ✓ File-based routing (pages/)
  ✓ API routes (pages/api/)
  ✓ CSS Modules
  ✓ Component resolution
  ✓ TypeScript paths

[InferBuild] Starting:
  ✓ Dev server: localhost:3000
  ✓ API server: localhost:3000/api
  ✓ Hot reload: enabled
  ✓ Type checking: in background
```

## Example 4: Library Development

### Creating a Package
```typescript
// index.ts
export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat('en-US').format(date)
}

export function parseDate(str: string): Date {
  return new Date(str)
}

// index.test.ts
import { expect, test } from 'vitest'
import { formatDate } from './index'

test('formats date correctly', () => {
  expect(formatDate(new Date('2024-01-01'))).toBe('1/1/2024')
})
```

**InferBuild Response:**
```
[InferBuild] Detected: Library pattern (only exports, no UI)
[InferBuild] Detected: Test file with Vitest
[InferBuild] Installing: vitest

[InferBuild] Generating:
  ✓ package.json with proper exports
  ✓ TypeScript declarations
  ✓ Multiple build formats (ESM, CJS, UMD)

[InferBuild] Commands available:
  infer test    - Run tests
  infer build   - Build library
  infer publish - Publish to npm
```

## Example 5: Real-Time Adaptation

### Developer adds WebSocket
```typescript
// server.ts
import { WebSocketServer } from 'ws'

const wss = new WebSocketServer({ port: 8080 })

wss.on('connection', (ws) => {
  ws.on('message', (data) => {
    // Broadcast to all clients
    wss.clients.forEach(client => {
      client.send(data)
    })
  })
})
```

**InferBuild Adapts:**
```
[InferBuild] Detected: WebSocket server
[InferBuild] Installing: ws, @types/ws
[InferBuild] Detected: Separate server process needed

[InferBuild] Reconfiguring:
  ✓ Starting WebSocket server on :8080
  ✓ Proxying /ws to WebSocket server
  ✓ Enabling WebSocket hot reload

[InferBuild] Suggesting: Client-side WebSocket hook
  Create hooks/useWebSocket.ts? [Y/n]
```

## Example 6: Progressive Enhancement

### Basic Form
```html
<!-- contact.html -->
<form action="/submit" method="POST">
  <input name="email" type="email" required>
  <button type="submit">Submit</button>
</form>
```

**InferBuild:**
```
[InferBuild] Detected: HTML form
[InferBuild] Serving: Static HTML
```

### Developer Adds Interactivity
```html
<!-- contact.html -->
<form action="/submit" method="POST" id="contact-form">
  <input name="email" type="email" required>
  <button type="submit">Submit</button>
</form>

<script>
  document.getElementById('contact-form').addEventListener('submit', async (e) => {
    e.preventDefault()
    const data = new FormData(e.target)
    await fetch('/api/submit', { 
      method: 'POST', 
      body: data 
    })
  })
</script>
```

**InferBuild Adapts:**
```
[InferBuild] Detected: Progressive enhancement pattern
[InferBuild] Detected: Fetch API usage
[InferBuild] Setting up: API endpoint handler
[InferBuild] Suggestion: Consider form validation library
```

## Example 7: AI-Friendly Errors

### Developer Writes Buggy Code
```typescript
// app.ts
async function getUsers() {
  const response = await fetch('/api/users')
  const users = await response.json()
  return users.map(u => u.name.toUpperCase())
}
```

### Runtime Error Occurs
```
[InferBuild] Runtime Error Detected:
{
  "error": "Cannot read property 'name' of null",
  "inference": {
    "likely_cause": "API returned null in users array",
    "detected_assumption": "Code assumes all users have 'name' property",
    "suggested_fix": "Add null check: users.filter(u => u?.name).map(...)",
    "api_response_sample": [
      { "id": 1, "name": "Alice" },
      null,
      { "id": 3, "name": "Bob" }
    ]
  },
  "build_adjustments": {
    "adding": "Runtime type validation",
    "suggesting": "Consider zod for API response validation"
  }
}
```

## Example 8: Framework Detection

### Developer Starts with Vanilla
```typescript
// app.ts
let count = 0

document.getElementById('increment').addEventListener('click', () => {
  count++
  document.getElementById('count').textContent = count
})
```

### Then Adds React Patterns
```typescript
// app.tsx
import { useState } from 'react'

function Counter() {
  const [count, setCount] = useState(0)
  
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  )
}
```

**InferBuild Migration:**
```
[InferBuild] Detected: Migration from vanilla to React
[InferBuild] Installing: React dependencies
[InferBuild] Migrating: DOM manipulation to React rendering
[InferBuild] Preserving: Existing functionality
[InferBuild] Note: Old file backed up to app.ts.backup
```

## Example 9: Monorepo Evolution

### Natural Project Growth
```
project/
  main.ts          // Original file
  utils.ts         // Shared utilities emerge
  api/
    server.ts      // Backend splits out
  web/
    index.tsx      // Frontend splits out
```

**InferBuild Recognizes:**
```
[InferBuild] Detected: Monorepo structure emerging
[InferBuild] Configuring: Workspace setup

[InferBuild] Workspaces:
  ✓ @app/utils - Shared utilities
  ✓ @app/api - Backend server
  ✓ @app/web - Frontend app

[InferBuild] Features:
  ✓ Cross-workspace imports work
  ✓ Shared TypeScript config
  ✓ Parallel builds
  ✓ Smart caching

[InferBuild] No configuration needed - just works
```

## Example 10: Performance Optimization

### Developer's Code
```typescript
// app.tsx
import { heavyComputation } from './utils'
import LargeComponent from './LargeComponent'

export default function App() {
  const result = heavyComputation(data)
  
  return (
    <div>
      <LargeComponent />
      <Results data={result} />
    </div>
  )
}
```

**InferBuild Detects Issues:**
```
[InferBuild] Performance Analysis:

1. Heavy computation in render
   Suggestion: Wrap in useMemo
   Auto-fix available: Press 'y' to apply

2. Large component always imported
   Size: 450KB
   Suggestion: Lazy load with React.lazy
   Auto-fix available: Press 'y' to apply

3. Bundle size: 2.3MB
   Suggestion: Enable code splitting
   Auto-applying: Route-based splitting

[InferBuild] After optimization:
  ✓ Initial bundle: 2.3MB → 340KB
  ✓ Computation cached
  ✓ Lazy loading enabled
```

## Example 11: Environment Detection

### Local Development
```typescript
// app.ts
const db = await connect(process.env.DATABASE_URL)
```

**InferBuild Local:**
```
[InferBuild] Missing: DATABASE_URL
[InferBuild] Detected: Database connection code
[InferBuild] Options:
  1. Start local PostgreSQL in Docker
  2. Use SQLite for development
  3. Enter connection string manually

[User selects 2]

[InferBuild] Setting up: SQLite for development
[InferBuild] Created: local.db
[InferBuild] Note: Will use DATABASE_URL in production
```

### Production Build
```bash
$ infer build --production
```

**InferBuild Production:**
```
[InferBuild] Production Build:
[InferBuild] Detecting: Deployment target...
[InferBuild] Found: Vercel configuration

[InferBuild] Optimizing:
  ✓ Minification enabled
  ✓ Dead code elimination
  ✓ Tree shaking
  ✓ Image optimization
  ✓ Edge function compatible

[InferBuild] Output: .infer/dist/
[InferBuild] Ready for deployment
```

## Example 12: Learning & Teaching

### Beginner Makes Mistake
```typescript
// app.js
import React from 'react'

function App() {
  let count = 0
  
  function increment() {
    count++  // This won't trigger re-render
  }
  
  return <button onClick={increment}>{count}</button>
}
```

**InferBuild Teaching Mode:**
```
[InferBuild] Learning Opportunity Detected:

The variable 'count' won't trigger re-renders when changed.
In React, use useState for values that should update the UI:

  const [count, setCount] = useState(0)
  
  function increment() {
    setCount(count + 1)
  }

Would you like me to:
  1. Fix it automatically
  2. Show more examples
  3. Continue as-is
```

## The Magic: No Configuration Files

Throughout all these examples, notice what's missing:
- ❌ No webpack.config.js
- ❌ No tsconfig.json
- ❌ No babel.config.js
- ❌ No .eslintrc
- ❌ No package.json scripts
- ❌ No build configuration

Just code and go. The system infers everything from usage.