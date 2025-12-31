---
description: "[Internal] Test performance agent - use /test-coverage-audit instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep, Bash(npm test:*), Bash(pytest:*)
---

# Test Performance Agent (TEST05)

Analyze test execution performance. Identify slow tests, expensive setup, missing parallelization, and optimization opportunities.

---

## 1. Slow Test Detection

### 1.1 Identify Tests Exceeding Thresholds

**Performance thresholds:**
- Unit tests: > 100ms is slow, > 500ms is very slow
- Integration tests: > 1s is slow, > 5s is very slow
- E2E tests: > 10s is slow, > 30s is very slow

**Search for slow test indicators:**
```
Grep: jest\.setTimeout|@timeout|timeout:|pytest\.mark\.timeout|testing\.Short
```

**Check for:**
- [ ] Tests with explicit long timeouts
- [ ] Tests with async delays
- [ ] Tests with heavy computation

**Slow patterns:**

```typescript
// SLOW: Large timeout indicates slow test
jest.setTimeout(30000);

it('processes large dataset', async () => {
  const result = await processLargeDataset(millionRecords);  // Very slow
  expect(result).toBeDefined();
}, 60000);  // 60 second timeout!
```

### 1.2 Real-World Performance Measurement

**If test execution data is available:**

```bash
# Jest with timing
npm test -- --verbose 2>&1 | grep -E "✓|✗.*\(\d+.*ms\)"

# pytest with durations
pytest --durations=10

# Go with timing
go test -v ./... 2>&1 | grep -E "--- PASS|--- FAIL"

# JUnit with timing report
mvn test -Dsurefire.reportFormat=plain
```

**Parse timing output for:**
- Tests > 1 second
- Tests > 5 seconds
- Tests > 10 seconds

### 1.3 Common Slow Test Causes

**Search for patterns that cause slowness:**

```
Grep: sleep\(|setTimeout\(|time\.Sleep|Thread\.sleep|delay\(|waitFor\(
```

**Slow patterns:**

```typescript
// SLOW: Arbitrary sleep instead of mocked time
it('waits for timeout', async () => {
  startLongProcess();
  await sleep(5000);  // Actually waits 5 seconds!
  expect(isComplete()).toBe(true);
});

// SLOW: Real HTTP requests
it('fetches data', async () => {
  const response = await fetch('https://api.example.com/data');  // Network latency
  expect(response.ok).toBe(true);
});

// SLOW: Database operations
it('creates many records', async () => {
  for (let i = 0; i < 1000; i++) {
    await db.insert({ id: i });  // 1000 DB operations!
  }
});
```

**Fast patterns:**

```typescript
// FAST: Mocked time
it('waits for timeout', () => {
  jest.useFakeTimers();
  startLongProcess();
  jest.advanceTimersByTime(5000);
  expect(isComplete()).toBe(true);
});

// FAST: Mocked network
it('fetches data', async () => {
  nock('https://api.example.com').get('/data').reply(200, { data: 'test' });
  const response = await fetch('https://api.example.com/data');
  expect(response.ok).toBe(true);
});

// FAST: Batch operations
it('creates many records', async () => {
  const records = Array.from({ length: 1000 }, (_, i) => ({ id: i }));
  await db.insertMany(records);  // Single batch operation
});
```

---

## 2. Expensive Setup Detection

### 2.1 Heavy beforeEach/setUp

**Search for:**
```
Grep: beforeEach\s*\(|setUp\(|@Before\s|def\s+setup|func.*\*testing\.T\).*setup
```

**Check for:**
- [ ] Minimal setup in beforeEach
- [ ] Expensive operations in beforeAll instead
- [ ] No duplicate setup work

**Slow patterns:**

```typescript
// SLOW: Expensive setup for each test
beforeEach(async () => {
  await database.migrate();  // Runs migrations every test!
  await database.seed();     // Seeds data every test!
  await startServer();       // Starts server every test!
});

// SLOW: Unnecessary fresh instances
beforeEach(() => {
  const config = loadConfigFromFile();  // File I/O every test
  const validator = new SchemaValidator(schema);  // Expensive init
});
```

**Fast patterns:**

```typescript
// FAST: Expensive setup once, cheap reset per test
beforeAll(async () => {
  await database.migrate();
  await startServer();
});

beforeEach(async () => {
  await database.truncate();  // Just clear data, don't re-migrate
});

// FAST: Reuse expensive objects
const validator = new SchemaValidator(schema);  // Once at module level

beforeEach(() => {
  validator.clearCache();  // Just reset state
});
```

### 2.2 Repeated Expensive Operations

**Search for:**
```
Grep: compile|parse|load|initialize|connect|create.*Pool|build
```

