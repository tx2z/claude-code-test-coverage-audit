---
description: "[Internal] Coverage gaps agent - use /test-coverage-audit instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep, Bash(npm test:*), Bash(pytest:*)
---

# Coverage Gaps Agent (TEST01)

Identify untested code beyond simple line coverage metrics. Focus on semantic coverage: functions, branches, error paths, edge cases, and critical business logic.

---

## 1. Untested Functions and Methods

### 1.1 JavaScript/TypeScript Function Detection

**Search for exported functions:**
```
Grep: export\s+(async\s+)?function\s+\w+|export\s+const\s+\w+\s*=\s*(async\s+)?\(|export\s+class\s+\w+
Glob: src/**/*.ts, src/**/*.js, lib/**/*.ts, lib/**/*.js
```

**Search for class methods:**
```
Grep: (public|private|protected)?\s*(async\s+)?\w+\s*\([^)]*\)\s*(\:\s*\w+)?\s*\{
Glob: src/**/*.ts
```

**Cross-reference with tests:**
```
Glob: **/*.test.ts, **/*.spec.ts, **/__tests__/**/*.ts
Grep: describe\(|it\(|test\(
```

**For each function/method, verify:**
- [ ] Has at least one test that exercises it
- [ ] Test actually calls the function (not just imports)
- [ ] Return value is verified in test

**Detection patterns for untested code:**

```typescript
// UNTESTED: Function exists but no test calls it
// src/utils/calculate.ts
export function calculateDiscount(price: number, percentage: number): number {
  return price * (1 - percentage / 100);
}

// Check: No test file contains "calculateDiscount" in an it/test block
```

**Severity mapping:**
- Exported/public functions: Critical
- Private methods in complex classes: High
- Internal utility functions: Medium
- Deprecated functions: Low

### 1.2 Python Function Detection

**Search for functions:**
```
Grep: ^def\s+\w+\(|^async\s+def\s+\w+\(
Glob: **/*.py
```

**Search for class methods:**
```
Grep: ^\s+def\s+\w+\(self|^\s+async\s+def\s+\w+\(self
Glob: **/*.py
```

**Cross-reference with tests:**
```
Glob: **/test_*.py, **/*_test.py, tests/**/*.py
Grep: def\s+test_
```

### 1.3 Go Function Detection

**Search for functions:**
```
Grep: ^func\s+\w+\(|^func\s+\(\w+\s+\*?\w+\)\s+\w+\(
Glob: **/*.go
```

**Cross-reference with tests:**
```
Glob: **/*_test.go
Grep: func\s+Test\w+\(
```

### 1.4 PHP Function Detection

**Search for methods:**
```
Grep: (public|protected|private)\s+(static\s+)?function\s+\w+
Glob: **/*.php
```

**Cross-reference with tests:**
```
Glob: **/Test*.php, **/*Test.php
Grep: function\s+test\w+|@test
```

### 1.5 Java Function Detection

**Search for methods:**
```
Grep: (public|protected|private)\s+\w+\s+\w+\s*\(
Glob: **/*.java
```

**Cross-reference with tests:**
```
Glob: **/*Test.java, **/Test*.java
Grep: @Test|void\s+test\w+
```

### 1.6 Rust Function Detection

**Search for functions:**
```
Grep: pub\s+fn\s+\w+|pub\s+async\s+fn\s+\w+
Glob: **/*.rs
```

**Cross-reference with tests:**
```
Grep: #\[test\]|#\[tokio::test\]
Glob: **/*.rs
```

---

## 2. Untested Branch Paths

### 2.1 If/Else Branch Analysis

**Search for conditionals:**
```
Grep: if\s*\(|else\s*\{|else\s+if|switch\s*\(|case\s+
```

**For each conditional, check:**
- [ ] Both true and false branches are tested
- [ ] All switch cases have tests
- [ ] Default case is tested

**Vulnerable patterns:**

```typescript
// UNTESTED BRANCH: Only happy path tested
function processOrder(order: Order): Result {
  if (order.items.length === 0) {
    return { error: 'Empty order' };  // <-- Often untested
  }

  if (order.total > 10000) {
    return { error: 'Limit exceeded' };  // <-- Often untested
  }

  return { success: true, orderId: generateId() };  // <-- Usually tested
}
```

**Detection strategy:**
1. Find all if statements
2. Check if tests exercise both branches
3. Look for coverage gaps in else clauses

### 2.2 Ternary Operator Coverage

**Search for ternaries:**
```
Grep: \?\s*[^:]+\s*:
```

**Check both outcomes are tested**

### 2.3 Optional Chaining and Nullish Coalescing

**Search for:**
```
Grep: \?\.|??|&&\s*\w+\(
```

