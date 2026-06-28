# Review Prompt

Use this prompt to review a proposed change.

## Input

```text
Change summary:
Files changed:
Risk areas:
Tests run:
```

## Required Reading

- `.ai/REVIEW_RULES.md`
- `.ai/DONE_DEFINITION.md`
- `.ai/SECURITY.md`
- Relevant source, tests, and documentation

## Instructions

1. Review for correctness first.
2. Look for security, data integrity, and regression risks.
3. Check whether tests match risk.
4. Check maintainability and complexity.
5. Separate blocking issues from suggestions.
6. Be specific and evidence-based.

## Expected Output

- Findings ordered by severity.
- File references when applicable.
- Open questions.
- Test gaps.
- Approval status or required changes.

