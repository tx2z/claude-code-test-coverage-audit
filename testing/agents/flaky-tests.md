---
description: "[Internal] Flaky test detection agent - use /test-coverage-audit instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Flaky Test Detection Agent (TEST04)

Identify tests that may pass or fail inconsistently. Detect time dependencies, order dependencies, race conditions, external dependencies, and other sources of non-determinism.

---

## 1. Time-Dependent Tests

### 1.1 Current Time/Date Usage

**Search for:**
```
Grep: new\s+Date\(\)|Date\.now\(\)|moment\(\)|dayjs\(\)|time\.Now\(\)|datetime\.now\(|Time\.now|System\.currentTimeMillis
Glob: **/*.test.ts, **/*.spec.ts, **/test_*.py, **/*_test.go, **/*Test.java
```

**For each time usage in tests, check:**
- [ ] Time is mocked/frozen
- [ ] Test doesn't rely on current time
- [ ] No time-based comparisons with real clock

**Flaky patterns:**

```typescript
// FLAKY: Uses real current time
it('creates timestamp', () => {
  const before = Date.now();
  const result = createRecord();
  const after = Date.now();

  expect(result.createdAt).toBeGreaterThanOrEqual(before);
  expect(result.createdAt).toBeLessThanOrEqual(after);
  // May fail if system is slow or clock skews
});

// FLAKY: Assumes operation completes within time
it('expires token', () => {
  const token = createToken({ expiresIn: 1000 }); // 1 second

  expect(token.isValid()).toBe(true);
  // 500ms later... sometimes more
  expect(token.isValid()).toBe(true);  // May fail if test runs slow
});
```

**Stable patterns:**

```typescript
// STABLE: Mocked time
it('creates timestamp', () => {
  jest.useFakeTimers();
  jest.setSystemTime(new Date('2024-01-01T00:00:00Z'));

  const result = createRecord();

  expect(result.createdAt).toBe(new Date('2024-01-01T00:00:00Z').getTime());

  jest.useRealTimers();
});

// STABLE: Controlled time advancement
it('expires token after TTL', () => {
  jest.useFakeTimers();
  const token = createToken({ expiresIn: 1000 });

  expect(token.isValid()).toBe(true);

  jest.advanceTimersByTime(1001);
  expect(token.isValid()).toBe(false);
});
```

### 1.2 Timer-Based Tests

**Search for:**
```
Grep: setTimeout|setInterval|sleep\(|time\.Sleep|Thread\.sleep|delay\(|wait\(
```

**Check for:**
- [ ] Fake timers used in unit tests
- [ ] Proper async waiting (not fixed delays)
- [ ] No arbitrary sleep durations

**Flaky patterns:**

```typescript
// FLAKY: Fixed delay
it('debounces input', async () => {
  triggerInput('hello');
  await sleep(500);  // Arbitrary delay - may not be enough
  expect(handler).toHaveBeenCalled();
});

// FLAKY: Racing with timeout
it('handles timeout', async () => {
  const promise = slowOperation();
  await sleep(100);
  expect(isComplete).toBe(false);  // Race condition!
});
```

**Stable patterns:**

```typescript
// STABLE: Controlled timers
it('debounces input', () => {
  jest.useFakeTimers();

  triggerInput('hello');
  expect(handler).not.toHaveBeenCalled();

  jest.advanceTimersByTime(500);
  expect(handler).toHaveBeenCalledWith('hello');
});

// STABLE: Wait for condition
it('handles timeout', async () => {
  const promise = slowOperation();
  await expect(promise).rejects.toThrow('Timeout');
});
```

### 1.3 Date Comparisons

**Search for:**
```
Grep: \.toDateString\(\)|\.toISOString\(\)|isSameDay|isBefore|isAfter|diffInDays
```

**Check for timezone and DST issues**

---

## 2. Order-Dependent Tests

### 2.1 Shared State Between Tests

**Search for:**
```
Grep: let\s+\w+;|var\s+\w+;|static\s+\w+|@BeforeClass|beforeAll\(
Glob: **/*.test.ts, **/*.spec.ts
```

