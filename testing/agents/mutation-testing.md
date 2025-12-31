---
description: "[Internal] Mutation testing agent - use /test-coverage-audit instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Mutation Testing Agent (TEST03)

Analyze test effectiveness through mutation testing concepts. Identify tests that would pass even if the code were wrong (surviving mutants) and suggest stronger assertions.

---

## 1. Mutation Testing Overview

Mutation testing evaluates test quality by:
1. Making small changes (mutations) to the source code
2. Running tests against mutated code
3. Checking if tests catch the mutations (kill the mutant)

**If tests pass with mutated code, the tests are weak.**

This agent performs static analysis to predict:
- Which mutations would likely survive
- Where assertions are too weak
- Which boundary conditions are untested

---

## 2. Arithmetic Operator Mutations

### 2.1 Replacement Operators

**Search for arithmetic operations:**
```
Grep: \+|\-|\*|\/|\%
Glob: src/**/*.ts, src/**/*.js, **/*.py, **/*.go, **/*.java, **/*.php
```

**For each arithmetic operation, check if tests would catch:**
- `+` changed to `-`
- `-` changed to `+`
- `*` changed to `/`
- `/` changed to `*`
- `%` changed to `/`

**Vulnerable pattern:**

```typescript
// SOURCE CODE
function calculateTotal(price: number, quantity: number): number {
  return price * quantity;  // What if this was price + quantity?
}

// WEAK TEST - would pass with + instead of *
it('calculates total', () => {
  expect(calculateTotal(10, 2)).toBe(20);  // 10+2=12 fails, but...
});

// If only testing with quantity=1:
it('calculates total', () => {
  expect(calculateTotal(10, 1)).toBe(10);  // 10*1=10, 10+1=11 - catches it
  // But 10/1=10 also passes! Need more cases
});
```

**Strong test pattern:**

```typescript
// STRONG TEST - catches arithmetic mutations
it('calculates total by multiplying price and quantity', () => {
  // Multiple test cases to catch operator swaps
  expect(calculateTotal(10, 2)).toBe(20);   // + would give 12
  expect(calculateTotal(5, 3)).toBe(15);    // + would give 8
  expect(calculateTotal(0, 5)).toBe(0);     // Tests zero handling
  expect(calculateTotal(7, 0)).toBe(0);     // Tests zero handling
});
```

### 2.2 Increment/Decrement Mutations

**Search for:**
```
Grep: \+\+|\-\-|\+=|\-=
```

**Check if tests catch:**
- `++` changed to `--`
- `+=` changed to `-=`
- Pre-increment vs post-increment

**Vulnerable pattern:**

```typescript
// SOURCE
function nextId(current: number): number {
  return current + 1;  // What if current - 1?
}

// WEAK TEST
it('gets next id', () => {
  expect(nextId(1)).toBe(2);  // Catches + to - (would be 0)
  // But what about edge cases?
});
```

---

## 3. Conditional/Boolean Mutations

### 3.1 Comparison Operator Mutations

**Search for:**
```
Grep: ===|!==|==|!=|>=|<=|>|<
```

**For each comparison, check if tests catch:**
- `>` changed to `>=`
- `<` changed to `<=`
- `>=` changed to `>`
- `<=` changed to `<`
- `===` changed to `!==`
- `==` changed to `!=`

**Vulnerable pattern:**

```typescript
// SOURCE
function isAdult(age: number): boolean {
  return age >= 18;  // What if age > 18?
}

// WEAK TEST - doesn't catch >= to > mutation
it('checks adult status', () => {
  expect(isAdult(20)).toBe(true);   // Both >= and > pass
  expect(isAdult(10)).toBe(false);  // Both >= and > pass
  // Missing: expect(isAdult(18)).toBe(true);  // >= passes, > fails
});
```

**Strong test pattern:**

```typescript
// STRONG TEST - tests boundary exactly
it('identifies adults as 18 and older', () => {
  expect(isAdult(17)).toBe(false);  // Below boundary
  expect(isAdult(18)).toBe(true);   // At boundary (catches >= vs >)
  expect(isAdult(19)).toBe(true);   // Above boundary
});
```

