---
description: "[Internal] Test organization agent - use /test-coverage-audit instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Test Organization Agent (TEST06)

Analyze test structure, naming conventions, categorization, documentation, and overall maintainability of the test suite.

---

## 1. Test File Structure

### 1.1 Directory Organization

**Analyze test directory structure:**
```
Glob: **/*.test.ts, **/*.spec.ts, **/test_*.py, **/*_test.go, **/*Test.java, **/*Test.php
```

**Good structure patterns:**

```
# Pattern 1: Tests alongside source (co-located)
src/
  user/
    user.service.ts
    user.service.test.ts      # Test next to source
    user.controller.ts
    user.controller.test.ts

# Pattern 2: Separate test directory (mirrored structure)
src/
  user/
    user.service.ts
    user.controller.ts
tests/
  user/
    user.service.test.ts      # Mirrors src structure
    user.controller.test.ts

# Pattern 3: Test type separation
tests/
  unit/
    user/
      user.service.test.ts
  integration/
    user/
      user.api.test.ts
  e2e/
    user-flow.test.ts
```

**Check for:**
- [ ] Consistent structure across project
- [ ] Tests easy to find for each source file
- [ ] Clear separation by test type (unit/integration/e2e)
- [ ] No orphaned test files

**Bad patterns:**

```
# BAD: Inconsistent structure
src/
  user/
    user.service.ts
tests/
  userTests.ts              # Doesn't mirror structure
  allTheTests.ts           # Everything in one file
random-tests/
  misc.test.ts             # Unclear organization
```

### 1.2 File Naming Conventions

**Search for test files:**
```
Glob: **/*test*, **/*spec*, **/Test*, **/test_*
```

**Good naming conventions:**

| Language | Pattern | Example |
|----------|---------|---------|
| JavaScript/TypeScript | `*.test.ts` or `*.spec.ts` | `user.service.test.ts` |
| Python | `test_*.py` or `*_test.py` | `test_user_service.py` |
| Go | `*_test.go` | `user_service_test.go` |
| Java | `*Test.java` | `UserServiceTest.java` |
| PHP | `*Test.php` | `UserServiceTest.php` |
| Rust | Tests in same file or `tests/` | `mod tests { ... }` |
| C# | `*Tests.cs` | `UserServiceTests.cs` |

**Check for:**
- [ ] Consistent suffix/prefix across project
- [ ] Test file name matches source file name
- [ ] Clear pattern for integration vs unit tests

### 1.3 Test Co-location

**Analyze proximity of tests to source:**

```
Grep: import.*from\s*['"]\.\.\/|from\s*\.\.\/|require\(.*\.\.\/
```

**Check for:**
- [ ] Tests import from nearby source files
- [ ] No extremely long import paths
- [ ] Related tests grouped together

---

## 2. Test Naming Conventions

### 2.1 Test Function/Method Names

