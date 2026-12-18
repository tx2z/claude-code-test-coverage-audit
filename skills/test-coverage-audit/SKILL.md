---
name: test-coverage-audit
description: Audit test quality beyond line coverage with specialized agents and write a report
argument-hint: "[mode: full|gaps|quality|unit|integration|e2e|mutation|flaky|performance]"
allowed-tools: Read Glob Grep Edit Write Agent AskUserQuestion WebSearch Bash(ls *) Bash(cat *) Bash(find *) Bash(npm test *) Bash(npm run test *) Bash(npx jest *) Bash(npx vitest *) Bash(pytest *) Bash(python -m pytest *) Bash(go test *) Bash(cargo test *) Bash(dotnet test *) Bash(phpunit *)
disable-model-invocation: true
---

# Test Coverage Audit

Comprehensive test quality audit that goes beyond line coverage to analyze test effectiveness, quality, maintainability, and reliability.

## Audit Modes

Parse `$ARGUMENTS` to determine mode:

| Argument | Description |
|----------|-------------|
| `full` (default) | Complete audit (all agents) |
| `gaps` | Coverage gap analysis only |
| `quality` | Test quality analysis only |
| `unit` | Focus on unit tests |
| `integration` | Focus on integration tests |
| `e2e` | Focus on end-to-end tests |
| `mutation` | Mutation testing analysis |
| `flaky` | Flaky test detection |
| `performance` | Test performance analysis |

---

## Step 1: Test Framework Detection

Automatically detect the project's testing infrastructure:

### 1.1 JavaScript/TypeScript Projects

**Check package.json for:**

```
Grep: "jest"|"vitest"|"mocha"|"jasmine"|"ava"|"tape"
Grep: "@testing-library"|"enzyme"|"cypress"|"playwright"|"puppeteer"
```

**Framework indicators:**
- `jest.config.js/ts` or `jest` in package.json -> Jest
- `vitest.config.js/ts` or `vitest` in package.json -> Vitest
- `mocha` + `chai` -> Mocha
- `cypress.config.js/ts` -> Cypress (E2E)
- `playwright.config.js/ts` -> Playwright (E2E)

### 1.2 Python Projects

**Check for:**
- `pytest.ini`, `pyproject.toml` with pytest, `conftest.py` -> pytest
- `tests/test_*.py` pattern -> unittest/pytest
- `.coveragerc` or `coverage` in requirements -> coverage.py

### 1.3 PHP Projects

**Check for:**
- `phpunit.xml` or `phpunit.xml.dist` -> PHPUnit
- `Pest.php` or `pest` in composer.json -> Pest
- `codeception.yml` -> Codeception

### 1.4 .NET Projects

**Check for:**
- `*.csproj` with `xunit` reference -> xUnit
- `*.csproj` with `NUnit` reference -> NUnit
- `*.csproj` with `MSTest` reference -> MSTest

### 1.5 Go Projects

**Check for:**
- `*_test.go` files -> Go testing package
- `testify` in go.mod -> testify
- `gomock` in go.mod -> gomock

### 1.6 Java Projects

**Check for:**
- `pom.xml` with `junit` -> JUnit
- `build.gradle` with `testImplementation` -> Gradle tests
- `mockito` dependency -> Mockito mocking

### 1.7 Rust Projects

**Check for:**
- `#[test]` attributes in `*.rs` files -> Rust tests
- `#[cfg(test)]` modules -> Rust test modules

### 1.8 Present Detection Results

After detection, show:

```
=== Detected Test Infrastructure ===

Framework: [Jest / Vitest / pytest / etc.]
Test Runner: [npm test / pytest / go test / etc.]
Coverage Tool: [c8 / nyc / coverage.py / etc.]

Test Locations:
- Unit Tests: [__tests__/ / tests/ / *_test.go]
- Integration: [tests/integration/ / etc.]
- E2E: [cypress/ / e2e/ / etc.]

Test Count: ~X test files detected
Current Coverage: [X% if available]

Is this correct? Provide any corrections or press Enter to continue.
```

Use `AskUserQuestion` to confirm or get corrections.

---

## Step 2: Gather Coverage Baseline

### 2.1 Run Coverage Report (if possible)

Based on detected framework, attempt to gather current coverage:

**JavaScript (Jest/Vitest):**
```bash
npm test -- --coverage --coverageReporters=json-summary 2>/dev/null || echo "Coverage unavailable"
```