### 3.2 Boolean Operator Mutations

**Search for:**
```
Grep: &&|\|\||!
```

**For each boolean operator, check if tests catch:**
- `&&` changed to `||`
- `||` changed to `&&`
- `!` removed or added

**Vulnerable pattern:**

```typescript
// SOURCE
function canAccess(isAdmin: boolean, isOwner: boolean): boolean {
  return isAdmin || isOwner;  // What if isAdmin && isOwner?
}

// WEAK TEST
it('allows access', () => {
  expect(canAccess(true, true)).toBe(true);  // Both || and && pass!
  expect(canAccess(false, false)).toBe(false);  // Both pass!
});
```

**Strong test pattern:**

```typescript
// STRONG TEST - catches || to && mutation
it('allows access to admins or owners', () => {
  expect(canAccess(true, true)).toBe(true);
  expect(canAccess(true, false)).toBe(true);   // || passes, && fails
  expect(canAccess(false, true)).toBe(true);   // || passes, && fails
  expect(canAccess(false, false)).toBe(false);
});
```

### 3.3 Negation Mutations

**Search for:**
```
Grep: !\w|!\s*\(|not\s+\w
```

**Check if removing `!` would be caught**

**Vulnerable pattern:**

```typescript
// SOURCE
function isInvalid(value: string): boolean {
  return !isValid(value);
}

// WEAK TEST - if isValid always returns true in test
it('checks validity', () => {
  expect(isInvalid('')).toBe(true);  // Assuming isValid('') = false
  // Missing case where isValid returns true
});
```

---

## 4. Boundary Condition Mutations

### 4.1 Off-by-One Mutations

**Search for boundary checks:**
```
Grep: \[\s*\w+\s*-\s*1\s*\]|\[\s*length\s*-|\.length\s*[<>=]|index\s*[<>=]
```

**For each boundary, check if tests catch:**
- `< length` changed to `<= length`
- `>= 0` changed to `> 0`
- `array[i-1]` changed to `array[i]`
- Loop bounds off by one

**Vulnerable pattern:**

```typescript
// SOURCE
function getLastItem<T>(arr: T[]): T | undefined {
  if (arr.length === 0) return undefined;
  return arr[arr.length - 1];  // What if arr[arr.length]?
}

// WEAK TEST
it('gets last item', () => {
  expect(getLastItem([1, 2, 3])).toBe(3);  // Both work (index 2 vs 3 out of bounds)
  // Need to verify we're not getting undefined
});
```

**Strong test pattern:**

```typescript
// STRONG TEST
it('gets last item correctly', () => {
  expect(getLastItem([1])).toBe(1);           // Single element
  expect(getLastItem([1, 2, 3])).toBe(3);     // Multiple elements
  expect(getLastItem([])).toBeUndefined();    // Empty array
  // Verifies exact value, not just truthy
});
```

### 4.2 Range Boundary Mutations

**Search for:**
```
Grep: between|range|min|max|limit|threshold|bound
```

**Check for tests at exact boundaries**

---

## 5. Return Value Mutations

### 5.1 Return Statement Mutations

**Search for:**
```
Grep: return\s+\w+|return\s+\{|return\s+\[|return\s+true|return\s+false|return\s+null
```

**For each return, check if tests catch:**
- `return value` changed to `return null`
- `return true` changed to `return false`
- `return object` changed to `return {}`

**Vulnerable pattern:**

```typescript
// SOURCE
function findUser(id: string): User | null {
  const user = db.find(id);
  return user;  // What if return null always?
}

// WEAK TEST - only checks truthy
it('finds user', () => {
  const result = findUser('123');
  expect(result).toBeTruthy();  // Passes if result is any non-null value
});
```

**Strong test pattern:**

```typescript
// STRONG TEST - verifies actual return value
it('finds user by id', () => {
  const result = findUser('123');
  expect(result).toEqual({
    id: '123',
    name: 'Test User',
    email: 'test@example.com'
  });
});
```

### 5.2 Early Return Mutations

**Search for:**
```
Grep: if\s*\([^)]+\)\s*return|guard.*return
```

**Check if removing early return would be caught**