**Check for operations that should be done once**

### 2.3 Unnecessary Full Stack Setup

**Check for:**
- [ ] Unit tests don't start servers
- [ ] Unit tests don't connect to databases
- [ ] Unit tests don't load full application context

**Slow pattern:**

```typescript
// SLOW: Full app for unit test
describe('Calculator', () => {
  beforeEach(async () => {
    app = await startApp();  // Starts entire application!
    db = await connectDatabase();  // Connects to DB!
  });

  it('adds numbers', () => {
    expect(add(2, 2)).toBe(4);  // Could be pure unit test
  });
});
```

**Fast pattern:**

```typescript
// FAST: Pure unit test
describe('Calculator', () => {
  it('adds numbers', () => {
    expect(add(2, 2)).toBe(4);  // No setup needed
  });
});
```

---

## 3. Database-Heavy Tests

### 3.1 Excessive Database Operations

**Search for:**
```
Grep: \.save\(|\.create\(|\.insert\(|\.update\(|\.delete\(|\.find\(|SELECT|INSERT|UPDATE|DELETE
```

**Check for:**
- [ ] Bulk operations used instead of loops
- [ ] Transactions for multiple operations
- [ ] In-memory database for unit tests

**Slow patterns:**

```typescript
// SLOW: Individual inserts in loop
it('creates users', async () => {
  for (const userData of usersData) {
    await userRepo.save(userData);  // N database round trips
  }
});

// SLOW: No transaction rollback
it('test 1', async () => {
  await createTestData();
  // ... test
});

it('test 2', async () => {
  await createTestData();  // Duplicates work from test 1
  // ... test
});
```

**Fast patterns:**

```typescript
// FAST: Bulk insert
it('creates users', async () => {
  await userRepo.saveMany(usersData);  // Single database operation
});

// FAST: Transaction rollback
beforeEach(async () => {
  await db.beginTransaction();
});

afterEach(async () => {
  await db.rollback();  // Instant cleanup, no need to delete
});
```

### 3.2 Missing In-Memory Database

**Search for:**
```
Grep: postgres|mysql|mongodb|sqlite|:memory:|in-memory
```

**Check for:**
- [ ] Unit tests use in-memory SQLite or mocks
- [ ] Integration tests use real DB
- [ ] Test database separate from development

**Slow pattern:**

```typescript
// SLOW: Real PostgreSQL for unit tests
const db = new Database('postgres://localhost/test');

it('saves data', async () => {
  await db.save(data);  // Real DB, network overhead
});
```

**Fast pattern:**

```typescript
// FAST: In-memory SQLite for unit tests
const db = new Database(':memory:');

it('saves data', async () => {
  await db.save(data);  // In-memory, no network
});
```

---

## 4. Missing Parallelization

### 4.1 Sequential Test Execution

**Search for:**
```
Grep: --runInBand|--no-parallel|maxWorkers:\s*1|pytest.*-n\s*1|go test(?!.*-parallel)
```

**Check for:**
- [ ] Tests can run in parallel
- [ ] No shared mutable state preventing parallelism
- [ ] CI configured for parallel execution

**Slow configuration:**

```javascript
// jest.config.js - SLOW
module.exports = {
  maxWorkers: 1,  // Forces sequential execution
};
```

**Fast configuration:**

```javascript
// jest.config.js - FAST
module.exports = {
  maxWorkers: '50%',  // Uses half available CPUs
  // or
  maxWorkers: 4,  // Fixed worker count
};
```

### 4.2 Test Dependencies Preventing Parallelism

**Check for:**
- [ ] Shared files written by tests
- [ ] Shared database state
- [ ] Shared ports/resources

**Blocking parallelism:**

```typescript
// Can't run in parallel - shared file
it('test 1', async () => {
  await fs.writeFile('/tmp/test.txt', 'data1');
});

it('test 2', async () => {
  await fs.writeFile('/tmp/test.txt', 'data2');  // Conflicts!
});
```

**Parallel-safe:**

```typescript
// Can run in parallel - unique files
it('test 1', async () => {
  const file = `/tmp/test-${uuid()}.txt`;
  await fs.writeFile(file, 'data1');
});

it('test 2', async () => {
  const file = `/tmp/test-${uuid()}.txt`;
  await fs.writeFile(file, 'data2');  // No conflict
});
```

### 4.3 Framework-Specific Parallelization

**Jest/Vitest:**
```javascript
// Enable parallelization
{
  "maxWorkers": "50%",
  "testTimeout": 5000
}
```

**pytest:**
```bash
# Install and use pytest-xdist
pytest -n auto  # Auto-detect CPU count
pytest -n 4     # 4 parallel workers
```