**Check for:**
- [ ] No mutable state shared between tests
- [ ] Each test runs independently
- [ ] Order of test execution doesn't matter

**Flaky patterns:**

```typescript
// FLAKY: Shared mutable state
let counter = 0;

it('increments counter', () => {
  counter++;
  expect(counter).toBe(1);  // Only works if run first
});

it('increments again', () => {
  counter++;
  expect(counter).toBe(2);  // Depends on previous test
});

// FLAKY: State from previous test
describe('User tests', () => {
  let user: User;

  it('creates user', () => {
    user = createUser();
    expect(user).toBeDefined();
  });

  it('updates user', () => {
    user.name = 'New Name';  // Fails if create test didn't run first
    expect(user.name).toBe('New Name');
  });
});
```

**Stable patterns:**

```typescript
// STABLE: Fresh state for each test
describe('Counter tests', () => {
  let counter: Counter;

  beforeEach(() => {
    counter = new Counter();  // Fresh instance each test
  });

  it('increments counter', () => {
    counter.increment();
    expect(counter.value).toBe(1);
  });

  it('increments from zero', () => {
    counter.increment();
    expect(counter.value).toBe(1);  // Always starts at 0
  });
});
```

### 2.2 Database State Dependencies

**Search for:**
```
Grep: INSERT|UPDATE|DELETE|\.save\(|\.create\(|\.update\(|\.delete\(
Glob: **/*.test.ts, **/*.spec.ts, **/test_*.py
```

**Check for:**
- [ ] Database is reset before each test (or transaction rollback)
- [ ] Tests don't depend on data from other tests
- [ ] Unique identifiers used for test data

**Flaky patterns:**

```typescript
// FLAKY: Depends on existing data
it('finds all users', async () => {
  const users = await userRepo.findAll();
  expect(users).toHaveLength(3);  // Depends on previous tests' data
});

// FLAKY: Hardcoded ID conflicts
it('creates user', async () => {
  await userRepo.save({ id: 1, name: 'Test' });  // May already exist
});
```

**Stable patterns:**

```typescript
// STABLE: Clean database per test
beforeEach(async () => {
  await database.clear();
});

it('finds all users', async () => {
  await userRepo.save([
    { name: 'User 1' },
    { name: 'User 2' }
  ]);

  const users = await userRepo.findAll();
  expect(users).toHaveLength(2);
});

// STABLE: Unique identifiers
it('creates user with unique id', async () => {
  const uniqueId = uuid();
  await userRepo.save({ id: uniqueId, name: 'Test' });
});
```

### 2.3 File System Dependencies

**Search for:**
```
Grep: fs\.|readFile|writeFile|mkdir|rmdir|existsSync|os\.path|Path\(
```

**Check for:**
- [ ] Test files created in temp directories
- [ ] Cleanup after tests
- [ ] No hardcoded file paths

---

## 3. Race Conditions

### 3.1 Async/Await Issues

**Search for:**
```
Grep: async\s+function|async\s+\(|await\s+|\.then\(|Promise\.|new\s+Promise
```

**Check for:**
- [ ] All promises properly awaited
- [ ] No missing async/await
- [ ] Proper test timeout handling

**Flaky patterns:**

```typescript
// FLAKY: Missing await
it('saves data', async () => {
  saveData(data);  // Missing await!
  expect(getData()).toEqual(data);  // Races with save
});

// FLAKY: Multiple parallel operations
it('concurrent updates', async () => {
  await Promise.all([
    updateUser({ id: 1, count: 1 }),
    updateUser({ id: 1, count: 2 }),
  ]);
  expect(getUser(1).count).toBe(2);  // Race condition!
});
```

**Stable patterns:**

```typescript
// STABLE: Proper awaiting
it('saves data', async () => {
  await saveData(data);
  expect(await getData()).toEqual(data);
});

// STABLE: Sequential operations for order-dependent logic
it('sequential updates', async () => {
  await updateUser({ id: 1, count: 1 });
  await updateUser({ id: 1, count: 2 });
  expect((await getUser(1)).count).toBe(2);
});
```