---

## 6. String Mutations

### 6.1 String Content Mutations

**Search for:**
```
Grep: ['"`][^'"`]+['"`]
```

**Check if tests verify exact string content**

**Vulnerable pattern:**

```typescript
// SOURCE
function getGreeting(name: string): string {
  return `Hello, ${name}!`;
}

// WEAK TEST
it('greets user', () => {
  const result = getGreeting('John');
  expect(result).toContain('John');  // What if "Goodbye, John!"?
});
```

**Strong test pattern:**

```typescript
// STRONG TEST
it('greets user with hello message', () => {
  expect(getGreeting('John')).toBe('Hello, John!');
});
```

### 6.2 Empty String Mutations

**Check if empty string cases are tested**

---

## 7. Collection Mutations

### 7.1 Array/List Mutations

**Search for:**
```
Grep: \.push\(|\.pop\(|\.shift\(|\.unshift\(|\.splice\(|\.slice\(|\.filter\(|\.map\(
```

**For each collection operation, check if tests catch:**
- Empty array input
- Single element array
- Order matters (for sorted results)

**Vulnerable pattern:**

```typescript
// SOURCE
function sortUsers(users: User[]): User[] {
  return users.sort((a, b) => a.name.localeCompare(b.name));
}

// WEAK TEST
it('sorts users', () => {
  const result = sortUsers([user1, user2]);
  expect(result).toHaveLength(2);  // Doesn't verify order!
});
```

**Strong test pattern:**

```typescript
// STRONG TEST
it('sorts users alphabetically by name', () => {
  const result = sortUsers([
    { name: 'Zebra' },
    { name: 'Apple' },
    { name: 'Mango' }
  ]);
  expect(result.map(u => u.name)).toEqual(['Apple', 'Mango', 'Zebra']);
});
```

### 7.2 Map/Object Mutations

**Check if object property access is verified**

---

## 8. Exception/Error Mutations

### 8.1 Exception Type Mutations

**Search for:**
```
Grep: throw\s+new\s+\w+|raise\s+\w+
```

**Check if tests verify:**
- Correct exception type
- Exception message content
- Exception is actually thrown (not swallowed)

**Vulnerable pattern:**

```typescript
// SOURCE
function divide(a: number, b: number): number {
  if (b === 0) {
    throw new DivisionByZeroError('Cannot divide by zero');
  }
  return a / b;
}

// WEAK TEST
it('throws on zero', () => {
  expect(() => divide(1, 0)).toThrow();  // Any error passes
});
```

**Strong test pattern:**

```typescript
// STRONG TEST
it('throws DivisionByZeroError when dividing by zero', () => {
  expect(() => divide(1, 0)).toThrow(DivisionByZeroError);
  expect(() => divide(1, 0)).toThrow('Cannot divide by zero');
});
```

---

## 9. Null/Undefined Mutations

### 9.1 Null Check Mutations

**Search for:**
```
Grep: ===?\s*null|!==?\s*null|===?\s*undefined|!==?\s*undefined|\?\.|??
```

**Check if tests catch:**
- Null check removed
- Null check inverted
- Optional chaining removed

**Vulnerable pattern:**

```typescript
// SOURCE
function getDisplayName(user: User | null): string {
  if (user === null) {
    return 'Guest';
  }
  return user.name;
}

// WEAK TEST
it('gets display name', () => {
  const user = { name: 'John' };
  expect(getDisplayName(user)).toBe('John');  // Doesn't test null case
});
```

---

## 10. Async/Promise Mutations

### 10.1 Async Flow Mutations

**Search for:**
```
Grep: async\s+function|await\s+|\.then\(|\.catch\(|Promise\.|new\s+Promise
```

**Check if tests catch:**
- Missing await
- Promise not returned
- Error handling removed

**Vulnerable pattern:**

```typescript
// SOURCE
async function fetchData(): Promise<Data> {
  const response = await api.get('/data');
  return response.data;
}

// WEAK TEST - doesn't await properly
it('fetches data', () => {
  const result = fetchData();  // Missing await!
  expect(result).toBeDefined();  // Testing the Promise, not the resolved value
});
```

**Strong test pattern:**

```typescript
// STRONG TEST
it('fetches data from API', async () => {
  const result = await fetchData();
  expect(result).toEqual({ id: 1, value: 'test' });
});
```

---

## 11. Framework-Specific Mutation Patterns

### JavaScript/TypeScript (Jest/Vitest)

**Common surviving mutations:**
```typescript
// Length checks
array.length > 0   // -> array.length >= 0 (survives if always non-empty)
array.length === 0 // -> array.length !== 0

// Equality
a === b  // -> a !== b (if only one test case)
a == b   // -> a === b

// Ternary
condition ? a : b  // -> condition ? b : a
```

### Python (pytest)

**Common surviving mutations:**
```python
# Comparison
x > y    # -> x >= y
x == y   # -> x != y

# Boolean
a and b  # -> a or b
not x    # -> x

# Collection
list[0]  # -> list[-1]
list[-1] # -> list[0]
```

### Go (testing)

**Common surviving mutations:**
```go
// Slice bounds
slice[:n]   // -> slice[:n-1]
slice[n:]   // -> slice[n+1:]

// Error checks
if err != nil  // -> if err == nil
```

### Java (JUnit)

**Common surviving mutations:**
```java
// Increment
i++  // -> i--
++i  // -> --i

// Returns
return true;  // -> return false;
return value; // -> return null;
```

---

## 12. Mutation Resistance Score

**Scoring criteria:**

| Mutation Type | Weight | Max Points |
|---------------|--------|------------|
| Arithmetic | 15% | 15 |
| Conditional | 25% | 25 |
| Boundary | 20% | 20 |
| Return Value | 15% | 15 |
| Boolean | 15% | 15 |
| Exception | 10% | 10 |

**Deductions:**
- Each likely surviving mutant: -2 points
- Weak assertion pattern: -1 point
- Missing boundary test: -1 point

---

## 13. Severity Classification

### Critical
- Boolean logic would pass with inverted condition
- Return value not verified at all
- Boundary conditions completely untested
- Error type not verified (any error passes)

### High
- Arithmetic operators could be swapped
- Comparison operator boundary not tested (>= vs >)
- Collection order not verified
- Null handling not tested

### Medium
- String content partially verified (contains vs equals)
- Early returns not tested
- Off-by-one potential not covered
- Increment/decrement not distinguished

### Low
- Minor string mutations possible
- Unlikely mutation survival
- Edge cases partially covered

---

## 14. Output Format

For each finding:

```
FINDING: [MUT-XX] Weak Test - [Mutation Type]
SEVERITY: Critical|High|Medium|Low
CATEGORY: Mutation
FILE: path/to/test.ts:lineNumber
SOURCE_FILE: path/to/source.ts:lineNumber
DESCRIPTION: Test would pass if [mutation description]
MUTATION:
```typescript
// Original code
return a > b;

// Surviving mutation (test still passes)
return a >= b;
```
CURRENT_TEST:
```typescript
// Current weak test
expect(compare(5, 3)).toBe(true);  // Both > and >= pass
```
STRONGER_TEST:
```typescript
// Add boundary case
expect(compare(5, 5)).toBe(false);  // > fails, >= passes - catches it!
expect(compare(5, 3)).toBe(true);
expect(compare(3, 5)).toBe(false);
```
```

---

## 15. Checklist Summary

### Arithmetic Mutations
- [ ] Tests use values where + vs - gives different results
- [ ] Tests use values where * vs / gives different results
- [ ] Increment/decrement directions verified

### Conditional Mutations
- [ ] Boundary values tested (at, above, below threshold)
- [ ] Boolean combinations tested (true/true, true/false, false/true, false/false)
- [ ] Negation would be caught

### Return Value Mutations
- [ ] Actual values verified, not just truthiness
- [ ] Object properties explicitly checked
- [ ] Return type verified

### Collection Mutations
- [ ] Order verified when relevant
- [ ] Empty case tested
- [ ] Boundary indices tested

### Exception Mutations
- [ ] Exception type verified
- [ ] Exception message verified when important
- [ ] Exception actually thrown (not swallowed)