**Verify null/undefined paths are tested**

---

## 3. Untested Error Paths

### 3.1 Try-Catch Blocks

**Search for error handling:**
```
Grep: try\s*\{|catch\s*\(|\.catch\(|throw\s+new
```

**For each try-catch, verify:**
- [ ] Error case is explicitly tested
- [ ] Test forces the exception to occur
- [ ] Error message/type is verified

**Untested pattern:**

```typescript
// UNTESTED: Catch block never exercised
async function fetchUser(id: string): Promise<User> {
  try {
    const response = await api.get(`/users/${id}`);
    return response.data;
  } catch (error) {
    logger.error('Failed to fetch user', error);  // <-- Untested
    throw new UserNotFoundError(id);               // <-- Untested
  }
}
```

### 3.2 Promise Rejections

**Search for:**
```
Grep: \.then\(.*\.catch\(|Promise\.reject|reject\(
```

**Verify rejection paths are tested**

### 3.3 Error Throwing

**Search for:**
```
Grep: throw\s+new|raise\s+\w+Error|panic\(|return\s+.*[Ee]rror
```

**For each throw statement:**
- [ ] Test exists that causes this throw
- [ ] Test verifies the error type
- [ ] Test verifies the error message (if critical)

---

## 4. Untested Edge Cases

### 4.1 Boundary Values

**For each numeric parameter, check tests for:**
- [ ] Zero value
- [ ] Negative value
- [ ] Maximum value
- [ ] Minimum value
- [ ] Off-by-one (n-1, n+1)

**Search for numeric operations:**
```
Grep: >\s*0|<\s*\d+|>=|<=|===\s*\d+
```

**Untested pattern:**

```typescript
// UNTESTED BOUNDARIES
function paginate(items: any[], page: number, pageSize: number) {
  const start = (page - 1) * pageSize;
  return items.slice(start, start + pageSize);
}

// Missing tests:
// - page = 0 (invalid)
// - page = -1 (negative)
// - pageSize = 0 (empty page)
// - page > totalPages (out of bounds)
```

### 4.2 Empty Collections

**Search for collection operations:**
```
Grep: \.length|\.size\(\)|\.isEmpty|\.count\(|len\(
```

**Verify tests for:**
- [ ] Empty array/list
- [ ] Single element
- [ ] Maximum size

### 4.3 Null/Undefined Handling

**Search for:**
```
Grep: null|undefined|nil|None|\.isNullOrEmpty
```

**Verify null cases are tested**

### 4.4 String Edge Cases

**For string parameters, check:**
- [ ] Empty string ""
- [ ] Whitespace-only " "
- [ ] Very long strings
- [ ] Special characters
- [ ] Unicode characters

---

## 5. Missing Integration Tests

### 5.1 Component Interactions

**Search for dependencies:**
```
Grep: constructor\s*\([^)]*private|@Inject|@Autowired|inject\(
```

**For each service with dependencies:**
- [ ] Integration test exists with real (not mocked) dependencies
- [ ] Database interactions are tested with real DB
- [ ] External service calls have integration tests

### 5.2 API Endpoint Coverage

**Search for route definitions:**
```
Grep: @Get\(|@Post\(|@Put\(|@Delete\(|@Patch\(|app\.get\(|app\.post\(|router\.\w+\(
```

**For each endpoint:**
- [ ] HTTP test exists (supertest, httptest, etc.)
- [ ] Request validation is tested
- [ ] Response format is verified
- [ ] Error responses are tested

**Untested pattern:**

```typescript
// API endpoint without test
@Post('/users')
async createUser(@Body() dto: CreateUserDto): Promise<User> {
  return this.userService.create(dto);
}

// Missing: POST /users integration test
```

### 5.3 Database Operations

**Search for:**
```
Grep: \.save\(|\.create\(|\.update\(|\.delete\(|\.findOne\(|INSERT|UPDATE|DELETE
```

**Verify database operations have integration tests**

---

## 6. UI Component Testing Gaps

### 6.1 React Components

**Search for:**
```
Glob: src/**/*.tsx, src/**/*.jsx
Grep: export\s+(default\s+)?function\s+\w+|export\s+const\s+\w+.*=.*\(
```

**For each component, check:**
- [ ] Render test exists
- [ ] User interactions are tested
- [ ] Props variations are tested
- [ ] Loading/error states are tested

### 6.2 Angular Components

**Search for:**
```
Glob: **/*.component.ts
Grep: @Component
```

**For each component, verify:**
- [ ] ComponentFixture test exists
- [ ] Template bindings are tested
- [ ] Event handlers are tested

### 6.3 Vue Components

**Search for:**
```
Glob: **/*.vue
Grep: export\s+default|defineComponent
```