### 3.2 Event Handling Race Conditions

**Search for:**
```
Grep: \.on\(|\.emit\(|addEventListener|removeEventListener|EventEmitter|pubsub
```

**Check for:**
- [ ] Event handlers properly setup before triggering
- [ ] No timing assumptions for event delivery
- [ ] Proper cleanup of event handlers

**Flaky pattern:**

```typescript
// FLAKY: Event handler may not be registered in time
it('handles event', () => {
  let received = false;
  emitter.on('data', () => { received = true; });
  emitter.emit('data');  // May fire before handler is registered
  expect(received).toBe(true);
});
```

### 3.3 Parallel Test Execution

**Search for:**
```
Grep: describe\.concurrent|test\.concurrent|--parallel|--workers|pytest-xdist
```

**Check for:**
- [ ] Tests don't conflict when run in parallel
- [ ] No shared resources (ports, files, database)
- [ ] No global state modifications

---

## 4. External Dependencies

### 4.1 Network Calls

**Search for:**
```
Grep: fetch\(|axios\.|http\.|request\(|\.get\(|\.post\(|urllib|requests\.
```

**Check for:**
- [ ] External APIs mocked
- [ ] No real network calls in unit tests
- [ ] Retry logic doesn't make tests flaky

**Flaky patterns:**

```typescript
// FLAKY: Real network call
it('fetches user data', async () => {
  const user = await fetchUser('123');  // Real API call!
  expect(user.name).toBe('John');
});

// FLAKY: Unreliable external service
it('sends notification', async () => {
  const result = await sendSMS('+1234567890', 'Hello');
  expect(result.success).toBe(true);  // May fail if service is down
});
```

**Stable patterns:**

```typescript
// STABLE: Mocked network
it('fetches user data', async () => {
  mockApi.onGet('/users/123').reply(200, { name: 'John' });

  const user = await fetchUser('123');
  expect(user.name).toBe('John');
});

// STABLE: Mocked external service
it('sends notification', async () => {
  jest.spyOn(smsService, 'send').mockResolvedValue({ success: true });

  const result = await sendSMS('+1234567890', 'Hello');
  expect(result.success).toBe(true);
});
```

### 4.2 Database Connections

**Search for:**
```
Grep: connect\(|createConnection|mongoose\.connect|Pool\(|getConnection
```

**Check for:**
- [ ] Connection pooling handled
- [ ] Database available during tests
- [ ] Proper connection cleanup

### 4.3 External Services

**Search for:**
```
Grep: redis|memcached|elasticsearch|kafka|rabbitmq|s3|dynamodb|firebase
```

**Check for:**
- [ ] External services mocked or use test containers
- [ ] No dependency on service availability
- [ ] Test containers properly started/stopped

---

## 5. Random Data Issues

### 5.1 Random Value Generation

**Search for:**
```
Grep: Math\.random\(\)|random\.|Random\(\)|uuid|faker|chance|nanoid
```

**Check for:**
- [ ] Random seeds used for reproducibility
- [ ] Tests don't depend on specific random values
- [ ] Edge cases with random data handled

**Flaky patterns:**

```typescript
// FLAKY: Random test data with assertions
it('generates username', () => {
  const username = generateUsername();
  expect(username).toBe('user_12345');  // Random, will change!
});

// FLAKY: Random order affects result
it('shuffles array', () => {
  const result = shuffle([1, 2, 3]);
  expect(result[0]).toBe(3);  // Random order!
});
```

**Stable patterns:**

```typescript
// STABLE: Test format, not value
it('generates username with correct format', () => {
  const username = generateUsername();
  expect(username).toMatch(/^user_\d{5}$/);
});

// STABLE: Seed random for reproducibility
it('shuffles array deterministically with seed', () => {
  seedRandom(12345);
  const result = shuffle([1, 2, 3]);
  expect(result).toEqual([2, 3, 1]);  // Same every time with seed
});

// STABLE: Test properties, not exact values
it('shuffles array', () => {
  const input = [1, 2, 3];
  const result = shuffle(input);
  expect(result).toHaveLength(3);
  expect(result).toContain(1);
  expect(result).toContain(2);
  expect(result).toContain(3);
});
```

