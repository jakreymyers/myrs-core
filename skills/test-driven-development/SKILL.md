---
name: test-driven-development
description: Use when implementing any feature or bugfix, before writing implementation code - write the test first, watch it fail, write minimal code to pass; ensures tests actually verify behavior by requiring failure first
---

# Test-Driven Development

## Critical Rules

1. **RED first**: Write test, watch it fail
2. **GREEN next**: Write minimal code to pass
3. **REFACTOR**: Improve code while keeping tests green
4. **Never skip RED**: If test passes immediately, it's not testing anything

## When to Use

- Implementing any new feature
- Fixing any bug
- Before writing implementation code
- When behavior needs to be verified

## Process

### Phase 1: RED (Test Fails)

1. Write a test for the desired behavior
2. Run the test
3. Verify it FAILS for the right reason
4. If it passes, the test is wrong - fix the test

### Phase 2: GREEN (Make it Pass)

1. Write minimal code to make test pass
2. Don't worry about perfection
3. Just make it work
4. Run test and verify it passes

### Phase 3: REFACTOR (Make it Better)

1. Improve code quality
2. Remove duplication
3. Enhance clarity
4. Keep tests green throughout

## Red Flags

- "I'll write tests after" - No, tests come first
- Test passes on first run - Test is broken
- Skipping test execution - You're guessing
- Writing multiple features - One test at a time

## Why It Works

- Tests prove the code works (you saw it fail first)
- You only write code that's actually needed
- Design emerges from usage patterns
- Refactoring is safe with test safety net
- No false positives from tests that never failed

## Success Criteria

- Test written and failed first
- Minimal code written to pass
- Test now passes
- Code refactored if needed
- Test still passes
