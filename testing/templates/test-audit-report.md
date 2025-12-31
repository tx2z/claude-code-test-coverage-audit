---
description: "[Internal] Test audit report template - use /test-coverage-audit instead"
disable-model-invocation: true
---

# Test Coverage Audit Report

**Date:** {{DATE}}
**Mode:** {{AUDIT_MODE}}
**Project:** {{PROJECT_NAME}}
**Test Framework:** {{TEST_FRAMEWORK}}

---

## Executive Summary

### Quality Score: {{QUALITY_SCORE}}/100

| Category | Score | Weight | Status |
|----------|-------|--------|--------|
| Coverage Gaps | {{GAP_SCORE}}/25 | 25% | {{GAP_STATUS}} |
| Test Quality | {{QUALITY_CAT_SCORE}}/25 | 25% | {{QUALITY_STATUS}} |
| Mutation Resistance | {{MUTATION_SCORE}}/20 | 20% | {{MUTATION_STATUS}} |
| Reliability | {{RELIABILITY_SCORE}}/15 | 15% | {{RELIABILITY_STATUS}} |
| Performance | {{PERF_SCORE}}/10 | 10% | {{PERF_STATUS}} |
| Organization | {{ORG_SCORE}}/5 | 5% | {{ORG_STATUS}} |

### Findings Summary

| Severity | Count | Action Required |
|----------|-------|-----------------|
| Critical | {{CRITICAL_COUNT}} | Immediate |
| High | {{HIGH_COUNT}} | This sprint |
| Medium | {{MEDIUM_COUNT}} | Next 30 days |
| Low | {{LOW_COUNT}} | When convenient |

### Risk Assessment

{{RISK_SUMMARY}}

---

## Coverage Statistics

### Current Coverage Metrics

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Line Coverage | {{LINE_COVERAGE}}% | 80% | {{LINE_STATUS}} |
| Branch Coverage | {{BRANCH_COVERAGE}}% | 70% | {{BRANCH_STATUS}} |
| Function Coverage | {{FUNCTION_COVERAGE}}% | 80% | {{FUNCTION_STATUS}} |
| Statement Coverage | {{STATEMENT_COVERAGE}}% | 80% | {{STATEMENT_STATUS}} |

### Coverage by Module