**Search for test definitions:**
```
Grep: it\s*\(\s*['"`]|test\s*\(\s*['"`]|def\s+test_|func\s+Test
```

**Good naming patterns:**

```typescript
// Pattern 1: should + action
it('should return user when id is valid')
it('should throw error when email is invalid')

// Pattern 2: verb + context
it('returns user for valid id')
it('throws ValidationError for invalid email')

// Pattern 3: when + then
it('when given invalid input, throws ValidationError')

// Pattern 4: Given-When-Then in describe
describe('given a logged-in user', () => {
  describe('when accessing admin panel', () => {
    it('then redirects to forbidden page', () => {});
  });
});
```

**Bad naming patterns:**

```typescript
// BAD: Non-descriptive
it('test1', () => {});
it('works', () => {});
it('should work', () => {});  // What should work?
it('handles edge case', () => {});  // Which edge case?

// BAD: Implementation details
it('calls repository.findById', () => {});  // Tests implementation, not behavior

// BAD: Too long
it('should return the user object with all properties when the database query succeeds and the user exists and is not deleted', () => {});
```

**Check for:**
- [ ] Names describe behavior, not implementation
- [ ] Names are readable as sentences
- [ ] Consistent naming pattern across suite
- [ ] Appropriate length (not too short/long)

### 2.2 Describe Block Naming

**Search for:**
```
Grep: describe\s*\(\s*['"`]|context\s*\(\s*['"`]
```

**Good patterns:**

```typescript
describe('UserService', () => {
  describe('createUser', () => {
    describe('with valid data', () => {});
    describe('with invalid email', () => {});
  });
});

// Or using context (if supported)
describe('UserService', () => {
  context('when user is admin', () => {});
  context('when user is guest', () => {});
});
```

---

## 3. Test Categorization

### 3.1 Unit/Integration/E2E Separation

**Identify test types:**

```
Grep: @UnitTest|@IntegrationTest|@E2ETest|\.unit\.|\.integration\.|\.e2e\.|/unit/|/integration/|/e2e/
```

**Check for:**
- [ ] Clear separation of test types
- [ ] Different configurations per type
- [ ] Can run each type independently

**Good categorization:**

```typescript
// File structure approach
tests/
  unit/
    user.service.test.ts
  integration/
    user.api.test.ts
  e2e/
    user-registration.test.ts

// Or tag approach
describe('UserService @unit', () => {});
describe('User API @integration', () => {});
```

**Commands to run each type:**

```json
// package.json
{
  "scripts": {
    "test": "jest",
    "test:unit": "jest --testPathPattern=unit",
    "test:integration": "jest --testPathPattern=integration",
    "test:e2e": "jest --testPathPattern=e2e"
  }
}
```

### 3.2 Test Pyramid Compliance

**Analyze test distribution:**

Count tests by type:
- Unit tests (most)
- Integration tests (some)
- E2E tests (few)

**Healthy ratio:** ~70% unit, ~20% integration, ~10% e2e

**Check for:**
- [ ] More unit tests than integration
- [ ] More integration than e2e
- [ ] No "inverted pyramid" (more e2e than unit)

### 3.3 Feature/Module Grouping

**Check for:**
- [ ] Tests grouped by feature/module
- [ ] Related tests in same file/directory
- [ ] Cross-cutting concerns separated

---

## 4. Test Documentation

### 4.1 Test Purpose Documentation

**Search for:**
```
Grep: /\*\*|///|#\s+|\/\/\s+TODO|@description|@see
```

**Check for:**
- [ ] Complex tests have comments explaining purpose
- [ ] Non-obvious test data is documented
- [ ] Links to requirements/tickets when relevant

**Good documentation:**

```typescript
/**
 * Tests the OAuth2 token refresh flow.
 * Requirement: AUTH-123
 * @see https://jira.company.com/AUTH-123
 */
describe('Token Refresh', () => {
  /**
   * Edge case: Token refresh during concurrent requests.
   * Previous bug: Multiple refresh calls caused token invalidation.
   */
  it('handles concurrent refresh requests', async () => {
    // Test implementation
  });
});
```

### 4.2 Setup/Teardown Documentation

**Check for:**
- [ ] beforeEach/afterEach purpose documented
- [ ] Complex setup explained
- [ ] Teardown cleanup documented

**Good patterns:**

```typescript
describe('Database tests', () => {
  // Creates test database with seed data
  // Required because: production DB schema is complex
  beforeAll(async () => {
    await setupTestDatabase();
  });

  // Rolls back transaction to ensure test isolation
  beforeEach(async () => {
    await db.beginTransaction();
  });

  afterEach(async () => {
    await db.rollback();
  });
});
```

### 4.3 Test Data Documentation

**Check for:**
- [ ] Test fixtures documented
- [ ] Edge case data explained
- [ ] Mock data purpose clear

---

## 5. Shared Test Utilities

### 5.1 Test Helper Functions

**Search for:**
```
Glob: **/test-utils/*, **/helpers/*, **/support/*, **/factories/*, **/__helpers__/*
```

**Good utility patterns:**

```typescript
// test-utils/user.factory.ts
export function createTestUser(overrides?: Partial<User>): User {
  return {
    id: uuid(),
    name: 'Test User',
    email: 'test@example.com',
    ...overrides,
  };
}

// test-utils/api.helpers.ts
export async function authenticatedRequest(
  app: Express,
  method: 'get' | 'post',
  url: string,
  user: User
) {
  const token = generateTestToken(user);
  return request(app)[method](url)
    .set('Authorization', `Bearer ${token}`);
}
```

**Check for:**
- [ ] Common operations extracted to helpers
- [ ] Factories for test data creation
- [ ] Utilities are well-documented
- [ ] Utilities are typed (not `any`)

### 5.2 Custom Matchers/Assertions

**Search for:**
```
Grep: expect\.extend|addMatcher|registerMatcher|toBeValidUser|toMatchSchema
```

**Good custom matcher:**

```typescript
// test-utils/matchers.ts
expect.extend({
  toBeValidUser(received) {
    const pass = (
      typeof received.id === 'string' &&
      typeof received.email === 'string' &&
      received.email.includes('@')
    );
    return {
      pass,
      message: () => `expected ${received} to be a valid user`,
    };
  },
});

// Usage
expect(user).toBeValidUser();
```

### 5.3 Shared Mock Configurations

**Search for:**
```
Glob: **/mocks/*, **/__mocks__/*, **/stubs/*
```

**Check for:**
- [ ] Mocks are reusable
- [ ] Mock configurations are centralized
- [ ] Mocks match real implementations

---

## 6. Fixture Organization

### 6.1 Fixture Directory Structure

**Search for:**
```
Glob: **/fixtures/*, **/__fixtures__/*, **/testdata/*
```

**Good fixture organization:**

```
fixtures/
  users/
    admin.json
    regular-user.json
    invalid-user.json
  orders/
    completed-order.json
    pending-order.json
  api-responses/
    success.json
    error.json
```

**Check for:**
- [ ] Fixtures organized by domain
- [ ] Fixtures are small and focused
- [ ] Fixture naming is descriptive

### 6.2 Fixture Management

**Check for:**
- [ ] Fixtures are typed/validated
- [ ] No duplicate fixtures
- [ ] Fixtures are version controlled

**Good patterns:**

```typescript
// fixtures/users.ts
import { User } from '../src/types';

export const fixtures = {
  admin: {
    id: 'admin-1',
    name: 'Admin User',
    role: 'admin',
  } as User,

  regular: {
    id: 'user-1',
    name: 'Regular User',
    role: 'user',
  } as User,
};

// Type-safe fixture access
const user = fixtures.admin;
```

---

## 7. Mock Organization

### 7.1 Mock Directory Structure

**Search for:**
```
Glob: **/__mocks__/*, **/mocks/*
```

**Good mock organization:**

```
__mocks__/
  axios.ts                    # Module mock
  services/
    user.service.mock.ts      # Service mocks
  external/
    stripe.mock.ts            # External API mocks
```

### 7.2 Mock Consistency

**Check for:**
- [ ] Mocks in consistent location
- [ ] Mocks mirror source structure
- [ ] Mock implementations are realistic

---

## 8. Test Configuration

### 8.1 Configuration Files

**Search for:**
```
Glob: jest.config.*, vitest.config.*, pytest.ini, pyproject.toml, **/conftest.py, phpunit.xml
```

**Check for:**
- [ ] Configuration is documented
- [ ] Clear separation of config per environment
- [ ] Consistent configuration across team

**Good configuration:**

```javascript
// jest.config.js
module.exports = {
  // Use projects for different test types
  projects: [
    {
      displayName: 'unit',
      testMatch: ['<rootDir>/tests/unit/**/*.test.ts'],
      setupFilesAfterEnv: ['<rootDir>/tests/setup-unit.ts'],
    },
    {
      displayName: 'integration',
      testMatch: ['<rootDir>/tests/integration/**/*.test.ts'],
      setupFilesAfterEnv: ['<rootDir>/tests/setup-integration.ts'],
    },
  ],
};
```

### 8.2 Test Scripts

**Search for:**
```
Grep: "test"|"scripts".*test
```

**Check for:**
- [ ] Clear test commands in package.json/Makefile
- [ ] Commands for different test types
- [ ] CI-specific test commands

**Good script organization:**

```json
{
  "scripts": {
    "test": "jest",
    "test:unit": "jest --selectProjects unit",
    "test:integration": "jest --selectProjects integration",
    "test:e2e": "jest --selectProjects e2e",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:ci": "jest --ci --coverage --runInBand"
  }
}
```

---

## 9. Framework-Specific Organization

### Jest/Vitest

**Expected structure:**
```
src/
  module/
    module.ts
    module.test.ts           # Co-located
__mocks__/                   # Auto-mocks
tests/
  setup.ts                   # Global setup
  helpers/                   # Test utilities
```

**Configuration check:**
- [ ] moduleNameMapper configured
- [ ] setupFilesAfterEnv for global setup
- [ ] testMatch patterns correct

### pytest

**Expected structure:**
```
src/
  module/
    __init__.py
    module.py
tests/
  conftest.py               # Shared fixtures
  unit/
    test_module.py
  integration/
    test_module_api.py
```

**Configuration check:**
- [ ] conftest.py for shared fixtures
- [ ] pytest.ini or pyproject.toml configured
- [ ] Markers defined for test types

### Go testing

**Expected structure:**
```
pkg/
  module/
    module.go
    module_test.go           # Must be co-located
testdata/                    # Test fixtures
internal/testutil/           # Shared test utilities
```

**Configuration check:**
- [ ] Tests in _test.go files
- [ ] Test helpers in internal/ package
- [ ] testdata/ for fixtures

### JUnit/TestNG

**Expected structure:**
```
src/
  main/java/
    com/example/
      Module.java
  test/java/
    com/example/
      ModuleTest.java        # Mirrors main structure
  test/resources/            # Test fixtures
```

**Configuration check:**
- [ ] Tests mirror source structure
- [ ] Resources in test/resources
- [ ] Base test classes for shared setup

---

## 10. Anti-Patterns

### 10.1 Organization Anti-Patterns

**Search for:**
```
Glob: **/*test*.ts, **/*spec*.ts
```

**Anti-patterns to detect:**

```typescript
// ANTI-PATTERN: God test file
// all-tests.test.ts with 5000 lines

// ANTI-PATTERN: Tests far from source
// src/deeply/nested/module/feature.ts
// tests/random/place/feature.test.ts  (not mirrored)

// ANTI-PATTERN: Mixed test types in one file
describe('UserService', () => {
  it('unit test', () => {});
  it('calls real API', async () => {});  // Integration mixed in
  it('renders component', () => {});      // UI test mixed in
});

// ANTI-PATTERN: Orphaned tests
// test-old.ts - Tests for deleted feature
// backup-tests.ts - Backup of tests?
```

### 10.2 Naming Anti-Patterns

```typescript
// ANTI-PATTERN: Test numbers
it('test case 1', () => {});
it('test case 2', () => {});

// ANTI-PATTERN: Copy-paste names
it('should work', () => {});  // In file 1
it('should work', () => {});  // In file 2 - same name!

// ANTI-PATTERN: Bug/ticket only names
it('fixes BUG-1234', () => {});  // Will be meaningless later

// ANTI-PATTERN: Negative-only names
it('does not crash', () => {});  // What DOES it do?
```

---

## 11. Severity Classification

### Critical
- No test organization (all tests in one file)
- Test type mixing (unit calling real APIs)
- Unable to run tests independently
- Missing test configuration

### High
- Inconsistent file structure
- No test type separation
- Missing shared utilities (copy-paste setup)
- Orphaned/dead test files

### Medium
- Inconsistent naming conventions
- Missing test documentation
- Suboptimal fixture organization
- No custom matchers for domain

### Low
- Minor naming inconsistencies
- Could use more helpers
- Fixtures could be smaller
- Documentation could be better

---

## 12. Output Format

For each finding:

```
FINDING: [ORG-XX] [Organization Issue]
SEVERITY: Critical|High|Medium|Low
CATEGORY: Organization
FILE/DIRECTORY: path/to/location
DESCRIPTION: What the organizational issue is
IMPACT: How it affects maintainability
CURRENT:
```
current structure or code
```
RECOMMENDATION: How to improve organization
IMPROVED:
```
improved structure or code
```
```

---

## 13. Checklist Summary

### File Structure
- [ ] Consistent test file locations
- [ ] Tests mirror source structure
- [ ] Clear naming convention
- [ ] No orphaned test files

### Naming
- [ ] Descriptive test names
- [ ] Consistent naming pattern
- [ ] Describe blocks organized logically
- [ ] Names describe behavior, not implementation

### Categorization
- [ ] Unit/integration/e2e separated
- [ ] Can run each type independently
- [ ] Test pyramid respected
- [ ] Feature grouping clear

### Documentation
- [ ] Complex tests documented
- [ ] Setup/teardown explained
- [ ] Fixtures documented
- [ ] Links to requirements where applicable

### Shared Utilities
- [ ] Common operations extracted
- [ ] Factories for test data
- [ ] Custom matchers for domain
- [ ] Utilities well-documented

### Configuration
- [ ] Clear configuration files
- [ ] Scripts for different test types
- [ ] CI configuration exists
- [ ] Configuration documented