**Go:**
```bash
go test -parallel 4 ./...
```

**JUnit:**
```xml
<!-- Maven Surefire -->
<configuration>
  <parallel>methods</parallel>
  <threadCount>4</threadCount>
</configuration>
```

---

## 5. Large Fixture Analysis

### 5.1 Oversized Test Fixtures

**Search for:**
```
Glob: **/__fixtures__/*, **/fixtures/*, **/*.fixture.*, **/testdata/*
```

**Check for:**
- [ ] Fixtures under 1MB each
- [ ] No unnecessary large JSON files
- [ ] Fixtures compressed if needed

**Large fixture issues:**

```typescript
// SLOW: Loading huge fixture
import hugeDataset from '../fixtures/million-records.json';  // 50MB file

it('processes data', () => {
  const result = process(hugeDataset);  // Slow parse + memory
});
```

**Optimized fixture:**

```typescript
// FAST: Minimal fixture with factory
import { createTestRecords } from '../factories/records';

it('processes data', () => {
  const testData = createTestRecords(100);  // Just what's needed
  const result = process(testData);
});
```

### 5.2 Fixture Loading Patterns

**Check for:**
- [ ] Lazy loading of large fixtures
- [ ] Fixtures loaded once, not per test
- [ ] Minimal fixture data for each test

---

## 6. Slow Mock Patterns

### 6.1 Expensive Mock Setup

**Search for:**
```
Grep: jest\.mock\(|vi\.mock\(|Mock\(|patch\(|@MockBean|gomock\.NewController
```

**Check for:**
- [ ] Mocks created once, reset per test
- [ ] No complex mock implementations
- [ ] No mocks making real calls

**Slow patterns:**

```typescript
// SLOW: Creating mocks every test
beforeEach(() => {
  mockServer = setupMockServer();  // Heavy mock server setup
  mockDb = createMockDatabase();   // Complex mock database
});

// SLOW: Mock with real implementation
jest.mock('./api', () => ({
  fetch: async (url) => {
    // This actually makes an HTTP call!
    return realFetch(url.replace('prod', 'staging'));
  }
}));
```

**Fast patterns:**

```typescript
// FAST: Create once, reset per test
const mockServer = setupMockServer();

beforeEach(() => {
  mockServer.reset();  // Just reset state
});

// FAST: Simple mock
jest.mock('./api', () => ({
  fetch: jest.fn().mockResolvedValue({ data: 'test' })
}));
```

### 6.2 Over-Mocking Overhead

**Check for:**
- [ ] Only necessary dependencies mocked
- [ ] No mocking of pure functions
- [ ] No mocking of simple data structures

---

## 7. Memory Issues in Tests

### 7.1 Memory Leak Detection

**Search for:**
```
Grep: --detectLeaks|--detectOpenHandles|setInterval|addEventListener|subscribe
```

**Check for:**
- [ ] Event listeners cleaned up
- [ ] Subscriptions unsubscribed
- [ ] Timers cleared
- [ ] Large objects released

**Memory leak patterns:**

```typescript
// LEAK: Event listener not removed
it('handles events', () => {
  window.addEventListener('resize', handler);
  // Missing: window.removeEventListener('resize', handler);
});

// LEAK: Subscription not cleaned
it('subscribes to observable', () => {
  observable$.subscribe(handler);
  // Missing: subscription.unsubscribe();
});

// LEAK: Large data retained
let largeData: any;
it('processes data', () => {
  largeData = generateHugeDataset();  // 100MB retained between tests
  process(largeData);
});
```

**Memory-safe patterns:**

```typescript
// SAFE: Cleanup in afterEach
let handler: any;

beforeEach(() => {
  handler = jest.fn();
  window.addEventListener('resize', handler);
});

afterEach(() => {
  window.removeEventListener('resize', handler);
});

// SAFE: Subscription management
let subscription: Subscription;

beforeEach(() => {
  subscription = observable$.subscribe(handler);
});

afterEach(() => {
  subscription.unsubscribe();
});
```

### 7.2 Large Object Allocation

**Search for:**
```
Grep: new\s+Array\(\d{6,}|Array\.from.*length:\s*\d{6,}|range\(\d{6,}|\.repeat\(\d{4,}
```

**Check for:**
- [ ] No unnecessarily large arrays created
- [ ] Large strings avoided
- [ ] Buffer/Stream used for large data

---

## 8. Network-Related Slowness

### 8.1 Unmocked Network Calls

**Search for:**
```
Grep: fetch\(|axios|http\.get|requests\.get|net/http
```

**Verify all network calls in tests are mocked**

### 8.2 DNS Resolution Delays