### 5.2 UUID/ID Generation

**Search for:**
```
Grep: uuid\(\)|uuidv4\(\)|nanoid\(\)|ObjectId\(\)|generateId
```

**Check for:**
- [ ] IDs mocked when needed for assertions
- [ ] Tests don't assert exact ID values
- [ ] ID format validated, not value

---

## 6. Environment Dependencies

### 6.1 Environment Variables

**Search for:**
```
Grep: process\.env|os\.environ|System\.getenv|ENV\[|getenv\(
```

**Check for:**
- [ ] Environment variables set in test setup
- [ ] No dependency on developer's local env
- [ ] Sensitive values not required

**Flaky patterns:**

```typescript
// FLAKY: Depends on local environment
it('connects to database', () => {
  const url = process.env.DATABASE_URL;  // May not be set
  expect(connect(url)).toBeTruthy();
});
```

**Stable patterns:**

```typescript
// STABLE: Environment set in test
beforeEach(() => {
  process.env.DATABASE_URL = 'postgres://test:test@localhost/test';
});

afterEach(() => {
  delete process.env.DATABASE_URL;
});

it('connects to database', () => {
  const url = process.env.DATABASE_URL;
  expect(connect(url)).toBeTruthy();
});
```

### 6.2 System-Specific Behavior

**Search for:**
```
Grep: process\.platform|os\.name|navigator\.platform|os\.arch|runtime\.GOOS
```

**Check for:**
- [ ] Tests work on all platforms (Windows, Mac, Linux)
- [ ] Path separators handled correctly
- [ ] Line endings handled correctly

**Flaky patterns:**

```typescript
// FLAKY: Platform-specific path
it('reads config', () => {
  const path = '/home/user/.config/app.json';  // Won't work on Windows
  expect(readConfig(path)).toBeDefined();
});
```

### 6.3 Port/Resource Conflicts

**Search for:**
```
Grep: listen\(|:\d{4}|port\s*=|PORT|localhost:|127\.0\.0\.1:
```

**Check for:**
- [ ] Dynamic port allocation
- [ ] No hardcoded ports that may conflict
- [ ] Proper cleanup of server resources

**Flaky patterns:**

```typescript
// FLAKY: Hardcoded port
it('starts server', async () => {
  const server = await startServer(3000);  // May already be in use
  expect(server.isRunning()).toBe(true);
});
```

**Stable patterns:**

```typescript
// STABLE: Dynamic port
it('starts server', async () => {
  const server = await startServer(0);  // OS assigns available port
  const port = server.address().port;
  expect(server.isRunning()).toBe(true);
  await server.close();
});
```

---

## 7. Async Timing Issues

### 7.1 Polling/Retry Logic

**Search for:**
```
Grep: waitFor|waitUntil|poll|retry|eventually|waitForElement
```

**Check for:**
- [ ] Reasonable timeout values
- [ ] Proper polling intervals
- [ ] Timeout handling tested

**Flaky patterns:**

```typescript
// FLAKY: Fixed short timeout
it('waits for element', async () => {
  await waitForElement('.button', { timeout: 100 });  // Too short!
});

// FLAKY: No timeout
it('waits for condition', async () => {
  while (!isReady()) {
    await sleep(10);  // May loop forever!
  }
});
```

**Stable patterns:**

```typescript
// STABLE: Reasonable timeout with waitFor
it('waits for element', async () => {
  await waitFor(() => {
    expect(screen.getByRole('button')).toBeVisible();
  }, { timeout: 5000 });
});
```

### 7.2 Animation/Transition Timing

**Search for:**
```
Grep: animation|transition|animate|requestAnimationFrame|setTimeout.*style
```

**Check for:**
- [ ] Animations disabled in tests
- [ ] No assertions on intermediate states
- [ ] Proper wait for animation completion

---

## 8. Framework-Specific Flakiness