**Python (pytest):**
```bash
pytest --cov --cov-report=json 2>/dev/null || echo "Coverage unavailable"
```

**Go:**
```bash
go test -cover ./... 2>/dev/null || echo "Coverage unavailable"
```

### 2.2 Parse Existing Coverage Reports

Look for existing coverage artifacts:
- `coverage/coverage-summary.json`
- `coverage/lcov.info`
- `.coverage`
- `coverage.xml`
- `htmlcov/`

Extract key metrics:
- Line coverage percentage
- Branch coverage percentage
- Function coverage percentage
- Uncovered files list

---

## Step 3: Run Audit Agents

Based on mode, spawn an `Agent` for each audit domain. Tell each spawned agent to read its prompt file at the path given below and follow it.

### Full Audit Agents (run sequentially)

#### Agent 1: Coverage Gaps (TEST01)
- Purpose: Identify untested code beyond simple line coverage
- Read: `${CLAUDE_SKILL_DIR}/agents/coverage-gaps.md`
- Focus: Functions, branches, error paths, edge cases, integrations
- Output: List of critical untested code with suggested test cases

#### Agent 2: Test Quality (TEST02)
- Purpose: Evaluate test code quality and patterns
- Read: `${CLAUDE_SKILL_DIR}/agents/test-quality.md`
- Focus: Naming, AAA pattern, isolation, assertions, readability
- Output: Quality score and improvement recommendations

#### Agent 3: Mutation Testing Analysis (TEST03)
- Purpose: Identify weak tests through mutation analysis
- Read: `${CLAUDE_SKILL_DIR}/agents/mutation-testing.md`
- Focus: Surviving mutants, weak assertions, boundary tests
- Output: Tests needing stronger assertions

#### Agent 4: Flaky Test Detection (TEST04)
- Purpose: Identify unreliable tests
- Read: `${CLAUDE_SKILL_DIR}/agents/flaky-tests.md`
- Focus: Time, order, async, external dependencies
- Output: Flaky test candidates with fixes

#### Agent 5: Test Performance (TEST05)
- Purpose: Identify slow tests and optimization opportunities
- Read: `${CLAUDE_SKILL_DIR}/agents/test-performance.md`
- Focus: Slow tests, setup overhead, parallelization
- Output: Performance issues and optimization suggestions

#### Agent 6: Test Organization (TEST06)
- Purpose: Evaluate test structure and maintainability
- Read: `${CLAUDE_SKILL_DIR}/agents/test-organization.md`
- Focus: File structure, naming, categorization, utilities
- Output: Organization improvements

### Mode-Specific Agent Selection

| Mode | Agents |
|------|--------|
| `full` | All 6 agents |
| `gaps` | Agent 1 only |
| `quality` | Agent 2 only |
| `unit` | Agents 1, 2, 3 (unit test focus) |
| `integration` | Agents 1, 2, 4 (integration test focus) |
| `e2e` | Agents 1, 4, 5 (E2E test focus) |
| `mutation` | Agent 3 only |
| `flaky` | Agent 4 only |
| `performance` | Agent 5 only |

---

## Step 4: Collect and Score Findings

Each agent returns findings in this format:

```
FINDING: [TEST-ID] Title
SEVERITY: Critical|High|Medium|Low|Info
CATEGORY: Gaps|Quality|Mutation|Flaky|Performance|Organization
FILE: path/to/test.ts:lineNumber
DESCRIPTION: What the issue is
CODE:
```typescript
// Problematic test code
```
RECOMMENDATION: How to improve
SUGGESTED_TEST: (if applicable)
```typescript
// Suggested test case
```
```

### 4.1 Calculate Quality Score

Score based on weighted findings:

| Category | Weight | Max Points |
|----------|--------|------------|
| Coverage Gaps (Critical Paths) | 25% | 25 |
| Test Quality | 25% | 25 |
| Mutation Resistance | 20% | 20 |
| Reliability (No Flaky) | 15% | 15 |
| Performance | 10% | 10 |
| Organization | 5% | 5 |

**Deductions:**
- Critical finding: -10 points
- High finding: -5 points
- Medium finding: -2 points
- Low finding: -1 point

**Final Score:** 0-100 (100 = perfect test suite)

### 4.2 Aggregate Findings