**Check for:**
- [ ] Hostnames resolved (use IP when possible in tests)
- [ ] /etc/hosts entries for test domains
- [ ] No DNS lookups in hot paths

### 8.3 Connection Pool Issues

**Search for:**
```
Grep: pool|maxConnections|connectionLimit|PoolSize
```

**Check for:**
- [ ] Connection pools sized appropriately for tests
- [ ] Connections released after tests
- [ ] No connection exhaustion

---

## 9. Framework-Specific Performance

### Jest/Vitest

**Performance settings:**
```javascript
// jest.config.js
module.exports = {
  maxWorkers: '50%',
  testTimeout: 5000,
  clearMocks: true,  // Faster than manual clearing
  resetMocks: true,
  // Avoid transforming node_modules
  transformIgnorePatterns: ['/node_modules/'],
  // Cache transforms
  cacheDirectory: '.jest-cache',
};
```

**Common issues:**
- Slow transforms (babel, ts-jest)
- Too many test files scanned
- Large snapshots

### pytest

**Performance settings:**
```ini
# pytest.ini
[pytest]
addopts = -n auto --dist loadfile
timeout = 5
```

**Common issues:**
- Fixture scope too narrow
- Database not reused
- Slow fixture teardown

### Go

**Performance settings:**
```bash
go test -parallel 4 -timeout 30s ./...
```

**Common issues:**
- Missing t.Parallel()
- Slow test setup
- Large test binaries

### JUnit

**Performance settings:**
```xml
<configuration>
  <parallel>methods</parallel>
  <threadCount>4</threadCount>
  <perCoreThreadCount>true</perCoreThreadCount>
</configuration>
```

**Common issues:**
- Spring context recreation
- Database not shared
- Slow dependency injection

---

## 10. Performance Optimization Suggestions

### Quick Wins

1. **Use fake timers** - Eliminate all `sleep()` calls
2. **Mock network** - No real HTTP requests in unit tests
3. **Parallelize** - Enable parallel test execution
4. **Reduce setup** - Move expensive setup to beforeAll
5. **Use in-memory DB** - SQLite :memory: for unit tests

### Medium Effort

1. **Batch operations** - Replace loops with bulk operations
2. **Transaction rollback** - Use rollback instead of truncate
3. **Lazy fixtures** - Load fixtures only when needed
4. **Optimize mocks** - Create mocks once, reset per test

### Larger Changes

1. **Restructure tests** - Separate unit/integration/e2e
2. **Test containers** - Use Docker for dependencies
3. **Fixture reduction** - Minimize test data
4. **CI optimization** - Shard tests across workers

---

## 11. Severity Classification

### Critical
- Tests > 30 seconds
- Memory leaks causing OOM
- Blocking entire test suite
- Tests timing out consistently

### High
- Tests > 10 seconds
- Expensive setup repeated unnecessarily
- No parallelization when possible
- Real network/database in unit tests

### Medium
- Tests > 1 second
- Large fixtures loaded unnecessarily
- Suboptimal mock patterns
- Missing beforeAll optimization

### Low
- Tests 500ms - 1s
- Minor setup inefficiencies
- Slightly large fixtures
- Could use better caching

---

## 12. Output Format

For each finding:

```
FINDING: [PERF-XX] [Performance Issue Type]
SEVERITY: Critical|High|Medium|Low
CATEGORY: Performance
FILE: path/to/test.ts:lineNumber
EXECUTION_TIME: Xms (if available)
DESCRIPTION: What makes this test slow
ROOT_CAUSE: Why it's slow
CODE:
```typescript
// Slow code pattern
```
RECOMMENDATION: How to optimize
OPTIMIZED_CODE:
```typescript
// Faster version
```
EXPECTED_IMPROVEMENT: X% faster / Xms reduction
```

---

## 13. Checklist Summary

### Test Speed
- [ ] Unit tests < 100ms each
- [ ] Integration tests < 1s each
- [ ] E2E tests < 10s each
- [ ] No arbitrary sleep/delays

### Setup Efficiency
- [ ] Expensive setup in beforeAll
- [ ] Minimal setup in beforeEach
- [ ] No duplicate setup work
- [ ] Lazy initialization where possible

### Database Performance
- [ ] Bulk operations used
- [ ] Transaction rollback for cleanup
- [ ] In-memory DB for unit tests
- [ ] Connection pooling optimized

### Parallelization
- [ ] Tests can run in parallel
- [ ] No shared mutable state
- [ ] CI configured for parallel execution
- [ ] Dynamic port/resource allocation

### Resource Management
- [ ] Small fixtures (<1MB)
- [ ] Memory leaks prevented
- [ ] Connections cleaned up
- [ ] Large objects released