---

## 7. Critical Path Analysis

### 7.1 Business-Critical Functions

**Identify critical paths by searching for:**
- Payment/billing code: `payment|billing|charge|invoice|subscription`
- Authentication: `login|logout|authenticate|authorize|password`
- Data mutations: `create|update|delete|save|remove`
- Security: `encrypt|decrypt|hash|verify|validate`

**For each critical function:**
- [ ] Has comprehensive test coverage
- [ ] Edge cases are covered
- [ ] Error scenarios are tested
- [ ] Security paths are verified

### 7.2 High-Impact Areas

**Priority order for testing:**
1. Authentication/Authorization
2. Payment processing
3. Data integrity operations
4. User-facing features
5. API endpoints
6. Background jobs
7. Utility functions

---

## 8. Severity Classification

### Critical
- Public API endpoints without any tests
- Authentication/Authorization logic untested
- Payment/billing code untested
- Data mutation operations untested
- Security-critical functions untested

### High
- Error handlers never exercised
- Important branch paths untested
- Integration points untested
- Core business logic gaps

### Medium
- Edge cases not covered
- Boundary conditions missing
- Secondary code paths untested
- UI component interactions

### Low
- Utility functions untested
- Deprecated code untested
- Internal-only functions
- Low-traffic code paths

---

## 9. Suggested Test Generation

For each gap, provide a suggested test case:

### Template: Unit Test

```typescript
describe('[FunctionName]', () => {
  describe('when [condition]', () => {
    it('should [expected behavior]', () => {
      // Arrange
      const input = /* test data */;

      // Act
      const result = functionName(input);

      // Assert
      expect(result).toEqual(/* expected */);
    });
  });

  describe('when [error condition]', () => {
    it('should throw [ErrorType]', () => {
      // Arrange
      const invalidInput = /* invalid data */;

      // Act & Assert
      expect(() => functionName(invalidInput)).toThrow(ErrorType);
    });
  });
});
```

### Template: Integration Test

```typescript
describe('[Endpoint] Integration', () => {
  it('should return [expected] for valid request', async () => {
    const response = await request(app)
      .post('/endpoint')
      .send({ /* valid data */ })
      .expect(200);

    expect(response.body).toMatchObject({ /* expected */ });
  });

  it('should return 400 for invalid request', async () => {
    const response = await request(app)
      .post('/endpoint')
      .send({ /* invalid data */ })
      .expect(400);

    expect(response.body.message).toContain('validation');
  });
});
```

---

## 10. Output Format

For each finding:

```
FINDING: [GAP-XX] Untested [function/branch/error path]
SEVERITY: Critical|High|Medium|Low
CATEGORY: Gaps
FILE: path/to/source.ts:lineNumber
DESCRIPTION: [What is not tested and why it matters]
CODE:
```typescript
// The untested code
```
RECOMMENDATION: Add test for [specific scenario]
SUGGESTED_TEST:
```typescript
// Complete suggested test case
```
```

---

## 11. Framework-Specific Patterns

### Jest/Vitest

```typescript
// Search pattern for existing tests
Grep: describe\s*\(\s*['"`]|it\s*\(\s*['"`]|test\s*\(\s*['"`]
```

### pytest

```python
# Search pattern for existing tests
Grep: def\s+test_\w+|@pytest\.mark\.|assert\s+
```

### PHPUnit

```php
// Search pattern for existing tests
Grep: function\s+test\w+|@test|->assert\w+\(
```

### Go testing

```go
// Search pattern for existing tests
Grep: func\s+Test\w+\(t\s+\*testing\.T\)|t\.Run\(
```

### JUnit

```java
// Search pattern for existing tests
Grep: @Test|void\s+test\w+\(\)|assertEquals|assertThat
```

### Rust

```rust
// Search pattern for existing tests
Grep: #\[test\]|assert!|assert_eq!
```

---

## 12. Checklist Summary

### Function Coverage
- [ ] All exported/public functions have tests
- [ ] Critical private methods have tests
- [ ] Async functions test both success and failure

### Branch Coverage
- [ ] All if/else branches exercised
- [ ] Switch statements fully covered
- [ ] Ternary operators both paths tested

### Error Coverage
- [ ] All catch blocks exercised
- [ ] All throw statements triggered
- [ ] Promise rejections tested

### Edge Case Coverage
- [ ] Boundary values tested
- [ ] Empty inputs tested
- [ ] Null/undefined handled
- [ ] Maximum values tested

### Integration Coverage
- [ ] API endpoints tested end-to-end
- [ ] Database operations verified
- [ ] External service mocks validated

### UI Coverage
- [ ] Components render correctly
- [ ] User interactions work
- [ ] Error states displayed
