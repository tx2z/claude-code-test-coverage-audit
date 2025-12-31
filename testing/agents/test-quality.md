---
description: "[Internal] Test quality agent - use /test-coverage-audit instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Test Quality Agent (TEST02)

Analyze test code quality, patterns, and maintainability. Evaluate how well tests are written, not just what they cover.

---

## 1. Test Naming Quality

### 1.1 Descriptive Test Names

**Search for test definitions:**
```
Grep: it\s*\(\s*['"`]|test\s*\(\s*['"`]|def\s+test_|func\s+Test
```

**Good naming patterns:**
- Describes the scenario being tested
- Indicates expected outcome
- Uses consistent format (given/when/then, should, etc.)

**Check for:**
- [ ] Test names describe behavior, not implementation
- [ ] Names are readable as sentences
- [ ] Consistent naming convention across suite
- [ ] No generic names like "test1", "works", "basic test"

**Bad patterns:**

```typescript
// BAD: Non-descriptive names
it('test1', () => { ... });
it('works', () => { ... });
it('should work correctly', () => { ... });  // Too vague
test('calculator', () => { ... });  // What about it?
```

**Good patterns:**

```typescript
// GOOD: Descriptive behavior-focused names
it('should return zero when both operands are zero', () => { ... });
it('should throw InvalidInputError when divisor is zero', () => { ... });
it('calculates compound interest correctly for 5-year term', () => { ... });

// GOOD: Given-When-Then format
describe('given a logged-in user', () => {
  describe('when accessing admin panel', () => {
    it('then should redirect to unauthorized page', () => { ... });
  });
});
```

**Scoring:**
- All tests well-named: Full points
- >80% well-named: -1 point
- 50-80% well-named: -3 points
- <50% well-named: -5 points

### 1.2 Describe/Context Block Organization

**Search for:**
```
Grep: describe\s*\(\s*['"`]|context\s*\(\s*['"`]
```

**Check for:**
- [ ] Logical grouping of related tests
- [ ] Nested describes for sub-scenarios
- [ ] Clear hierarchy of test organization

**Bad pattern:**

```typescript
// BAD: Flat structure, no organization
describe('UserService', () => {
  it('creates user', () => { ... });
  it('fails on invalid email', () => { ... });
  it('updates user', () => { ... });
  it('fails on missing name', () => { ... });
});
```

**Good pattern:**

```typescript
// GOOD: Organized by method and scenario
describe('UserService', () => {
  describe('createUser', () => {
    describe('with valid input', () => {
      it('creates and returns the user', () => { ... });
      it('hashes the password before saving', () => { ... });
    });

    describe('with invalid input', () => {
      it('throws ValidationError for invalid email', () => { ... });
      it('throws ValidationError for missing name', () => { ... });
    });
  });

  describe('updateUser', () => {
    // Similar structure
  });
});
```

---

## 2. Arrange-Act-Assert Pattern

### 2.1 AAA Structure Detection

**For each test, analyze structure:**

**Check for:**
- [ ] Clear separation of setup (Arrange)
- [ ] Single action being tested (Act)
- [ ] Explicit assertions (Assert)
- [ ] No mixing of concerns

**Bad patterns:**

```typescript
// BAD: Mixed concerns, no clear structure
it('processes order', () => {
  const user = new User();
  user.name = 'John';
  expect(user.name).toBe('John');
  const order = new Order(user);
  order.addItem({ id: 1, price: 10 });
  order.addItem({ id: 2, price: 20 });
  const result = order.process();
  expect(result.total).toBe(30);
  expect(result.status).toBe('processed');
  expect(user.orders.length).toBe(1);
});

// BAD: Assert before Act
it('validates input', () => {
  expect(validator).toBeDefined();  // Assert before Act
  const result = validator.validate(input);
  expect(result.valid).toBe(true);
});
```

**Good patterns:**

```typescript
// GOOD: Clear AAA structure
it('calculates order total correctly', () => {
  // Arrange
  const user = createTestUser();
  const order = new Order(user);
  order.addItem({ id: 1, price: 10 });
  order.addItem({ id: 2, price: 20 });

  // Act
  const result = order.process();

  // Assert
  expect(result.total).toBe(30);
  expect(result.status).toBe('processed');
});
```

### 2.2 Single Responsibility in Tests

**Check for:**
- [ ] Each test verifies one behavior
- [ ] No multiple unrelated assertions
- [ ] Test name matches what is asserted

**Bad pattern:**

```typescript
// BAD: Testing multiple behaviors
it('handles user operations', () => {
  const user = createUser();
  expect(user.isActive).toBe(true);

  user.deactivate();
  expect(user.isActive).toBe(false);

  user.delete();
  expect(user.isDeleted).toBe(true);
});
```

---

## 3. Test Isolation

### 3.1 Shared State Detection

**Search for:**
```
Grep: let\s+\w+\s*[;:]|var\s+\w+\s*[;=]|beforeAll\s*\(|@BeforeClass
```

**Check for:**
- [ ] No mutable shared state between tests
- [ ] Each test can run independently
- [ ] No test order dependencies
- [ ] beforeEach/setUp properly resets state

**Bad patterns:**

```typescript
// BAD: Shared mutable state
describe('UserService', () => {
  let user: User;  // Shared between tests!

  beforeAll(() => {
    user = createUser();
  });

  it('activates user', () => {
    user.activate();
    expect(user.isActive).toBe(true);
  });

  it('deactivates user', () => {
    user.deactivate();  // Depends on previous test!
    expect(user.isActive).toBe(false);
  });
});
```

**Good patterns:**

```typescript
// GOOD: Isolated tests with fresh state
describe('UserService', () => {
  let user: User;

  beforeEach(() => {
    user = createUser();  // Fresh user for each test
  });

  it('activates user', () => {
    user.activate();
    expect(user.isActive).toBe(true);
  });

  it('deactivates user', () => {
    user.deactivate();
    expect(user.isActive).toBe(false);
  });
});
```

### 3.2 Global State Pollution

**Search for:**
```
Grep: global\.|window\.|process\.env|globalThis
```

**Check for:**
- [ ] Global state restored after tests
- [ ] Environment variables properly mocked
- [ ] No persistent side effects

---

## 4. Mock Usage Appropriateness

### 4.1 Over-Mocking Detection

**Search for:**
```
Grep: jest\.mock\(|vi\.mock\(|@Mock|mock\(|patch\(|Mock\(\)
```

**Check for:**
- [ ] Not mocking the unit under test
- [ ] Not mocking simple data structures
- [ ] Mocks have realistic behavior
- [ ] Mock return values match real types

**Bad patterns:**

```typescript
// BAD: Mocking the thing being tested
jest.mock('./calculator');
import { Calculator } from './calculator';

it('calculates', () => {
  (Calculator as jest.Mock).mockReturnValue(42);
  expect(Calculator()).toBe(42);  // Testing the mock, not the code!
});

// BAD: Over-mocking simple operations
jest.mock('lodash');  // Don't mock utility libraries
jest.mock('./types');  // Don't mock type definitions
```

**Good patterns:**

```typescript
// GOOD: Mock external dependencies, not internal logic
import { ExternalApi } from './external-api';
import { Calculator } from './calculator';

jest.mock('./external-api');

it('uses external data for calculation', () => {
  (ExternalApi.getData as jest.Mock).mockResolvedValue({ rate: 1.5 });

  const calculator = new Calculator(new ExternalApi());
  const result = await calculator.calculateWithRate(100);

  expect(result).toBe(150);
});
```

### 4.2 Mock Verification

**Check for:**
- [ ] Mocks are verified (toHaveBeenCalled)
- [ ] Mock arguments are verified
- [ ] Mock call count is verified when relevant

**Missing verification pattern:**

```typescript
// BAD: No verification of mock interaction
it('saves user', async () => {
  mockDb.save.mockResolvedValue({ id: 1 });

  await userService.createUser(userData);
  // Missing: expect(mockDb.save).toHaveBeenCalledWith(...)
});
```

---

## 5. Assertion Quality

### 5.1 Specific vs Vague Assertions

**Search for:**
```
Grep: expect\(|assert|should\.|toBe|toEqual|assertEquals
```

**Check for:**
- [ ] Assertions verify specific values
- [ ] No assertions on just "truthy" when specific value known
- [ ] Error messages are specific
- [ ] Assertions match test name

**Bad patterns:**

```typescript
// BAD: Vague assertions
expect(result).toBeTruthy();  // What value?
expect(user).toBeDefined();   // But is it correct?
expect(list.length).toBeGreaterThan(0);  // How many expected?
expect(error).toBeTruthy();   // What error?

// BAD: Incomplete assertions
expect(result).toEqual(expect.any(Object));  // Object with what properties?
```

**Good patterns:**

```typescript
// GOOD: Specific assertions
expect(result).toBe(42);
expect(user).toEqual({
  id: expect.any(String),
  name: 'John Doe',
  email: 'john@example.com'
});
expect(list).toHaveLength(3);
expect(error).toBeInstanceOf(ValidationError);
expect(error.message).toContain('email is required');
```

### 5.2 Missing Assertions

**Search for tests without assertions:**
```
Grep: it\s*\(\s*['"`][^'"`]+['"`]\s*,\s*\([^)]*\)\s*=>\s*\{[^}]*\}
```

**Verify each test has at least one assertion**

**Bad pattern:**

```typescript
// BAD: No assertions
it('creates user', async () => {
  await userService.createUser({ name: 'John' });
  // No expect() - what is this testing?
});
```

### 5.3 Assertion Count

**Check for:**
- [ ] Reasonable number of assertions per test (1-5 typically)
- [ ] Related assertions grouped logically
- [ ] No duplicate assertions

---

## 6. Test Readability

### 6.1 Test Length

**Check for:**
- [ ] Tests are concise (<50 lines)
- [ ] Complex setup extracted to helpers
- [ ] No excessive nesting

**Bad pattern:**

```typescript
// BAD: Too long and complex
it('processes complex order', () => {
  const warehouse = new Warehouse();
  warehouse.addItem({ sku: 'A', qty: 100 });
  warehouse.addItem({ sku: 'B', qty: 50 });
  // ... 50 more lines of setup
  const order = new Order();
  order.addLine({ sku: 'A', qty: 5 });
  // ... 20 more lines
  expect(result.status).toBe('complete');
});
```

**Good pattern:**

```typescript
// GOOD: Concise with helpers
it('processes complex order', () => {
  const warehouse = createStockedWarehouse();
  const order = createMultiItemOrder();

  const result = orderProcessor.process(order, warehouse);

  expect(result.status).toBe('complete');
});
```

### 6.2 Helper Function Usage

**Search for:**
```
Grep: function\s+create|const\s+create|Factory|Builder|fixture
```

**Check for:**
- [ ] Test factories/builders for complex objects
- [ ] Reusable setup functions
- [ ] No copy-paste setup code

---

## 7. Magic Values

### 7.1 Unexplained Constants

**Search for:**
```
Grep: expect\(.*\)\.(toBe|toEqual)\s*\(\s*\d+|expect\(.*\)\.(toBe|toEqual)\s*\(\s*['"`][^'"`]+['"`]
```

**Check for:**
- [ ] Named constants for magic numbers
- [ ] Comments explaining non-obvious values
- [ ] Test data defined at top of test

**Bad patterns:**

```typescript
// BAD: Magic values
it('calculates tax', () => {
  expect(calculateTax(100)).toBe(8.25);  // Why 8.25?
});

it('validates age', () => {
  expect(isAdult(17)).toBe(false);
  expect(isAdult(18)).toBe(true);  // Why 18?
});
```

**Good patterns:**

```typescript
// GOOD: Named constants with context
const TAX_RATE = 0.0825;  // 8.25% California state tax
const ADULT_AGE_THRESHOLD = 18;  // Legal adult age in US

it('calculates California state tax', () => {
  const price = 100;
  const expectedTax = price * TAX_RATE;

  expect(calculateTax(price)).toBe(expectedTax);
});

it('validates adult age threshold', () => {
  expect(isAdult(ADULT_AGE_THRESHOLD - 1)).toBe(false);
  expect(isAdult(ADULT_AGE_THRESHOLD)).toBe(true);
});
```

---

## 8. Test Data Management

### 8.1 Hardcoded Test Data

**Check for:**
- [ ] Test data is realistic
- [ ] Sensitive data not used (real emails, phones)
- [ ] Edge case data explicitly labeled
- [ ] Test data reusable across tests

**Bad patterns:**

```typescript
// BAD: Real-looking data
it('sends email', () => {
  sendEmail('john.smith@gmail.com', 'Hello');  // Real email?
});

// BAD: Scattered inline data
it('test 1', () => {
  expect(processUser({ name: 'John', age: 25 })).toBe(true);
});
it('test 2', () => {
  expect(processUser({ name: 'Jane', age: 30 })).toBe(true);  // Duplicated pattern
});
```

**Good patterns:**

```typescript
// GOOD: Obvious test data with factories
const testUser = createTestUser({ name: 'Test User', email: 'test@example.com' });

// GOOD: Named edge case data
const EDGE_CASES = {
  emptyName: { name: '', age: 25 },
  maxAge: { name: 'Elder', age: 150 },
  minAge: { name: 'Infant', age: 0 },
};
```

### 8.2 Fixture Organization

**Search for:**
```
Glob: **/__fixtures__/*, **/fixtures/*, **/*.fixture.ts
```

**Check for:**
- [ ] Fixtures are organized by domain
- [ ] Fixtures are typed (not `any`)
- [ ] Fixtures are documented

---

## 9. Setup/Teardown Patterns

### 9.1 Proper Lifecycle Hooks

**Search for:**
```
Grep: beforeEach|afterEach|beforeAll|afterAll|setUp|tearDown|@Before|@After
```

**Check for:**
- [ ] Resources properly cleaned up
- [ ] Database state reset
- [ ] Mocks cleared between tests
- [ ] No async cleanup issues

**Bad patterns:**

```typescript
// BAD: Missing cleanup
beforeEach(() => {
  mockServer.start();
  // afterEach should stop the server!
});

// BAD: Async cleanup issue
afterEach(() => {
  database.cleanup();  // Missing await!
});
```

**Good patterns:**

```typescript
// GOOD: Proper cleanup
let mockServer: MockServer;

beforeEach(async () => {
  mockServer = await MockServer.start();
});

afterEach(async () => {
  await mockServer.stop();
  jest.clearAllMocks();
});
```

### 9.2 Excessive Setup

**Check for:**
- [ ] Setup is minimal for each test
- [ ] Shared setup only for truly common needs
- [ ] No "kitchen sink" setup

---

## 10. Severity Classification

### Critical
- Tests without any assertions
- Tests that test the mock instead of the code
- Shared mutable state between tests
- Tests that always pass (or always fail)

### High
- Vague assertions (toBeTruthy on specific values)
- Over-mocking internal logic
- Missing error case assertions
- Non-descriptive test names

### Medium
- Magic values without explanation
- Long test functions (>50 lines)
- Inconsistent naming conventions
- Missing cleanup in teardown

### Low
- Missing AAA comments
- Suboptimal test organization
- Slightly verbose test data
- Minor naming inconsistencies

---

## 11. Quality Score Calculation

**Scoring rubric:**

| Criteria | Weight | Scoring |
|----------|--------|---------|
| Naming Quality | 15% | 0-15 points |
| AAA Pattern | 15% | 0-15 points |
| Test Isolation | 20% | 0-20 points |
| Assertion Quality | 20% | 0-20 points |
| Mock Appropriateness | 15% | 0-15 points |
| Readability | 10% | 0-10 points |
| Test Data | 5% | 0-5 points |

**Deductions per finding:**
- Critical: -5 points
- High: -3 points
- Medium: -1 point
- Low: -0.5 points

---

## 12. Output Format

For each finding:

```
FINDING: [QUAL-XX] [Issue Title]
SEVERITY: Critical|High|Medium|Low
CATEGORY: Quality
FILE: path/to/test.ts:lineNumber
DESCRIPTION: What the quality issue is and why it matters
CODE:
```typescript
// Problematic test code
```
RECOMMENDATION: How to improve the test
IMPROVED_CODE:
```typescript
// Better version
```
```

---

## 13. Framework-Specific Quality Checks

### Jest/Vitest

```typescript
// Check for proper async handling
Grep: it\s*\(\s*['"`][^'"`]+['"`]\s*,\s*async|test\s*\(\s*['"`][^'"`]+['"`]\s*,\s*async

// Check for done callback (prefer async/await)
Grep: \(\s*done\s*\)|done\s*\(\s*\)
```

### pytest

```python
# Check for proper fixtures
Grep: @pytest\.fixture|def\s+\w+\([^)]*request

# Check for parametrized tests
Grep: @pytest\.mark\.parametrize
```

### JUnit

```java
// Check for assertions
Grep: @Test|assertEquals|assertTrue|assertThat

// Check for proper exceptions
Grep: @Test\s*\(\s*expected\s*=|assertThrows
```

---

## 14. Checklist Summary

### Naming
- [ ] Tests have descriptive names
- [ ] Consistent naming convention
- [ ] Names describe behavior, not implementation

### Structure
- [ ] Clear AAA pattern
- [ ] Single responsibility per test
- [ ] Proper describe/context grouping

### Isolation
- [ ] No shared mutable state
- [ ] Each test runs independently
- [ ] Proper setup/teardown

### Assertions
- [ ] Specific, not vague
- [ ] Every test has assertions
- [ ] Error messages are clear

### Mocking
- [ ] Only mock external dependencies
- [ ] Mocks are verified
- [ ] No over-mocking

### Readability
- [ ] Concise tests (<50 lines)
- [ ] Helper functions for complex setup
- [ ] No magic values