1. Deduplicate similar findings
2. Sort by severity and impact
3. Group by category
4. Prioritize by effort vs. impact

---

## Step 5: Generate Report

Create report at: `test-audit-reports/YYYY-MM-DD-HHmm-audit.md`

Use the template from `${CLAUDE_SKILL_DIR}/templates/test-audit-report.md`

Report structure:
1. **Executive Summary** - Quality score, coverage metrics, risk assessment
2. **Coverage Statistics** - Current vs. target coverage
3. **Critical Gaps** - Untested critical paths (with suggested tests)
4. **Quality Issues** - Test quality problems
5. **Weak Tests** - Tests needing strengthening
6. **Flaky Test Candidates** - Unreliable tests
7. **Performance Issues** - Slow tests
8. **Suggested Test Cases** - Generated test code
9. **Recommendations** - Prioritized action items
10. **Appendix** - Audit metadata

---

## Step 6: Generate Tests (Optional)

After generating the report:

```
=== Test Coverage Audit Complete ===

Report saved to: test-audit-reports/YYYY-MM-DD-HHmm-audit.md

Quality Score: XX/100

Summary:
- Critical Gaps: X
- Quality Issues: X
- Weak Tests: X
- Flaky Candidates: X

Would you like me to generate suggested test cases for critical gaps?
```

If user confirms:

1. For each critical gap, generate test case:
   - Match project's test style/framework
   - Include arrange-act-assert structure
   - Add descriptive test names
   - Include edge cases

2. Present generated tests for review
3. Ask for confirmation before writing files
4. Create test files in appropriate location

---

## Test Categories Reference

### Coverage Gap Categories (TEST01)

| ID | Category | Priority |
|----|----------|----------|
| GAP01 | Untested public functions | Critical |
| GAP02 | Untested error handlers | Critical |
| GAP03 | Untested branch paths | High |
| GAP04 | Missing edge case tests | High |
| GAP05 | Untested integrations | High |
| GAP06 | Missing boundary tests | Medium |
| GAP07 | Untested UI components | Medium |
| GAP08 | Untested API endpoints | Critical |

### Quality Categories (TEST02)

| ID | Category | Priority |
|----|----------|----------|
| QUAL01 | Poor test naming | Medium |
| QUAL02 | Missing AAA pattern | Medium |
| QUAL03 | Shared test state | High |
| QUAL04 | Over-mocking | Medium |
| QUAL05 | Vague assertions | High |
| QUAL06 | Unreadable tests | Low |
| QUAL07 | Magic values | Low |
| QUAL08 | Poor test data | Medium |

### Mutation Categories (TEST03)

| ID | Category | Priority |
|----|----------|----------|
| MUT01 | Surviving arithmetic mutants | High |
| MUT02 | Surviving conditional mutants | High |
| MUT03 | Surviving boundary mutants | Critical |
| MUT04 | Weak boolean assertions | Medium |
| MUT05 | Missing return value checks | High |

### Flaky Categories (TEST04)

| ID | Category | Priority |
|----|----------|----------|
| FLAKY01 | Time-dependent tests | High |
| FLAKY02 | Order-dependent tests | Critical |
| FLAKY03 | Race conditions | Critical |
| FLAKY04 | External dependencies | High |
| FLAKY05 | Random data issues | Medium |
| FLAKY06 | Environment dependencies | Medium |

### Performance Categories (TEST05)

| ID | Category | Priority |
|----|----------|----------|
| PERF01 | Tests > 1 second | Medium |
| PERF02 | Expensive setup | High |
| PERF03 | Database-heavy tests | Medium |
| PERF04 | Missing parallelization | Low |
| PERF05 | Large fixtures | Low |

### Organization Categories (TEST06)

| ID | Category | Priority |
|----|----------|----------|
| ORG01 | Inconsistent structure | Low |
| ORG02 | Poor naming conventions | Low |
| ORG03 | Missing categorization | Medium |
| ORG04 | No shared utilities | Low |
| ORG05 | Poor documentation | Low |

---

## Customization Points

To adapt it, install it with the manual copy (a plugin install is overwritten on update) and modify:

1. **Framework detection** (Step 1) - Add patterns for your test frameworks
2. **Coverage commands** (Step 2) - Customize coverage tool invocations
3. **Quality thresholds** - Adjust scoring weights
4. **Report format** - Modify template as needed