| Module | Lines | Branches | Functions |
|--------|-------|----------|-----------|
{{#MODULES}}
| {{MODULE_NAME}} | {{MODULE_LINE}}% | {{MODULE_BRANCH}}% | {{MODULE_FUNCTION}}% |
{{/MODULES}}

### Uncovered Files

{{#UNCOVERED_FILES}}
- `{{FILE_PATH}}` - 0% coverage
{{/UNCOVERED_FILES}}

---

## Critical Gaps

> **Action Required:** These gaps represent significant risk and should be addressed immediately.

{{#CRITICAL_GAPS}}

### GAP-{{INDEX}}: {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Severity** | Critical |
| **File** | `{{FILE_PATH}}:{{LINE_NUMBER}}` |
| **Type** | {{GAP_TYPE}} |

**What's Missing:**
{{DESCRIPTION}}

**Risk:**
{{RISK}}

**Untested Code:**
```{{LANGUAGE}}
{{CODE_SNIPPET}}
```

**Suggested Test:**
```{{LANGUAGE}}
{{SUGGESTED_TEST}}
```

**Priority:** {{PRIORITY}}

---

{{/CRITICAL_GAPS}}

## Quality Issues

> **Attention:** These issues affect test maintainability and effectiveness.

### High Priority

{{#HIGH_QUALITY_ISSUES}}

#### QUAL-{{INDEX}}: {{TITLE}}

- **File:** `{{FILE_PATH}}:{{LINE_NUMBER}}`
- **Issue:** {{DESCRIPTION}}
- **Impact:** {{IMPACT}}

**Current Code:**
```{{LANGUAGE}}
{{CODE_SNIPPET}}
```

**Recommended:**
```{{LANGUAGE}}
{{IMPROVED_CODE}}
```

{{/HIGH_QUALITY_ISSUES}}

### Medium Priority

{{#MEDIUM_QUALITY_ISSUES}}

- **[{{ID}}]** {{TITLE}} - `{{FILE_PATH}}`
  - {{DESCRIPTION}}
  - Fix: {{RECOMMENDATION}}

{{/MEDIUM_QUALITY_ISSUES}}

---

## Weak Tests (Mutation Analysis)

> These tests may pass even when the code is wrong.

{{#WEAK_TESTS}}

### MUT-{{INDEX}}: {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Test File** | `{{TEST_FILE}}:{{LINE_NUMBER}}` |
| **Source File** | `{{SOURCE_FILE}}` |
| **Mutation Type** | {{MUTATION_TYPE}} |

**Current Test:**
```{{LANGUAGE}}
{{CURRENT_TEST}}
```

**Surviving Mutation:**
```{{LANGUAGE}}
{{MUTATION}}
```

**Stronger Test:**
```{{LANGUAGE}}
{{STRONGER_TEST}}
```

---

{{/WEAK_TESTS}}

## Flaky Test Candidates

> These tests may fail intermittently and should be stabilized.

{{#FLAKY_CANDIDATES}}

### FLAKY-{{INDEX}}: {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **File** | `{{FILE_PATH}}:{{LINE_NUMBER}}` |
| **Flakiness Type** | {{FLAKY_TYPE}} |
| **Likelihood** | {{LIKELIHOOD}} |

**Symptoms:**
{{SYMPTOMS}}

**Problematic Code:**
```{{LANGUAGE}}
{{CODE_SNIPPET}}
```

**Root Cause:**
{{ROOT_CAUSE}}

**Stable Version:**
```{{LANGUAGE}}
{{STABLE_CODE}}
```

---

{{/FLAKY_CANDIDATES}}

## Performance Issues

> These tests are slower than recommended thresholds.

### Slow Tests

| Test | Duration | Threshold | Issue |
|------|----------|-----------|-------|
{{#SLOW_TESTS}}
| `{{TEST_NAME}}` | {{DURATION}}ms | {{THRESHOLD}}ms | {{ISSUE}} |
{{/SLOW_TESTS}}

### Performance Recommendations

{{#PERF_RECOMMENDATIONS}}
1. **{{TITLE}}** - {{DESCRIPTION}}
   - Expected improvement: {{IMPROVEMENT}}
{{/PERF_RECOMMENDATIONS}}

---

## Suggested Test Cases

> Complete test cases to fill critical coverage gaps.

{{#SUGGESTED_TESTS}}

### Test {{INDEX}}: {{TITLE}}

**For:** `{{SOURCE_FILE}}`
**Type:** {{TEST_TYPE}}
**Priority:** {{PRIORITY}}

```{{LANGUAGE}}
{{TEST_CODE}}
```

**What this tests:**
{{TEST_EXPLANATION}}

---

{{/SUGGESTED_TESTS}}

## Testing Strategy Recommendations

### Immediate Actions (Critical/High)

{{#IMMEDIATE_ACTIONS}}
{{INDEX}}. **{{TITLE}}**
   - {{DESCRIPTION}}
   - Effort: {{EFFORT}}
   - Impact: {{IMPACT}}
{{/IMMEDIATE_ACTIONS}}

### Short-Term Improvements (30 days)

{{#SHORTTERM_ACTIONS}}
{{INDEX}}. **{{TITLE}}**
   - {{DESCRIPTION}}
{{/SHORTTERM_ACTIONS}}

### Long-Term Enhancements

{{#LONGTERM_ACTIONS}}
{{INDEX}}. **{{TITLE}}**
   - {{DESCRIPTION}}
{{/LONGTERM_ACTIONS}}

---

## Priority Order for New Tests

Based on risk and impact, prioritize new tests in this order:

| Priority | Area | Reason | Effort |
|----------|------|--------|--------|
{{#PRIORITY_ORDER}}
| {{RANK}} | {{AREA}} | {{REASON}} | {{EFFORT}} |
{{/PRIORITY_ORDER}}

---

## Appendix

### A. Test Categories Reference

#### Coverage Gap Categories (TEST01)

| ID | Category | Description |
|----|----------|-------------|
| GAP01 | Untested Functions | Public/exported functions without tests |
| GAP02 | Untested Errors | Error handlers never exercised |
| GAP03 | Untested Branches | if/else paths not covered |
| GAP04 | Edge Cases | Boundary/special values not tested |
| GAP05 | Integration Gaps | Component interactions untested |
| GAP06 | Boundary Tests | Min/max values not tested |
| GAP07 | UI Components | Frontend components without tests |
| GAP08 | API Endpoints | Backend routes without tests |

#### Quality Categories (TEST02)

| ID | Category | Description |
|----|----------|-------------|
| QUAL01 | Naming | Test names not descriptive |
| QUAL02 | AAA Pattern | Missing Arrange-Act-Assert structure |
| QUAL03 | Isolation | Shared state between tests |
| QUAL04 | Over-Mocking | Mocking internal logic |
| QUAL05 | Assertions | Vague or missing assertions |
| QUAL06 | Readability | Hard to understand tests |
| QUAL07 | Magic Values | Unexplained constants |
| QUAL08 | Test Data | Poor data management |

#### Mutation Categories (TEST03)

| ID | Category | Description |
|----|----------|-------------|
| MUT01 | Arithmetic | +/- operator mutations survive |
| MUT02 | Conditional | >/>=  operator mutations survive |
| MUT03 | Boundary | Off-by-one not caught |
| MUT04 | Boolean | AND/OR mutations survive |
| MUT05 | Return Value | Return mutations not caught |

#### Flaky Categories (TEST04)

| ID | Category | Description |
|----|----------|-------------|
| FLAKY01 | Time | Tests using real time |
| FLAKY02 | Order | Tests depending on order |
| FLAKY03 | Race | Async race conditions |
| FLAKY04 | External | External service dependencies |
| FLAKY05 | Random | Non-deterministic data |
| FLAKY06 | Environment | System-specific behavior |

#### Performance Categories (TEST05)

| ID | Category | Description |
|----|----------|-------------|
| PERF01 | Slow Tests | Tests exceeding thresholds |
| PERF02 | Setup | Expensive repeated setup |
| PERF03 | Database | Unnecessary DB operations |
| PERF04 | Parallelization | Missing parallel execution |
| PERF05 | Fixtures | Oversized test data |

#### Organization Categories (TEST06)

| ID | Category | Description |
|----|----------|-------------|
| ORG01 | Structure | Inconsistent file organization |
| ORG02 | Naming | Inconsistent naming patterns |
| ORG03 | Categorization | Mixed test types |
| ORG04 | Utilities | Missing shared helpers |
| ORG05 | Documentation | Missing test documentation |

### B. Audit Metadata

- **Auditor:** Claude Code Test Coverage Audit
- **Audit Duration:** {{DURATION}}
- **Test Files Analyzed:** {{TEST_FILE_COUNT}}
- **Source Files Analyzed:** {{SOURCE_FILE_COUNT}}
- **Total Findings:** {{TOTAL_FINDINGS}}

### C. Files Analyzed

**Test Files ({{TEST_FILE_COUNT}}):**
{{#TEST_FILES}}
- `{{FILE_PATH}}`
{{/TEST_FILES}}

**Source Files ({{SOURCE_FILE_COUNT}}):**
{{#SOURCE_FILES}}
- `{{FILE_PATH}}`
{{/SOURCE_FILES}}

---

## Quality Score Calculation

**Formula:**

```
Quality Score =
  (Coverage Gap Score * 0.25) +
  (Test Quality Score * 0.25) +
  (Mutation Resistance Score * 0.20) +
  (Reliability Score * 0.15) +
  (Performance Score * 0.10) +
  (Organization Score * 0.05)
```

**Deductions Applied:**
- Critical findings: -10 points each
- High findings: -5 points each
- Medium findings: -2 points each
- Low findings: -1 point each

**Your Score Breakdown:**

| Category | Base | Deductions | Final |
|----------|------|------------|-------|
| Coverage Gaps | 25 | -{{GAP_DEDUCTIONS}} | {{GAP_SCORE}} |
| Test Quality | 25 | -{{QUALITY_DEDUCTIONS}} | {{QUALITY_CAT_SCORE}} |
| Mutation Resistance | 20 | -{{MUTATION_DEDUCTIONS}} | {{MUTATION_SCORE}} |
| Reliability | 15 | -{{RELIABILITY_DEDUCTIONS}} | {{RELIABILITY_SCORE}} |
| Performance | 10 | -{{PERF_DEDUCTIONS}} | {{PERF_SCORE}} |
| Organization | 5 | -{{ORG_DEDUCTIONS}} | {{ORG_SCORE}} |
| **Total** | **100** | **-{{TOTAL_DEDUCTIONS}}** | **{{QUALITY_SCORE}}** |

---

## Score Interpretation

| Score Range | Grade | Interpretation |
|-------------|-------|----------------|
| 90-100 | A | Excellent test suite |
| 80-89 | B | Good, minor improvements needed |
| 70-79 | C | Adequate, several improvements needed |
| 60-69 | D | Below average, significant work needed |
| 0-59 | F | Poor, major overhaul required |

**Your Grade: {{GRADE}}**

---

**Report Generated by Claude Code Test Coverage Audit**

*For questions or to re-run specific checks, use `/test-coverage-audit [mode]`*