### Jest/Vitest

```typescript
// Common flaky patterns
jest.setTimeout(5000);  // May not be enough on slow CI
jest.useFakeTimers();   // Must be matched with useRealTimers
```

**Check for:**
- [ ] Proper timer restoration
- [ ] Adequate test timeouts
- [ ] Mock restoration in afterEach

### pytest

```python
# Common flaky patterns
@pytest.mark.timeout(1)  # May be too short
monkeypatch.setenv(...)  # Must be in test scope
```

**Check for:**
- [ ] Fixture scope appropriate
- [ ] Async tests use pytest-asyncio correctly
- [ ] Monkeypatches properly scoped

### Go testing

```go
// Common flaky patterns
time.Sleep(time.Millisecond * 100)  // Arbitrary delay
go func() { ... }()  // Goroutine may not complete
```

**Check for:**
- [ ] Proper goroutine synchronization
- [ ] Channel draining
- [ ] Context cancellation tested

### JUnit

```java
// Common flaky patterns
Thread.sleep(1000);  // Arbitrary delay
@BeforeClass static void setup()  // Shared state
```

**Check for:**
- [ ] Proper test lifecycle
- [ ] No static mutable state
- [ ] Async completion properly awaited

---

## 9. Severity Classification

### Critical
- Tests that fail >10% of runs
- Order-dependent tests (fail when run in isolation)
- Tests depending on real external services
- Race conditions in assertions

### High
- Time-dependent tests without mocking
- Network-dependent tests without mocking
- Hardcoded ports/resources
- Missing async/await

### Medium
- Random data affecting assertions
- Environment variable dependencies
- Slow timeouts that may fail on CI
- Platform-specific tests

### Low
- Minor timing sensitivities
- Occasionally slow tests
- Verbose cleanup warnings
- Non-critical random values

---

## 10. Detection Commands

### Run Tests Multiple Times

```bash
# Jest/Vitest
for i in {1..10}; do npm test; done

# pytest
pytest --count=10

# Go
go test -count=10 ./...

# JUnit (Maven)
mvn test -Dsurefire.rerunFailingTestsCount=3
```

### Run Tests in Random Order

```bash
# Jest
jest --randomize

# pytest
pytest --random-order

# Go
go test -shuffle=on ./...
```

### Run Tests in Isolation

```bash
# Jest
jest --runInBand  # Sequential
jest --testNamePattern="specific test"

# pytest
pytest test_file.py::test_specific -x
```

---

## 11. Output Format

For each finding:

```
FINDING: [FLAKY-XX] [Flakiness Type]
SEVERITY: Critical|High|Medium|Low
CATEGORY: Flaky
FILE: path/to/test.ts:lineNumber
DESCRIPTION: Why this test may be flaky
SYMPTOMS: How flakiness manifests
CODE:
```typescript
// Flaky test code
```
ROOT_CAUSE: Underlying cause of non-determinism
RECOMMENDATION: How to make the test reliable
FIXED_CODE:
```typescript
// Stable version
```
```

---

## 12. Checklist Summary

### Time Dependencies
- [ ] No real Date/Time usage in assertions
- [ ] Timers mocked with fake timers
- [ ] No arbitrary sleep delays
- [ ] Time zones handled correctly

### Order Dependencies
- [ ] Each test runs independently
- [ ] No shared mutable state
- [ ] Database reset between tests
- [ ] Files cleaned up after tests

### Race Conditions
- [ ] All promises awaited
- [ ] Event handlers set up before triggers
- [ ] Parallel tests don't conflict
- [ ] Proper synchronization primitives

### External Dependencies
- [ ] Network calls mocked
- [ ] External services mocked
- [ ] Database connections stable
- [ ] No real service dependencies

### Random Data
- [ ] Random values not asserted exactly
- [ ] Seeds used for reproducibility when needed
- [ ] Format/pattern tested, not values

### Environment
- [ ] Environment variables set in tests
- [ ] Cross-platform compatibility
- [ ] Dynamic resource allocation (ports, files)
- [ ] CI environment considered
